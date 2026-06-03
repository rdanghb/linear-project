---
title: "fix: /linear-project v1.1 — idempotency, recovery & drift hardening"
type: fix
status: active
date: 2026-06-02
origin: docs/plans/2026-06-02-001-feat-linear-project-skill-plan.md
review: AI Review (Claude) 2026-06-02, run 20260602-223941-d4af93b0
---

# fix: /linear-project v1.1 — idempotency, recovery & drift hardening

## Summary

Close the idempotency, partial-failure-recovery, and config↔Linear-drift gaps in the `/linear-project` skill surfaced by the 2026-06-02 AI Review (0 P0, 7 P1, 12 P2). The skill's happy path is sound; this pass makes it safe under repetition, interruption, and multi-person use. The unifying fix is a single named **reconcile discipline** — *read current Linear state → reconcile against cached config → only then write* — applied consistently across the create, scaffold, push, and status paths, plus a config schema that can represent recovery and v2 states. The six-milestone CE spine, the brainstorm→project mapping, and "Linear is source of truth" all stay exactly as designed. One owner-requested addition folds in here (R15/U9): each artifact-bearing stage now pushes **two Linear Documents** — a plain-language summary (primary, for legibility) plus the full markdown it links to — keeping Linear readable to non-terminal stakeholders without losing technical depth. Zero Atlas coupling is preserved.

This is a documentation/prompt-spec skill, so "implementation" means editing `SKILL.md` and its companion docs, and "tests" are concrete validation scenarios traced against the revised prose (and `--dry-run` transcripts) — there is no automated test harness for a skill's instructions.

---

## Problem Frame

The skill was built and dogfooded against a clean happy path: one person, one run, no interruptions. The AI Review constructed the failure scenarios that path never exercises, and they cluster on one root cause: **the skill writes to Linear without first reconciling what it already wrote.** Step 4 (milestone scaffold) got an idempotent read-then-create guard; the document-push path, the bare-run router, `--status`, and the create entry point did not. Separately, the single-project config schema (`.linear-project.yaml`) cannot represent a half-built project, a deleted project, an evolved artifact, or a v2 — so recovery and evolution paths either no-op silently or corrupt state.

Because RevOps is adopting this skill team-wide, the multi-person and re-run failure modes are not edge cases — they are the expected usage. A second teammate on a fresh clone creating a duplicate project, or a re-pushed plan spawning a duplicate Document, directly breaks the "one legible project per build" promise the skill exists to deliver.

---

## Scope Boundaries

**In scope:** the seven P1 findings and the cheap P2 findings from the review, plus the owner-requested two-document push (R15/U9), all resolved by editing `SKILL.md`, `references/milestones.md`, `references/native-template.md`, and `README.md`.

**Out of scope (true non-goals):**
- Any Atlas coupling — the skill stays standalone (no `.atlas-config.yaml`, no vault paths). Hard constraint.
- Changing the six-milestone spine, the CE-stage mapping, or the human-vs-agent boundaries (Work %, UAT, Codex review stay manual by design).
- Building an automated test harness for the skill's prose.

### Deferred to Follow-Up Work
- **Commit a shared project-id pointer.** The review floated un-gitignoring `.linear-project.yaml` to share the dedup key via git. Rejected for v1.1: it would leak this dogfood project's ids into the distributable template. Cross-machine duplication is instead handled by the pre-create adoption check (U5). Revisit only if the adoption check proves insufficient in practice.
- **Capture Linear-MCP learnings into `docs/solutions/`** (rendering quirks, asymmetric-sync contract, idempotency) via `/ce-compound` after this lands — flagged by the learnings researcher as an undocumented gap.

---

## Requirements

