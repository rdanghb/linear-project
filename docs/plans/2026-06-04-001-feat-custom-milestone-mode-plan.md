---
date: 2026-06-04
type: feat
status: completed
origin: docs/brainstorms/2026-06-04-linear-project-custom-milestone-mode-requirements.md
title: "feat: Custom-milestone mode for /linear-project"
---

# feat: Custom-Milestone Mode for /linear-project

Add a second path to the existing `/linear-project` skill for ad hoc operations projects that don't fit the fixed six-milestone Compound Engineering (CE) spine. A project-kind question on fresh projects routes to either the unchanged CE flow or a new custom-milestone flow that runs inline lightweight discovery (the forcing function), elicits user-defined milestones, and pushes the thinking as project-level Discovery + Plan documents while the user's milestones track execution.

**Origin:** `docs/brainstorms/2026-06-04-linear-project-custom-milestone-mode-requirements.md`

---

## Problem Frame

The shipped `/linear-project` skill (`SKILL.md`, hardened to v1.1) is built entirely around the fixed CE spine: it sources artifacts from `docs/brainstorms/*-requirements.md` and `docs/plans/*-plan.md`, scaffolds six named milestones, and pushes stage artifacts as milestone-attached Documents. That shape fits product/feature builds but not the ad hoc, manual-task ops work that fills much of RevOps' workload — list-building, vendor evals, data-matching trials — where the real phases are domain milestones (Justin's "Franchisor", "Clay") and there is no AI Review / code review stage.

The deeper problem is behavioral: Lee and Justin jump straight to Plan mode and start solving without a discovery step. The current skill assumes a completed `/ce-brainstorm` already exists, so it does nothing to close that gap. The custom path is worth building only if it carries the forcing function with it — you cannot get a Linear project out of an ops idea without first answering "what are you solving, and what's uncertain about it?" That discovery-forcing is the CE grounding for ops work — not imposing CE's review milestones.

This plan adds the custom path **as a parallel branch**, not as conditionals threaded through the existing CE steps, so the CE path stays byte-for-byte unchanged (origin SC3).

---

## Key Technical Decisions

**D1. Parallel branch, not woven conditionals.** A single mode-routing gate at the top of the smart-default router (`SKILL.md` Step 2) dispatches to either the existing CE steps (untouched) or a new set of custom-path steps. Genuinely mode-agnostic primitives — Reconcile state, first-run team discovery, the read-back rule, the retry/error policy, `--dry-run` write-suppression, the create-lifecycle field derivation — are reused **by reference**, not duplicated. Rationale: protects the CE path (SC3), keeps each path readable, avoids re-hardening shared logic.

**The push engine is NOT mode-agnostic and must not be threaded with `mode` conditionals.** The existing Step 5 push engine is structurally a *two-Document* pipeline: it pushes a full Document (a.1), generates and pushes a plain-language summary (a.2), then points the stage milestone synopsis at the summary (b). It depends on `{Stage} (full) —` / `{Stage} —` prefix-disjointness and stores `summary_id`. The custom path pushes a *single* Document per slot with no summary and no milestone link (D5). Reuse here is therefore **not** "call Step 5 by reference" — that would either duplicate a stripped-down guard (contradicting the no-duplication claim) or force `mode` conditionals into Step 5's two-Document control flow (the woven coupling this decision forbids, and the single highest-risk move against SC3). Resolution: **extract the a.1 idempotent push-guard mechanics — Reconcile Push row → update-by-id / adopt-by-title / else-create → read-back — as a single-Document primitive that both paths call.** The CE path calls it twice (full, then summary) and keeps a.2 + b on top; the custom path calls it once per slot and adds neither a.2 nor b. This makes the shared surface genuinely mode-agnostic and puts the extraction (not a `mode` branch inside Step 5) on the SC3 hardening checklist.

**D2. `mode` field drives the fork; absent = `ce` (backward compatible); a Brief marker makes mode survive a fresh clone.** Config schema bumps to v1.2 with a top-level `mode: ce | custom`. An existing v1/v1.1 config with no `mode` field is treated as `ce` — the current dogfood project and any prior project keep working unchanged. Mode is written once at create time to local config AND as a `linear-project-mode: <mode>` marker in the Linear project Brief, alongside the existing `linear-project-key` build-key marker. Because `.linear-project.yaml` is gitignored, a teammate on a fresh clone has no local mode; the adoption path reads the Brief marker so an adopted project re-establishes its mode **before** any scaffold or push runs. Subsequent runs, `--status`, and `--dry-run` read mode from config (or the Brief marker on a fresh clone) so they know which path the project uses. **Guard:** the CE Step 4 six-milestone scaffold must refuse to run against a project whose Brief marker says `mode: custom` (and the custom milestone guard refuses a `mode: ce` project), so a lost-config re-run can never CE-fy a custom project or vice versa.

**D3. Custom milestones are an ordered list, not the fixed stage map.** For `mode: custom`, the `milestones:` block is an ordered list of `{name, id}` objects (user-defined phases) instead of the six fixed stage keys. The CE `milestones:` stage-keyed map is unchanged for `mode: ce`. The two shapes are disjoint and selected by `mode` — no run ever has to disambiguate.