Traceability to review findings (P1-#N / P2 themes). All reference `skills/linear-project/SKILL.md` unless noted.

- **R1 (P1-#1).** The document-push path must not create a duplicate Linear Document when a stage is already pushed; it reconciles by config doc id + `{Stage} —` title-prefix cross-check, then routes to update-by-id.
- **R2 (P1-#2, #3).** A project half-created mid-scaffold must self-heal on the next run; the milestone loop persists ids incrementally and defines a continue-on-error policy.
- **R3 (P1-#4).** `--status` must read live Linear state and report config↔Linear divergence, read-only.
- **R4 (P1-#5).** Before creating a project, the skill must check Linear for an existing matching project (by stable build key → repo URL → name, per Decision 3) and offer to adopt it. Adoption surfaces the project's owner/team so the user can confirm write access before adopting. The cross-machine duplication risk and the concurrent-first-run residual are documented in `README.md`. Config stays gitignored.
- **R5 (P1-#6).** A config `linear_project_id` pointing to a deleted/archived Linear project must fail loud with a recovery hint and never silently recreate from a dead id.
- **R6 (P1-#7).** Done-signal stub text lives in exactly one place (`references/milestones.md`); all other files reference it.
- **R7 (P2).** Post-create change classification (Step 6) must have a detection trigger: a stored content hash per pushed artifact, compared against the git artifact, prompts classification instead of silently no-op'ing.
- **R8 (P2).** The v2-create path must preserve the v1 mapping rather than overwriting it.
- **R9 (P2).** Writes are verified (read-back / verify-before-record) before being recorded in config.
- **R10 (P2).** A bounded retry/backoff policy covers transient MCP errors (not auth/4xx).
- **R11 (P2).** A wrong/inaccessible cached `team_id` is detected against `list_teams`.
- **R12 (P2).** `--repush` on a never-pushed stage refuses with a hint; the `[stage]` arg is validated against `{brainstorm, plan}`.
- **R13 (P2).** `--dry-run` write-suppression is enforced at every `save_*` / config-write call site, not just the summary formatter.
- **R14 (P2, advisories).** Linear is treated as a one-directional delivery target (its lifecycle state is never re-read as authoritative input); create sets title+description only; MCP content uses real newlines, not literal `\n`.
- **R15 (owner request, post-review).** Each artifact-bearing stage pushes **two Linear Documents**: a plain-language **summary** (primary, reader-facing) and the **full markdown** it links to. The milestone synopsis points at the summary. The summary is generated from the full artifact and regenerated whenever the full Document changes, so it never drifts. Schema is additive and backward-compatible.

---

## Key Technical Decisions

1. **One shared READ+COMPARE primitive with explicit per-path heal policies.** Introduce a single reusable *"Reconcile state"* step in `SKILL.md` — but the shared part is only the **read + compare** (read `get_project(includeMilestones, includeResources)` → compare Linear reality against cached config). The **heal action differs per path** and the prose must spell out a per-path heal table so the unity does not paper over genuinely different logic (the review flagged that asserting one verb across five structurally different sites creates false confidence — e.g. create has no cached project to `get_project` yet and reconciles against `list_projects` instead):

   | Path | Read source | Heal policy |
   |------|-------------|-------------|
   | `--status` | `get_project` | **Report-only** — never write or recreate |
   | Scaffold (Step 4) | `get_project(includeMilestones)` | Create missing milestones (idempotent) |
   | Push (Step 5) | `get_project(includeResources)` | Adopt-or-update Document by id |
   | Create (Step 3) | `list_projects` (+ `get_project` per candidate) | Adopt existing, else create |
   | Dead id (Step 2) | `get_project` → not-found | **Fail loud** — confirm-to-clear, never silent recreate |

   This collapses the *read/compare* half of P1-#1/#2/#3/#4/#6 into one rule while keeping the five heal policies visibly distinct. *(Resolves the review's stated root cause without over-unifying.)*

   **Existence vs lifecycle (R14 boundary).** Reconcile reads Linear **existence** ("does this milestone/Document id still resolve?") and acts on it — that is reconciliation, and it is required (it is how `--status` detects a deleted Document). Reconcile must **never** import Linear-owned **lifecycle/workflow state** (project status planned/started/done) as authoritative content input — git + config remain authoritative for content. The prose must state this distinction explicitly so a maintainer cannot cite "one-directional delivery" (R14) to justify skipping the `--status` live read.

2. **Config schema additions, backward-compatible.** Extend `.linear-project.yaml` with: a `content_hash` per pushed artifact under `documents.<stage>` (enables R7 change detection and R1 same-shape detection), and a `previous_projects:` list capturing prior `{project_id, url, archived_at}` so v2 create (R8) never destroys the v1 mapping. Missing fields are treated as null/empty — an existing v1 config keeps working. The single active `linear_project_id` + `milestones` + `documents` block remains the "current project" pointer.

3. **Adoption over committed state for cross-machine dedup (R4).** Keep `.linear-project.yaml` gitignored (the template must not ship a consumer's ids). Prevent duplicate projects by querying Linear before create and offering to adopt the existing project's ids into local config. This is the user-confirmed resolution of finding #5. The match must be robust enough to survive renames and to be precise in monorepos, so the dedup key has three parts, in priority order:
   1. **Stable build key (primary).** At create, embed a machine-readable marker in the project Brief — `linear-project-key: <sha of repo-remote-URL + brainstorm filename>`. The pre-create query matches on this key first; it survives project renames and Brief edits and disambiguates multiple builds in one repo.
   2. **Repo URL (secondary).** Fall back to matching the repo URL in the Brief when no build key is present (projects created before this marker existed).
   3. **Brainstorm-derived name (tertiary).** Fall back to name match only when neither key nor URL is available.
   This dedup is best-effort, not atomic — `list_projects`-then-create has a read-then-create gap. Two teammates running a first-run concurrently before either writes a project can still both create (see Risks). The build-key marker closes the rename/edit false-negatives; the concurrent race is a documented residual with post-create detection (U5).

4. **Hash, don't diff — and normalize before hashing.** Change detection (R1 same-shape, R7 shape-changed) uses a content hash of the git artifact compared to the cached `content_hash`. Equal hash → already current (no-op / skip). Differing hash → for an already-pushed stage, route to the Step 6 classification prompt rather than silently no-op'ing or blindly `--repush`-overwriting. **Normalization is load-bearing, not an execution detail:** without it, cross-OS line endings (CRLF↔LF), trailing whitespace, or an editor reformatting frontmatter flip the hash with no semantic change, firing the heavyweight post-hoc-vs-v2 prompt on cosmetic churn and training the owner to dismiss it. The plan therefore *states the normalization rule*: hash a normalized form (line endings → LF, strip trailing whitespace, exclude YAML frontmatter from the hashed body) with a one-way hash (SHA-256). The exact algorithm beyond "SHA-256 over the normalized body" remains an execution detail; the normalization rule itself does not.

5. **Continue-on-error with incremental writeback (R2).** The milestone loop persists each milestone id to config immediately after each successful `save_milestone`. On a single milestone failure: record what succeeded, surface the failed stage, and let the (now self-healing) next run complete the spine. Distinguish transient errors (retry per R10) from terminal ones (fail loud).

6. **`--status` is strictly read-only (R3).** It performs the live read and reports divergence ("Plan: cached as pushed but MISSING in Linear — run /linear-project to heal") but never writes or recreates. Healing happens only on a mutating run.

7. **Two Documents per stage — summary (primary) + full (R15).** Linear is the source of truth for *legibility* to non-terminal teammates and stakeholders — the adoption goal. A wall of technical markdown pasted into a Linear Document does not serve that audience. So each push writes a plain-language **summary** Document as the primary, reader-facing artifact plus the **full markdown** Document it links to for depth; the milestone synopsis points at the summary. Schema is additive: `documents.<stage>.id` keeps meaning "the full Document" (backward-compatible with v1.0/v1.1), and new `summary_id` / `summary_pushed_at` fields track the summary. The `content_hash` stays on the **full** Document (source of truth); the summary has no independent hash and is **regenerated from the full artifact every time the full Document is (re-)pushed**, so it cannot drift. The two fallback title prefixes are disjoint by construction — `{Stage} —` resolves the summary, `{Stage} (full) —` the full Document — so config-less adoption maps each to the correct slot.

---

## Implementation Units

```
U1  Reconcile discipline + config schema v1.1   (foundational)
 ├─ U2  Idempotent document-push guard           (P1-#1)
 ├─ U3  Self-healing scaffold + loop recovery    (P1-#2, #3)
 ├─ U4  Read-back verification + drift-aware --status (P1-#4, P2 verify)
 ├─ U5  Duplicate-project prevention + dead-project recovery (P1-#5, #6)
 └─ U6  Change-detection trigger + v2 schema use (P2 #7, #8)
U7  Single-source done-signal text              (P1-#7, independent)
U8  P2 spec-polish bundle                        (P2 + advisories, mostly independent)
U9  Two-document push (summary + full)           (R15, depends on U2/U6)
```

### U1. Reconcile discipline + config schema v1.1

**Goal:** Establish the shared READ+COMPARE primitive (with its per-path heal table), the existence-vs-lifecycle principle, and the schema fields the other units depend on. U1 owns the *foundation* — the shared step's definition, the schema, and the principle; the per-path behavioral requirements (R1 push, R2 scaffold, R3 status) live with U2/U3/U4 respectively and cite U1's primitive rather than being implemented inside U1.

**Requirements:** schema fields (supporting R7, R8), the Reconcile primitive + heal table (supporting R1–R6 by reference), R14. (Behavioral ownership: R1→U2, R2→U3, R3+R9→U4, R5→U5.)

**Dependencies:** none.

**Files:**
- Modify `skills/linear-project/SKILL.md` (add a "Reconcile state" subsection under Steps with the per-path heal table; extend the Config schema block; add the existence-vs-lifecycle principle to the top-of-file principles).

**Approach:**
- Add a named **Reconcile state** step defining the shared read+compare (`get_project(includeMilestones: true, includeResources: true)` → compare Linear reality against cached config) plus the per-path heal table from Decision 1 (status=report-only, scaffold=create-missing, push=adopt-or-update, create=via `list_projects`, dead-id=fail-loud). Define it once; later units cite the relevant row by name.
- Extend the Config schema: add `content_hash: <sha|null>` inside each `documents.<stage>` entry; add a top-level `previous_projects: []` list (entries `{project_id, url, archived_at}`). State that absent fields default to null/empty (v1 configs keep working). Note that `previous_projects` is write-mostly in v1.1 (populated by v2 create and dead-project recreate; no v1.1 read path consumes it beyond preserving the v1 mapping) — it earns its keep as a non-destructive record, not as a feature.
- Add to the principles block the existence-vs-lifecycle rule (Decision 1): Reconcile reads and acts on Linear *existence*; it never imports Linear-owned *lifecycle/state* as authoritative content input. git + config are authoritative for content; Linear owns project/milestone lifecycle *state* (R14).

**Patterns to follow:** the existing "State inspection" and "Config ↔ Linear divergence reconciliation" subsections in `SKILL.md` Step 5 — promote and generalize them into the named step rather than inventing a new shape.

**Test scenarios (validation traces):**
- Trace an existing v1 `.linear-project.yaml` (no `content_hash`, no `previous_projects`) through the revised schema prose → confirm it reads as valid with fields defaulting to null/empty.
- Trace the Reconcile step against a project where one milestone was deleted in the UI → confirm the prose directs a heal, not a duplicate.
- Confirm no step instructs reading Linear state as authoritative content input (R14).

**Verification:** The schema block documents the two new fields with null/empty defaults; a single "Reconcile state" step exists and is referenced (not re-specified) by U2–U6.

### U2. Idempotent document-push guard

**Goal:** Re-running a push never creates a duplicate Document.

**Requirements:** R1.

**Dependencies:** U1.

**Files:**
- Modify `skills/linear-project/SKILL.md` (Step 5 push engine; the `--push-brainstorm` / `--push-plan` flag behavior).

**Approach:** Before `save_document`, run Reconcile (U1): if `documents.<stage>.id` is set and resolves in Linear, route to the `--repush` update-by-id path; if a `{Stage} —` Document exists in Linear but not in config, adopt its id; only create (omit `id`) when neither config nor Linear has a matching Document. State explicitly that this guard applies to the explicit `--push-*` flags and the bare-run push, not only the smart default. Mirror the wording of the Step 4 milestone guard so the two read as the same discipline.

**Patterns to follow:** Step 4 "Idempotent read-then-create guard (required)" — reuse its structure verbatim in shape.

**Test scenarios (validation traces):**
- `--push-plan` run twice with a cached plan doc id → second run updates by id, creates nothing new.
- Bare run after Brainstorm + Plan already pushed → no new Documents.
- `{Plan} —` Document exists in Linear but config doc id is null (native-template path) → adopt, don't duplicate.

**Verification:** No push path reaches `save_document` without an id when a Document for that stage already exists in config or Linear.

### U3. Self-healing scaffold + loop recovery

**Goal:** A half-created project completes on the next run; a mid-loop failure never orphans ids.

**Requirements:** R2.

**Dependencies:** U1.

**Files:**
- Modify `skills/linear-project/SKILL.md` (Step 2 router "Has linear_project_id" row; Step 4 milestone loop).

**Approach:**
- Make the bare-router "Has `linear_project_id`" branch run the (idempotent) Step 4 scaffold every time before push/status, so any missing milestones are created. The guard already prevents duplicates, so this is safe.
- In the Step 4 loop: persist each milestone id to config immediately after each successful `save_milestone` (incremental writeback). Define the continue-on-error policy: on a single milestone failure, record successes, surface the failed stage in the summary, and rely on the next self-healing run to finish (transient vs terminal split per U8/R10).

**Patterns to follow:** the existing idempotent guard in Step 4; the Errors section's "preserve config, continue with other stages" phrasing (extend it to the create-lifecycle loop, which it currently doesn't cover).

**Test scenarios (validation traces):**
- Project created, loop dies after 3 of 6 milestones → next bare run creates the remaining 3, duplicates none.
- `save_milestone` fails on milestone 4 → ids for 1–3 are already in config; summary flags the failure.

**Verification:** The "Has project" router branch invokes Step 4; the loop's writeback is per-milestone, not end-of-loop; a continue-on-error policy is stated.

### U4. Read-back verification + drift-aware `--status`

**Goal:** Writes are confirmed before being recorded; `--status` detects drift.

**Requirements:** R3, R9.

**Dependencies:** U1.

**Files:**
- Modify `skills/linear-project/SKILL.md` (Steps 3, 4, 5 record-to-config moments; the `--status` definition and Step 7 summary data source).

**Approach:**
- After each `save_project` / `save_milestone` / `save_document`, confirm the call returned a non-error result with a non-null id (and, for documents, non-empty content) before writing it to config; if not, do not record, surface the failure, retry/abort per R10.
- Redefine `--status`: it MUST run Reconcile (U1) — `get_project(includeMilestones, includeResources)` — and report each stage's state against Linear, flagging divergence read-only. Step 7's status lines derive from the live read, not solely from cached `pushed_at`. `--status` writes nothing.

**Patterns to follow:** the existing `get_project(includeResources)` cross-check note in Step 5 — make it mandatory and read-only for `--status`.

**Test scenarios (validation traces):**
- Plan Document deleted in the UI; config still has its id → `--status` reports "MISSING in Linear — run to heal", writes nothing.
- `save_document` returns an error envelope → config is not updated; failure surfaced.

**Verification:** `--status` is documented as performing a live read and never writing; every config-record moment is gated on a verified write.

### U5. Duplicate-project prevention + dead-project recovery

**Goal:** No duplicate projects across machines; a dead project id fails loud.

**Requirements:** R4, R5.

**Dependencies:** U1, U4.

**Files:**
- Modify `skills/linear-project/SKILL.md` (Step 3 create lifecycle; Errors section; Step 2 router — the dead-project guard fires here, on the "Has `linear_project_id`" branch, before scaffold/push).
- Modify `skills/linear-project/README.md` (document the cross-machine duplication risk and the adoption behavior).

**Approach:**
- At create (Step 3): write the stable build-key marker (`linear-project-key: <sha of repo-remote-URL + brainstorm filename>`) into the project Brief so future adoption checks survive renames.
- Before create (Step 3): query Linear (`list_projects` under `team_id`) and match by build key → repo URL → name (Decision 3). **`list_projects` field-shape contingency:** if `list_projects` does not return each project's Brief/description, the build-key and URL arms cannot be evaluated from the list call alone — match by name first to get a small candidate set, then call `get_project` on each name-near candidate to read its Brief for the build-key/URL cross-check. The prose must name this two-step fallback rather than assume `list_projects` returns the Brief.
- If a match is found: surface the project's owner/lead + team (from the query result) and prompt to adopt its ids into config instead of creating. If multiple projects match (e.g. monorepo, same repo URL), list them and have the owner pick — never auto-adopt the first. Only create when no match or adoption is declined. Keep `.linear-project.yaml` gitignored (decision 3).
- **Authz boundary:** adopting an id the running user can *read* does not guarantee *write* access. If a later `save_milestone`/`save_document` on an adopted id returns 403, fail loud as a permissions error (distinct from a 401 re-auth, per U8/R10) — do not retry.
- **Concurrent-create residual:** after `save_project`, re-run the build-key query; if it now returns >1 matching project, surface a "duplicate detected — another run created a project concurrently" warning with a manual-merge hint. README documents that simultaneous first-runs on the same brainstorm can race and recommends one owner create first.
- Dead-project guard (Step 2 router, "Has `linear_project_id`" branch): if `get_project` on the cached `linear_project_id` returns not-found/archived, fail loud — but offer **confirm-to-clear** (the skill clears `linear_project_id` on user confirmation, same interaction shape as the Step 1 team-discovery prompt) rather than instructing a manual yaml edit: "the cached Linear project no longer exists — clear it and recreate? (or restore it in Linear)." On clear-and-recreate, push the dead `{project_id, url}` onto `previous_projects` with `archived_at` (symmetry with the v2 path, U6) so the dead id is preserved, not discarded. Never silently recreate from a dead id. Add the matching Errors entry.
- README: a short "Working across machines / teammates" note explaining that config is local, that the skill adopts an existing project rather than duplicating, how to point a fresh clone at an existing project, and the rename/concurrent-race residuals. **No real ids:** all README examples use placeholders (`<your-project-name>`, `https://github.com/<org>/<repo>`) — never the dogfood project's actual name, URL, `team_id`, or `project_id`.

**Patterns to follow:** the existing first-run team-discovery prompt (Step 1) for the adoption-confirmation interaction shape; the Errors section format.

**Test scenarios (validation traces):**
- Teammate B on a fresh clone (no config) runs the skill against the same brainstorm → adoption check finds project P-A by build key, offers to adopt, creates no P-B.
- P-A was renamed in the Linear UI after creation → build-key match still finds it (rename does not defeat adoption).
- `list_projects` returns no Brief field → trace the name-first → `get_project`-per-candidate fallback; confirm the build-key cross-check still runs.
- Two teammates run first-run concurrently → both create; post-create re-query detects the duplicate and warns.
- Adopted project the user can read but not write → `save_milestone` 403 → fail loud as permissions error, not a re-auth prompt.
- Config points to a project deleted in the UI → fail loud with confirm-to-clear; on confirm, dead id lands in `previous_projects`; no silent recreate, no tombstone write.
- No matching project in Linear → create proceeds normally, build-key marker written to Brief.

**Verification:** Step 3 writes the build-key marker and runs a pre-create query with the field-shape fallback + adopt path; the dead-project guard offers confirm-to-clear and archives to `previous_projects`; Errors covers "cached project not found/archived" and the 403-on-adopted-id case; README documents the cross-machine story with placeholder-only examples.

### U6. Change-detection trigger + v2 schema use

**Goal:** Evolved work triggers the classification prompt; v2 create preserves v1.

**Requirements:** R7, R8.

**Dependencies:** U1.

**Files:**
- Modify `skills/linear-project/SKILL.md` (Step 5 push records hash; Step 6 classification trigger and v2-create path).

**Scope note (R7 vs origin deferral):** the origin plan deferred "artifact drift detection / auto re-sync." R7 stays narrow to avoid reopening that: storing the `content_hash` to make re-push idempotent (R1) is squarely in scope. The *new* behavior is firing the Step 6 classification prompt when a bare run sees a changed-but-already-pushed artifact — without it, the change silently no-ops. This is the conscious, minimal extension that makes drift *visible* (prompt) without *auto-syncing* (the deferred part). Flagged for the owner's confirmation in the post-generation review.

**Approach:**
- On every push, record the artifact's normalized `content_hash` in config (U1 schema, Decision 4). On a bare run over an already-pushed stage, compare the git artifact's hash to the cached hash: equal → no-op; differing → surface the change and route to the Step 6 classification prompt (post-hoc milestone vs v2) instead of silently no-op'ing or blindly overwriting.
- v2-create path (Step 6b) — **strict ordering, verify before overwrite** (this path is itself a partial-failure surface the rest of the plan hardens, so it must not reintroduce the bug): (1) append the current active `{linear_project_id, url, archived_at}` to `previous_projects` and confirm it persisted; (2) create the new project and verify its id (U4 read-back); (3) only then swap the active `linear_project_id` and set `v2_of`. Never overwrite the active pointer before the v1 entry is durably in `previous_projects` and the new id is verified — an interruption must always leave a recoverable pointer to v1.

**Patterns to follow:** Step 6's existing post-hoc-vs-v2 prompt; decision 4 (hash-driven routing).

**Test scenarios (validation traces):**
- Plan pushed, then materially edited in git, then bare run → hash differs → classification prompt fires (not a silent no-op).
- Plan pushed, unchanged, bare run → hash equal → no-op.
- Same plan pushed from two OSes (CRLF vs LF) → normalized hash equal → no spurious classification prompt.
- v2 create → `previous_projects` gains the v1 entry; `v2_of` set; v1 ids still recoverable from config.
- v2 create interrupted after new-project create but before pointer swap → trace shows v1 still recoverable (entry already in `previous_projects`, active pointer not yet overwritten).

**Verification:** push records a normalized `content_hash`; a hash mismatch on an already-pushed stage triggers Step 6; v2 create archives-then-verifies-then-swaps so an interruption never loses the v1 mapping.

### U7. Single-source done-signal text

**Goal:** Done-signal stub text exists in exactly one place.

**Requirements:** R6.

**Dependencies:** none.

**Files:**
- Modify `skills/linear-project/SKILL.md` (Step 4d — replace the inline stub list with a reference).
- Modify `skills/linear-project/references/milestones.md` (hold the one authoritative stub block).
- Modify `skills/linear-project/references/native-template.md` and `skills/linear-project/README.md` (reference, don't restate).

**Approach:** Make `references/milestones.md` the sole home of the exact done-signal stub strings. `SKILL.md` Step 4d instructs the agent to use the stub strings from `references/milestones.md` rather than restating them. `native-template.md` and `README.md` link to `milestones.md` for exact wording (README's table may keep a human summary but points to the canonical source). Reconcile the already-drifted copies to a single correct version while consolidating.

**Patterns to follow:** the existing "read it as the single source of truth" instruction in Step 4 — make the prose actually honor it.

**Test scenarios (validation traces):**
- Grep the four files for done-signal phrasing → only `milestones.md` contains the canonical stub strings; others reference it.
- Confirm the consolidated stubs match the intended done-signals for all six stages (no drift survivors).

**Verification:** Exactly one file contains the stub text; the others reference it; no contradictory copies remain.

### U8. P2 spec-polish bundle

**Goal:** Resolve the remaining small, independent P2 findings.

**Requirements:** R10, R11, R12, R13, R14.

**Dependencies:** none. (U1 names the write/reconcile sites `--dry-run` must wrap, but these are small independent edits to existing call sites and do not require U1's reconcile prose to be finalized first.)

**Files:**
- Modify `skills/linear-project/SKILL.md` (Errors section; Step 1 team handling; `--repush` definition; `--dry-run` handling; create-field note; MCP content note).

**Approach (each a small, self-contained edit):**
- **Retry/backoff (R10):** add to Errors — on transient errors (timeout, 429, 5xx) retry the failed call up to a small bounded N (≤3) with exponential backoff. Split the auth/authz cases: **401** → fail loud with a re-auth hint (token expired); **403** → fail loud with a permissions message ("the Linear token lacks write access to this project — check team membership / project access"), *not* a re-auth prompt (re-auth won't help, and 403 is a realistic outcome of the U5 adopt path). Other 4xx → fail loud. Never retry 401/403/4xx.
- **Wrong team_id (R11):** after reading a cached `team_id`, cross-check against `list_teams`; fail loud if absent/inaccessible. Add an Errors entry.
- **Dead-tool reference sweep (R14 / inherited):** the verified MCP surface has `get_project(includeMilestones)`, `list_projects`, `list_teams`, and the `save_*` setters — there is **no** `get_milestone` and the skill standardizes milestone reads on `get_project(includeMilestones)`. Grep `SKILL.md` + references for any inherited `list_milestones` / `get_milestone` references (the origin plan asserted these exist) and replace them with `get_project(includeMilestones)` so no reconcile path calls a tool that isn't on the surface.
- **`--repush` guards (R12):** if `documents.<stage>.id` is null, refuse with "nothing to re-push for `<stage>` — run `--push-<stage>` first"; validate the `[stage]` arg against `{brainstorm, plan}`.
- **`--dry-run` enforcement (R13):** state at the top of Steps that `--dry-run` suppresses ALL `save_*` calls and config writes (including first-run discovery — print `would: write team_id`); the `would:` prefix wraps each write site, not just the summary. Clarify prompts are simulated/skipped.
- **Create sets title+description only (R14):** note in Step 3 that create sets name/summary/description (+ milestones) and does not write or later overwrite Linear-owned lifecycle/state fields.
- **Real newlines (R14):** add a one-line note to the MCP target section that `save_*` content uses real newlines, not literal `\n`.

**Patterns to follow:** the existing Errors section entries; the R4 "There is no project-link MCP tool" point-of-use note style for the create-field and team_id notes.

**Test scenarios (validation traces):**
- `--repush plan` when plan never pushed → refusal with hint; `--repush worka` → rejected (invalid stage).
- `--dry-run` on a fresh config → prints `would:` for team_id write and every save; writes nothing.
- Cached `team_id` not in `list_teams` → fail loud.

**Verification:** Each P2 item is reflected in the relevant section; `--dry-run` no-write is enforced per call site; retry policy is bounded.

### U9. Two-document push (summary + full)

**Goal:** Each artifact-bearing stage pushes a plain-language summary Document (primary) plus the full markdown Document it links to, idempotently, with the milestone synopsis pointing at the summary.

**Requirements:** R15.

**Dependencies:** U2 (the idempotent push guard the summary path reuses), U6 (the `content_hash` change-detection that governs summary regeneration). The schema fields extend U1's `documents.<stage>` block.

**Files:**
- Modify `skills/linear-project/SKILL.md` (Config schema; Step 5 push engine; `--repush`, `--status`, divergence reconciliation; the "Why two Documents" principle; frontmatter + intro description).
- Modify `skills/linear-project/references/native-template.md` (manual two-Document procedure + parity item).
- Modify `skills/linear-project/README.md` ("Done means" wording + a "Two Documents per stage" subsection).

**Approach:**
- Schema: add `summary_id` / `summary_pushed_at` to each `documents.<stage>` entry, additive and null-defaulted (`documents.<stage>.id` keeps meaning the full Document — backward-compatible with v1.0/v1.1). Add a "Why two Documents per stage" paragraph stating `content_hash` lives on the full Document and the summary is regenerated whenever the full changes.
- Step 5: push the **full** Document first (title `{Stage} (full) — {Project Name}`) via the U2 guard against `documents.<stage>.id`; then **generate a plain-language summary** from the full artifact, end it with a link to the full Document, and push it (title `{Stage} — {Project Name}`) via the same guard against `summary_id`. Point the milestone synopsis at the summary. Both pushes obey the read-back rule (U4).
- Fallback matching: two disjoint title prefixes — `{Stage} (full) —` → `id`, `{Stage} —` → `summary_id`. State that `{Stage} (full) —` does not start with `{Stage} —`, so summary prefix-match is unambiguous.
- `--repush` and divergence reconciliation: re-push/recreate **both** Documents; the summary is regenerated from the (updated) full artifact, never independently hashed. `--status` checks both and flags a stage missing either as divergent.

**Patterns to follow:** the U2 idempotent push guard (reuse its shape for both the full and summary pushes); the U4 read-back rule; the existing milestone-synopsis update in Step 5.

**Test scenarios (validation traces):**
- First push of Plan → two Documents created (`Plan (full) — …` and `Plan — …`); summary links to full; milestone synopsis links to the summary; config records both `id` and `summary_id`.
- Re-run push with both ids cached and resolving → both update by id, nothing duplicated.
- Plan edited in git, then `--repush plan` → full updates + `content_hash` re-recorded; summary regenerated from the new full and updated by `summary_id`.
- Summary Document deleted in the UI, full intact → `--status` flags "summary MISSING"; a mutating run regenerates the summary and re-caches `summary_id`, leaving the full untouched.
- Native-template project with `Plan (full) —` and `Plan —` Documents but empty config → adoption maps each to the right slot by prefix (no duplication, no cross-assignment).
- v1 config with no `summary_id` (pre-R15) → reads as valid; next push back-fills the summary.

**Verification:** Step 5 pushes two Documents per stage with disjoint title prefixes; the milestone synopsis links to the summary; `summary_id`/`summary_pushed_at` exist in the schema with null defaults; `--repush`/`--status`/divergence all cover both Documents; the summary carries no independent `content_hash`; native-template + README document the two-Document model.

---

## System-Wide Impact

- **Config compatibility:** the schema gains fields but stays backward-compatible — the live dogfood `.linear-project.yaml` at `~/.claude/.linear-project.yaml` must keep working without manual migration (validated in U1).
- **Distributable-template purity:** all changes keep `.linear-project.yaml` gitignored and add no consumer-specific state to the shipped skill. The README gains a cross-machine section but no ids.
- **The skill reviewing itself:** this plan flows through the same `/linear-project` Linear project — it is a candidate post-hoc milestone (incremental hardening, spine intact) rather than a v2, per the Step 6 classification the plan itself hardens.
- **No Atlas surface touched.**

---

## Risks & Mitigations

- **Over-abstraction of the reconcile step.** Generalizing the existing Step 5 reconciliation into a shared step risks making it vague. Mitigation: keep it concrete (named MCP calls, explicit divergence cases) and have units cite it rather than re-specify it.
- **Schema change breaks the live config.** Mitigation: additive fields with null/empty defaults; U1 explicitly traces the existing v1 config.
- **Adoption check false-negatives.** Renamed projects and edited Briefs are now closed by the stable build-key marker (Decision 3); the URL/name arms are fallbacks. The genuine residual is the **concurrent first-run race** — `list_projects`-then-create is not atomic, so two simultaneous first-runs on the same brainstorm can both create. The Linear MCP has no create-if-not-exists primitive, so this cannot be fully closed in-plan; mitigation is post-create re-query detection + a README note recommending one owner create first. A strict improvement over today's zero-check behavior, with the residual named rather than hidden.
- **Over-precise build key.** The build key derives from repo-remote-URL + brainstorm filename; a moved/renamed brainstorm file or a changed remote would mint a new key and miss the existing project, falling back to URL/name. Acceptable — the fallbacks catch it and a missed adoption degrades to the documented duplicate residual, not data loss.

---

## Verification

The pass is complete when:
- Each requirement R1–R15 is reflected in the named files and traceable to its unit.
- Each artifact-bearing stage pushes two Documents (summary + full) with disjoint title prefixes; the milestone synopsis links to the summary; `summary_id` exists in the schema with a null default (R15/U9).
- The seven P1 validation traces (duplicate-doc, half-create heal, loop recovery, drift-aware status, duplicate-project, dead-project, single-source done-signal) pass when walked through the revised prose.
- A `--dry-run` of a full create+push writes nothing and prints `would:` at every mutation site.
- The existing `~/.claude/.linear-project.yaml` still validates against the v1.1 schema.
- `grep` confirms done-signal stub text lives only in `references/milestones.md`.
- `grep` confirms no `get_milestone` / `list_milestones` references survive in `SKILL.md` or references.
- The README documents the cross-machine/adoption story, the drift-aware `--status` output, and the confirm-to-clear recovery flow — using placeholder ids only (no real `team_id`, `project_id`, name, or URL).
- The content-hash normalization rule (LF, strip trailing whitespace, exclude frontmatter, SHA-256) is stated in `SKILL.md`.
- No Atlas reference exists anywhere in the skill.

---

## Deferred to Implementation

- Exact hash algorithm beyond "SHA-256 over the normalized body" (the normalization rule itself is now specified in Decision 4, not deferred).
- Exact backoff curve within the bound (N ≤ 3, exponential) for transient MCP errors.
- Whether `--status` drift output is a table or a per-stage list (formatting detail).
- Whether `list_projects` returns the project Brief/description, or whether the name-first → `get_project`-per-candidate fallback (U5) is always required — confirm against the live MCP at implementation time.