**D4. Inline-generated content is written to local git markdown first, then pushed (confirmed call-out); custom artifacts use disjoint filename globs.** The custom path generates Discovery and Plan content from the inline conversation, writes them to local files, and only then pushes to Linear. This preserves the skill's core principle — *git is canonical for content, Linear is a visibility snapshot* — and means the custom path sources from a git file rather than special-casing a Linear-only artifact. Re-runs detect change via the same `content_hash` mechanism. **Filename collision rule (load-bearing, not deferred):** custom artifacts must NOT share a glob with CE artifacts. Discovery → `docs/brainstorms/*-discovery.md` (disjoint from CE's `*-requirements.md`). Plan → `docs/plans/*-ops-plan.md` (disjoint from CE's `*-plan.md`). The CE push engine's Step 5a Plan glob is tightened to exclude `*-ops-plan.md` so a mixed repo can never cross-match: a CE run cannot glob a custom plan, an external `/ce-plan` or `/ce-work` scan cannot ingest an ops plan as a build plan, and two custom projects in one repo stay separable by slug. This is the load-bearing property; the exact slug prefix is the only wording detail.

**D5. Single plain-language Document each for the custom path (confirmed call-out).** The custom path pushes one Discovery Document and one Plan Document, each plain-language. It does NOT use the CE path's summary+full two-Document split — custom-path docs are born legible from the inline conversation, so a separate summary adds complexity for no legibility gain. Both paths push **project-scoped** Documents via the same `save_document(project=...)` call (the only Linear Document parent the verified MCP surface supports — there is no milestone-attached Document mode). The actual deltas from the CE push are therefore: (1) ONE Document per slot instead of two, and (2) NO milestone synopsis link (Step 5b is skipped, per D1 and R10). `content_hash` lives on each single Document directly.

**D6. Discovery question set and elicitation heuristics live in a new reference file.** `references/custom-milestone-mode.md` carries the discovery question core, the stopping condition, the adaptive paste-vs-interview heuristics, and the doc-generation shape. `SKILL.md` gets the routing gate + custom-path steps + a pointer to the reference. Rationale: SKILL.md is already 300 dense lines; this mirrors the existing `milestones.md` / `native-template.md` reference pattern.

**D7. `--push-*` / `--repush` semantics for custom mode.** The CE flags `--push-brainstorm` / `--push-plan` are stage-named and stay CE-only. Custom mode re-pushes by re-running (`/linear-project` over an existing custom project regenerates/updates the project-level Documents and reconciles milestones via the change-detection path). `--repush [stage]` validates `[stage]` against the project's actual mode: in custom mode the valid values are `{discovery, plan}`; a CE stage name is rejected with a mode-aware hint, and vice versa.

---

## Output Structure

```
skills/linear-project/
  SKILL.md                              # MODIFY — routing gate + custom-path steps + config schema
  README.md                             # MODIFY — document the mode question + custom usage
  references/
    custom-milestone-mode.md            # CREATE — discovery set, elicitation, doc-gen guidance
    milestones.md                       # MODIFY — scope note: CE-spine only
    native-template.md                  # MODIFY — scope note: manual path is CE-spine only
  docs/
    brainstorms/*-discovery.md          # (runtime output of the custom path, not shipped; disjoint from CE *-requirements.md)
    plans/*-ops-plan.md                 # (runtime output of the custom path, not shipped; disjoint from CE *-plan.md)
```

---

## Implementation Units

This is a prose-instruction skill (markdown), not executable code — there is no automated test harness. "Verification" for each unit is a **dogfood acceptance scenario**: run the skill (or `--dry-run` where a real write is undesirable) and confirm the described behavior. Each unit's scenarios trace to the origin Success Criteria (SC1–SC4).

### U1. Config schema v1.2 — mode field + custom-mode blocks

- **Goal:** Define and document the v1.2 config shape that represents a custom-milestone project, backward-compatible with v1.1.
- **Requirements:** Origin R2 (mode recorded in config), R6/R7 (user-defined milestone list), R9 (project-level docs); SC4 (mode legible from config).
- **Dependencies:** none.
- **Files:** `SKILL.md` (the `## Config — .linear-project.yaml` section).
- **Approach:** Add top-level `mode: ce | custom` (D2). Document that absent `mode` = `ce`. Add the custom-mode variants: `milestones:` as an ordered list of `{name, id}` (D3); `documents:` with `discovery` and `plan` slots, each `{ id, pushed_at, content_hash }` (single Document, no `summary_id`, per D5). Keep the existing CE stage-keyed `milestones` and two-doc `documents` blocks documented as the `mode: ce` shape. State explicitly that the two shapes are disjoint and selected by `mode`. Document that mode is also persisted as a `linear-project-mode: <mode>` marker in the Linear project Brief (D2) so it survives a fresh clone where gitignored config is absent. Note `content_hash` normalization is the same rule as the CE path (reuse, do not restate the algorithm).
- **Patterns to follow:** the existing v1.1 schema block and its "Schema is v1.1 and backward-compatible" prose in `SKILL.md`.
- **Test scenarios:**
  - Covers SC4. A custom project's config shows `mode: custom`, an ordered milestone list with ids, and `documents.discovery` / `documents.plan` single-doc slots.
  - A pre-existing config with no `mode` key is interpreted as `ce` (documented default); the current dogfood `.linear-project.yaml` remains valid unchanged.
  - Schema prose states the disjoint-by-mode rule so an implementer never has to disambiguate a list-vs-map milestones block.
- **Verification:** The Config section documents both shapes, the `mode` field, and the absent-defaults-to-ce rule; no contradiction with the existing v1.1 description.

### U2. Mode-routing gate in the smart-default router

- **Goal:** On a fresh project, ask the project-kind question before any brainstorm check, persist the choice, and branch to CE or custom.
- **Requirements:** R1 (single project-kind question before other work), R2 (mode persisted), R3 (custom path needs no prior brainstorm); SC3 (CE path unchanged).
- **Dependencies:** U1.
- **Files:** `SKILL.md` (Step 2 smart-default router; Invocation section).
- **Approach:** Insert a mode gate at the top of the "No `linear_project_id`" branch of the Step 2 router (D1). Fire the blocking question tool: "Standard CE build (fixed six milestones) or a custom-milestone ops project?" Persist `mode` to config immediately (read-back rule) and write the `linear-project-mode` Brief marker at create time (D2). Then dispatch: `ce` → existing create→scaffold→push flow (Step 3/4/5, unchanged); `custom` → the new custom-path steps (U4). The existing "No project + No brainstorm → stop, run /ce-brainstorm" rule moves **inside** the `ce` branch — it must not fire before the mode question, because custom mode legitimately has no brainstorm. **Both router branches fork on mode, not just the fresh-project branch.** The "Has `linear_project_id`" branch reads `mode` (from config, or the Brief marker after adoption on a fresh clone) **after** the mode-agnostic dead-id guard, then routes: `ce` → the existing Step 4 scaffold + Step 5 two-doc push (runs every time, unchanged); `custom` → the U4 custom reconcile/heal (ordered-list milestone guard + single project-level doc push), explicitly bypassing the Step 4 six-milestone scaffold and the Step 5 two-doc push. The Step 4 scaffold carries the D2 guard: it refuses to run against a project whose Brief marker says `mode: custom`. Document the gate in the Invocation section (bare `/linear-project` on a fresh repo now asks project-kind first).
- **Execution note:** This is the highest-risk unit for SC3 — verify the CE branch's text and behavior are unchanged after the gate is inserted (the gate wraps, it does not edit, the CE steps), AND verify the "Has project" re-run branch routes custom projects away from the Step 4 scaffold.
- **Patterns to follow:** the existing Step 2 router table and the Step 1 team-discovery prompt shape (blocking question, persist, continue — not terminal).
- **Test scenarios:**
  - Covers SC1. Fresh repo + bare `/linear-project` → project-kind question fires before anything else.
  - Covers SC3. Fresh repo + "CE build" answer → identical behavior to today (brainstorm-gated create→scaffold→push); a repo with no brainstorm still stops with the run-/ce-brainstorm message *inside* the CE branch.
  - Covers R3. Fresh repo with NO brainstorm + "custom" answer → proceeds into discovery, does NOT stop on the missing-brainstorm rule.
  - Re-run on an existing custom project reads `mode: custom` from config and routes to the custom reconcile path, not the CE scaffold.
  - Covers D2 fresh-clone durability. A custom project re-run with NO local config adopts by build-key, reads `linear-project-mode: custom` from the Brief, and routes to the custom reconcile path — the Step 4 CE scaffold never fires and the project's user-defined milestones are not joined by a CE spine.
  - The Step 4 scaffold guard refuses to run against a `mode: custom` Brief-marked project (and the custom milestone guard refuses a `mode: ce` project).
- **Verification:** Router documents the mode gate on BOTH branches, the CE branch is unchanged, the missing-brainstorm stop is scoped to CE mode only, and a custom re-run (with or without local config) never reaches the CE scaffold.

### U3. New reference — discovery set, elicitation, doc generation

- **Goal:** Author `references/custom-milestone-mode.md` carrying the inline discovery question core, stopping condition, adaptive elicitation heuristics, and Discovery/Plan doc shape.
- **Requirements:** R3/R4 (inline lightweight discovery, forcing function), R5 (brainstorm open decisions), R6 (accept both paste-structured and fuzzy-goal).
- **Dependencies:** none (content reference; wired in U4).
- **Files:** `references/custom-milestone-mode.md` (create).
- **Approach:** Define a **lightweight discovery core** (one question at a time, scope-appropriate): problem being solved, beneficiary, what's uncertain, and the open decisions embedded in the work. Specify the **forcing-function rule with an explicit floor and ceiling** so the central behavioral bet (R-B) is falsifiable, not a self-referential hope. *Floor (non-skippable):* even when the owner arrives with milestones already pasted (the SC2 Franchise case), the owner MUST answer at least the "what's uncertain / what decision is open" question before a project can be created — pasted milestones satisfy elicitation (origin F3) but NOT discovery (origin F2), so they do not let the skill skip discovery. *Ceiling:* discovery is capped at a small fixed number of questions (finalize the exact count during authoring) so "lighter than `/ce-brainstorm`" is measurable, not aspirational. Specify the **stopping condition**: discovery is sufficient once the floor is satisfied AND the milestones and their open decisions are clear enough to draft the Discovery + Plan docs — the floor binds first, so "clear on arrival" can never short-circuit the uncertainty question. Define **adaptive elicitation** (R6): detect whether the owner pasted structured milestone bullets (→ structure into the ordered milestone list in the owner's order, then brainstorm each open decision) or brought only a fuzzy goal (→ interview to draw phases out). Specify **solution brainstorming** (R5): for embedded decisions ("verify existing vs net-new", "match existing customers in DB"), offer creative options, don't just transcribe. Define the **doc-generation shape**: a plain-language Discovery doc (problem, beneficiary, uncertainties, brainstormed options) and a plain-language Plan doc (the milestones + approach per phase), both written to local git markdown (D4) and pushed as single project-level Documents (D5). Keep discovery deliberately lighter than full `/ce-brainstorm` (R4 / Risk: too-heavy forcing function backfires). Use the Franchise Lead List (origin SC2) as the worked example.
- **Patterns to follow:** the prose/structure conventions of `references/milestones.md` and `references/native-template.md`; the one-question-at-a-time discipline from the CE brainstorm skill.
- **Test scenarios:**
  - Covers SC2. The Franchise example (pasted M1: Franchisor / M2: Clay bullets) maps to: structured milestone list in order, a Discovery doc capturing the open decisions, brainstormed options for "verify existing vs net-new" and "match existing customers in DB".
  - Covers R6 (fuzzy path). A bare goal with no milestones triggers the interview branch that derives phases.
  - Covers R3/R4. The reference states the forcing-function rule (no create without discovery) and that discovery is lighter than full ce-brainstorm.
  - Covers SC1 floor. A paste-structured run (Franchise bullets) that has NOT answered the uncertainty/open-decision question cannot create a project — the floor blocks it even though milestones are clear on arrival.
- **Verification:** The reference fully specifies discovery core, the floor-and-ceiling stopping condition, both elicitation branches, solution brainstorming, and doc shape, with the Franchise worked example.

### U4. Custom-path steps in SKILL.md

- **Goal:** Add the custom-path execution steps: inline discovery → milestone elicitation → write local docs → create project → push project-level Discovery + Plan Documents → create user-defined milestones.
- **Requirements:** R3/R4/R5 (inline discovery), R6/R7 (milestones), R8 (project page populate), R9 (project-level docs), R10 (milestones as execution-only).
- **Dependencies:** U1, U2, U3.
- **Files:** `SKILL.md` (new custom-path step block, parallel to Steps 3–5; pointer to `references/custom-milestone-mode.md`).
- **Approach:** Author a custom-path step block that: (1) runs inline discovery per the reference (U3) — the forcing function, floor-gated; (2) elicits/structures milestones into the ordered list; (3) writes Discovery + Plan to local git markdown with the disjoint `*-discovery.md` / `*-ops-plan.md` globs (D4); (4) creates the project via `save_project` reusing the existing create-lifecycle **field derivation** (Name/Short Description/Brief from the discovery, priority + dates prompted, repo URL + build-key marker + the `linear-project-mode: custom` marker in the Brief) — reuse Step 3's page-population fields and adoption query **by reference**, do not duplicate. *Adoption-query scope:* reuse only the page-population fields (origin R8's list) and the build-key/repo dedup match; do NOT carry any CE-spine-specific prompts (e.g. stage readiness) into the custom path; (5) pushes Discovery + Plan as single project-scoped Documents (D5) by calling the **single-Document push-guard primitive extracted in D1** once per slot — it does NOT invoke Step 5 a.2 (summary generation) or Step 5 b (milestone synopsis link); (6) creates the user-defined milestones as plain execution phases (no artifact pushed into them, R10) using an idempotent read-then-create guard analogous to Step 4 but over the ordered list instead of the fixed spine, carrying the D2 reverse-guard (refuse if the project's Brief marker is `mode: ce`). Reuse Reconcile state (Push/Scaffold/Create rows), the read-back rule, retry policy, and `--dry-run` suppression **by reference**.
- **Execution note:** Reuse shared primitives by citing them; the unit's own new logic is the discovery→elicitation→doc-write sequence, the single-Document push calls (no a.2, no b), and the ordered-list milestone guard.
- **Patterns to follow:** Step 3 (create lifecycle, adoption query, read-back), Step 4 (idempotent milestone guard), Step 5 (push engine, idempotent push guard) in `SKILL.md`.
- **Test scenarios:**
  - Covers SC1/SC2. Custom path end-to-end (dry-run): discovery fires, milestones structured, local docs written, project + Discovery/Plan Documents + user-defined milestones previewed; no write under `--dry-run`.
  - Covers R9/R10. Discovery + Plan land as project-scoped Documents (single each, no summary); user-defined milestones are created with NO artifact attached and NO synopsis link (Step 5b skipped).
  - Covers R10 idempotency. Re-running the custom path does not duplicate milestones or Documents (read-then-create + push guard hold over the ordered list and single docs).
  - The custom milestone guard creates only milestones absent by name, in the owner's order, healing a partially-created list (parity with Step 4's self-heal).
- **Verification:** Custom path produces, on a real or dry run, a project with user-defined milestones and two project-level plain-language Documents, sourced from local git markdown, with no CE spine imposed.

### U5. Custom-mode status, repush, dry-run, and errors

- **Goal:** Extend `--status`, `--repush`, the Step 7 summary, and the Errors section to handle `mode: custom`.
- **Requirements:** R2/SC4 (mode legible, re-runs behave per path); origin Outstanding-question (deferred): `--repush` semantics for custom.
- **Dependencies:** U1, U4.
- **Files:** `SKILL.md` (Step 5 `--status` + `--repush` subsections; Step 7 summary; Errors).
- **Approach:** `--status` reads `mode` and, for custom, runs Reconcile state (`--status` row, read-only) reporting the user-defined milestones and the Discovery/Plan Document state against live Linear (drift-aware, never writes). `--repush [stage]` validates `[stage]` against the project's mode (D7): custom valid values `{discovery, plan}`; reject a CE stage name in a custom project (and vice versa) with a mode-aware hint; refuse re-push of a never-pushed doc. Extend the Step 7 summary template with a custom-mode variant (list the user-defined milestones + Discovery/Plan status instead of the fixed six-stage block); CE summary unchanged. Add/extend Errors: custom path with empty discovery / unsatisfied floor (forcing function not met) → do not create; a `--repush`/`--push-*` stage-name that doesn't match the project's mode → fail loud with the mode-aware hint; a mis-picked mode → point at the documented recovery path (archive the Linear project, clear `linear_project_id`/`mode` from config, re-run), per R-E. The cross-mode `--repush` rejection is retained as intentional footgun-prevention hardening (it backstops the D2 mode-confusion failure mode), not deferred — a one-line guard, not a new flow.
- **Patterns to follow:** existing `--status` drift-aware rules, `--repush` validation, and the Step 7 summary block in `SKILL.md`.
- **Test scenarios:**
  - Covers SC4. `--status` on a custom project lists user-defined milestones + Discovery/Plan state from live Linear, writes nothing.
  - `--repush plan` on a custom project re-snapshots the Plan Document; `--repush discovery` on a custom project re-snapshots the Discovery Document; `--repush brainstorm` on a custom project is rejected with a mode-aware hint.
  - `--repush discovery` on a CE project is rejected (stage not valid for CE mode).
  - Step 7 summary renders the custom-mode variant for custom projects and the unchanged six-stage block for CE projects.
  - `--dry-run` over the custom path suppresses every write (project, docs, milestones, config, local markdown) with `would:` prefixes.
- **Verification:** Status/repush/summary/errors all branch correctly on `mode`; CE-mode output is unchanged; custom-mode output is coherent and drift-aware.

### U6. Docs — README, native-template, milestones scope notes, frontmatter

- **Goal:** Document the new mode for users and add scope notes to the CE-spine references so they aren't mistaken as covering custom mode.
- **Requirements:** R1 (the mode question is user-facing); origin Scope Boundaries (no rename; one branched skill).
- **Dependencies:** U2, U4 (so docs describe the shipped behavior).
- **Files:** `README.md`, `references/native-template.md`, `references/milestones.md`, `SKILL.md` (frontmatter `description`).
- **Approach:** `README.md` — add a section explaining the project-kind question and the custom-milestone path (when to use it: ad hoc/manual ops projects); update "What it does NOT automate" and the workflow table to reflect both paths; clarify the discovery forcing function; document the mode mis-pick recovery path (R-E: archive the Linear project, clear config, re-run) and that mode is one-shot at create time. `references/milestones.md` — add a scope note at the top that it is the **CE-spine** source of truth and does not govern custom-mode milestones. `references/native-template.md` — add a scope note that the manual fallback covers the CE spine only; custom-milestone projects are skill-only (no manual parity table). `SKILL.md` frontmatter `description` — extend to mention the custom-milestone mode so the skill advertises both paths. Do NOT rename the skill (origin scope boundary).
- **Patterns to follow:** existing `README.md` structure and the reference docs' note style.
- **Test scenarios:**
  - `Test expectation: none -- documentation only, no behavioral change.` Verified by inspection: README describes the mode question + custom path; both references carry CE-spine scope notes; frontmatter mentions both modes; skill name unchanged.
- **Verification:** A reader of the README understands when and how to use the custom path; the references no longer imply they govern custom mode; the skill is not renamed.

---

## System-Wide Impact

- **CE path (existing users / the live dogfood project):** must remain byte-for-byte behaviorally unchanged (SC3). Two surfaces touch CE-shared code: (1) the Step 2 router gate wraps rather than edits the CE branch; (2) the push engine's a.1 guard is extracted into a single-Document primitive the CE path now calls twice (full, summary) — the CE call sequence and output are unchanged, but this is a refactor of shared code and is on the SC3 hardening checklist (R-A). The absent-`mode`-defaults-to-`ce` rule (D2) keeps the current `.linear-project.yaml` valid. U1/U2's execution notes and tests guard both surfaces.
- **External CE pipeline (`/ce-plan`, `/ce-work`):** these scan `docs/plans/*-plan.md`. The custom path's `*-ops-plan.md` glob (D4) is disjoint, so an ops plan is never ingested as a build plan.
- **Config consumers:** only this skill reads `.linear-project.yaml`. The schema bump is additive; no external consumer. Mode is mirrored to the Linear project Brief (D2) so it survives a gitignored-config-absent fresh clone.
- **Linear MCP surface:** no new tools required — custom path reuses `save_project`, `save_milestone`, `save_document`, `get_project`, `list_projects`, `list_teams`. Documents are project-scoped via `save_document(project=...)` — the same call (and the only Document parent the verified MCP supports) already used by the CE push.
- **Zero Atlas coupling:** unchanged hard constraint — no `.atlas-config.yaml`, no vault paths (origin Scope Boundaries).

---

## Risks & Mitigation

- **R-A. Breaking the CE path while inserting the gate or touching the push engine.** Highest risk. The two specific SC3 surfaces are (1) the Step 2 router gate and (2) the push engine. *Mitigation:* parallel-branch architecture (D1); the gate wraps the CE branch; the push guard is **extracted** as a single-Document primitive both paths call rather than `mode`-branched inside Step 5 (D1) — the CE path's call sequence (push full, push summary, link milestone) is unchanged; U2 carries an execution note and explicit "CE unchanged" test scenarios (router AND re-run branch); the absent-mode default plus Brief marker (D2) protect existing configs and fresh clones.
- **R-B. Forcing-function backfires (discovery feels as heavy as full ce-brainstorm → users route around the skill).** Origin Dependencies/Assumptions flagged this as the key risk. *Mitigation:* U3 specifies discovery as deliberately lighter than `/ce-brainstorm` — a small scope-appropriate core, one question at a time, stopping as soon as milestones + open decisions are clear.
- **R-C. Schema fork confusion (list-vs-map milestones).** *Mitigation:* D3 makes the two shapes disjoint and mode-selected; U1 documents the rule so no run disambiguates at read time.
- **R-D. Local-doc write location collisions** (custom path writes local markdown that could clash with CE artifacts, or be re-ingested by a later CE run / external `/ce-plan` / `/ce-work` scan, in a mixed repo). *Mitigation:* disjoint globs on BOTH sides (D4) — Discovery uses `*-discovery.md` (vs CE `*-requirements.md`), Plan uses `*-ops-plan.md` (vs CE `*-plan.md`), and the CE push engine's Plan glob is tightened to exclude `*-ops-plan.md`. Glob-disjointness — not a confirm prompt — is the guarantee; the latest-by-date confirm remains only as a within-mode tiebreaker.

- **R-E. Mode mis-pick is irreversible** (the project-kind question is a one-shot gate; disjoint schemas (D3) mean no in-skill conversion). *Mitigation:* documented recovery path (archive the Linear project, clear `linear_project_id`/`mode` from config, re-run) in README + Errors; acknowledged as a known limitation in Deferred to Follow-Up Work. A safer-default (dry-run-preview-before-write) is deferred.

---

## Deferred to Implementation

- Exact wording of the discovery core questions and the project-kind prompt (U3/U2) — finalize during authoring; the reference defines their purpose and order.
- Exact discovery question-count ceiling (U3) — finalize the small fixed number while authoring; the floor and the existence of a ceiling are decided here, only the integer is deferred.
- Exact slug prefix for custom-path local docs (U4/R-D) — the disjoint globs (`*-discovery.md`, `*-ops-plan.md`) and the CE-glob exclusion are decided here; only the human-readable slug portion is deferred.
- Whether the custom-mode Step 7 summary shows per-milestone manual-progress hints (parity with CE Work milestone) — decide while drafting U5.

---

## Deferred to Follow-Up Work

- Two-Document (summary+full) treatment for custom-path docs — explicitly rejected for v1 (D5); revisit only if custom docs grow large enough to need a summary layer.
- Per-milestone discovery/brainstorm — rejected in the brainstorm in favor of project-level docs.
- A manual (native-template) parity path for custom-milestone projects — out of scope; custom mode is skill-only (U6).
- **In-skill mode conversion / migration** — a mis-picked mode is not reversible inside the skill (D3 disjoint schemas). v1 ships the manual recovery path only (R-E); a guided convert/migrate flow or a dry-run-preview-before-commit safety default is follow-up work.
