---
date: 2026-06-04
type: feat
status: active
origin: docs/brainstorms/2026-06-04-linear-milestone-issue-architecture-requirements.md
---

# feat: Issue-backed milestone progress for `/linear-project`

## Summary

Linear computes milestone and project progress from completed **issues** under each milestone, not from milestone **descriptions** — where `/linear-project` currently puts all its stage content. The result is a progress bar that reads 0% on done stages and forces the owner to hand-create issues. This plan backs every CE stage with one minimal, skill-managed **tracker issue** (two for AI Review, none for the ongoing CE milestone), moves the plain-language synopsis and Document links onto those issues, and auto-completes the two stages the skill itself performs (Brainstorm, Plan on artifact push). Custom mode draws its milestone-vs-issue structure out of its existing forced-discovery interview. A new **single-Issue reconcile/push guard** — sibling to the existing single-Document guard — governs issues across both paths with one adopt-existing-never-duplicate rule, matched by a Linear marker label and surfacing ambiguous cases instead of guessing.

The skill is a set of markdown instructions with no executable test harness (confirmed: no package manifest, no code). "Test scenarios" below are therefore **behavioral verification scenarios** — run via `--dry-run` and against the live dogfood project — not automated tests. This is stated honestly per unit.

---

## Problem Frame

Verified against the live dogfood project (`f0b07701-…`) on 2026-06-04: milestones with a completed issue read 100% (Brainstorm via hand-made REVOPS-8; AI Review via REVOPS-5), every milestone without an issue reads 0% regardless of how rich its description is (Plan and Work both done, both 0%). The skill's core goal is legibility to teammates who don't live in the terminal; a misleading progress bar is worse than none. The fix must cover both the CE spine and the custom path (see origin).

The two load-bearing premises are verified, not assumed:
- **Progress is issue-driven** — confirmed empirically on the live project.
- **The MCP can create, assign, and complete issues** — all five tools this plan calls (`save_issue`, `list_issue_statuses`, `list_issue_labels`, `create_issue_label`, `list_issues`) are present in the live `linear-server` MCP surface; `save_issue` accepts `team` (required on create), `project`, `milestone` (name or ID), `state` (state type/name/ID), `labels`, and a markdown `description`. SKILL.md's current "MCP target" list predates issue support and enumerates only the six project/milestone/document tools — U6 extends it to include these five (the plan does not call a tool the MCP lacks; it documents tools the skill doc has not yet listed).

---

## Key Technical Decisions

- **Minimal tracker model, not "issues = real work" (CE).** One tracker issue per milestone; AI Review = two (Claude + Codex slots map to the existing two-slot done-signal); CE = none (ongoing milestone never hits 100%). Modeling Work as many real task issues is explicitly deferred (see origin; Scope Boundaries). *(see origin: docs/brainstorms/2026-06-04-linear-milestone-issue-architecture-requirements.md)*
- **Content lives on the issue.** The synopsis + summary/full Document links move from the milestone description onto the tracker issue body. The milestone description shrinks to the Step 4 done-signal stub and is no longer rewritten by push. Project-level Documents (summary + full) are unchanged.
- **Auto-complete only what the skill performs.** Brainstorm and Plan tracker issues are set to the team's completed-type state at artifact-push time (the push *is* their done-signal). Work, the two AI Review issues, and Human Review are created-but-left-open for a human to close. The skill never flips a human-driven issue's state.
- **Linear label as the durable marker.** Each managed issue carries a `linear-project:<slot>` label (`brainstorm`, `plan`, `work`, `ai-review-claude`, `ai-review-codex`, `human-review`; `custom` for co-designed ops issues). The label is the reconcile fallback key that survives description edits; the config-stored issue id remains the primary key. The skill ensures the label exists (idempotent `create_issue_label`) before applying it.
  - **Two naming conventions, intentionally distinct.** Config slot *keys* use underscores to match the existing config convention (`ai_review`, `human_review`, parallel to today's `documents`/`milestones` keys). Label *slugs* use hyphens to be Linear-idiomatic (`ai-review-claude`, `human-review`). The mapping is mechanical: config key `ai_review.claude` ↔ label `linear-project:ai-review-claude`; config key `human_review` ↔ label `linear-project:human-review`. U2's guard derives the label slug from the slot by replacing `_` with `-`.
- **One shared reconcile primitive for issues.** A single-Issue reconcile/push guard mirrors the existing single-Document push guard: match by config id → marker label under the milestone → adopt; create only if absent; surface ambiguous matches (multiple plausible issues, none marked) to the owner. Used by both CE and custom paths. Extends the skill's "reconcile reads existence, never lifecycle" principle to issues.
- **Custom structure is co-designed, not imposed.** The custom path's forced-discovery interview gains a thinking-partner step that distinguishes phases (milestones) from discrete work (issues); the skill creates both from that conversation. No fixed one-tracker-per-phase rule.
- **Schema bumps to v1.3, backward-compatible.** A new `issues` block (CE) and per-milestone `issues` list (custom). Absent `issues` means "no tracker issues yet" — the next mutating run reconciles (adopts or creates), exactly how absent milestone/document ids behave today.

---

## High-Level Technical Design

*This illustrates the intended approach and is directional guidance for review, not implementation specification. The implementing agent should treat it as context, not code to reproduce.*

Per-stage issue behavior (CE spine):

| Milestone | Tracker issues | Body content | State managed by |
|---|---|---|---|
| Brainstorm | 1 | synopsis + Document links | skill — completed on push |
| Plan | 1 | synopsis + Document links | skill — completed on push |
| Work | 1 | done-signal stub | human — closes at owner-set 100% |
| AI Review | 2 (Claude, Codex) | per-slot stub | human — closes each on capture |
| Human Review | 1 | done-signal stub | human — closes on UAT signoff |
| CE | 0 | — (ongoing milestone) | n/a |

Reconcile order for the single-Issue guard (both paths):

```
config id-slot resolves in Linear? ───yes──> update-by-id
        │ no
        ▼
marker-labeled issue under this milestone? ──yes──> adopt (record id, keep label)
        │ no
        ▼
unmarked issue(s) plausibly this stage? ──yes──> SURFACE to owner, never guess
        │ no
        ▼
create (team + project + milestone + title + label + open state)
```

---

## Implementation Units

### U1. Config schema v1.3 — issue slots for both shapes

**Goal:** Add issue-tracking slots to the config schema and document v1.3 backward compatibility.
**Requirements:** R1, R2, R4, R7 (origin)
**Dependencies:** none
**Files:** `SKILL.md` (Config — CE shape, custom shape, schema-versioning block)
**Approach:**
- CE shape: add an `issues:` block keyed by slot, parallel to `documents:`:
  - `brainstorm`, `plan`, `work`, `human_review`: `{ id: <issue-id|null> }`
  - `ai_review`: `{ claude: { id: …|null }, codex: { id: …|null } }`
  - no `ce` slot (ongoing milestone, no tracker — R4)
  - The id is the only cached field; completion state is read live from Linear during reconcile (`list_issues`), never cached — a stale cached flag would risk reporting a milestone done when the owner reopened its issue.
- Custom shape: extend each ordered-`milestones` entry with an `issues` list: `- { name, id, issues: [ { title, id } ] }`.
- Schema-versioning note: bump to **v1.3**; a missing `issues` block (CE) or missing per-milestone `issues` (custom) means "no tracker issues yet" and reconciles on the next mutating run. v1.2 and earlier configs keep working unchanged.
**Patterns to follow:** the existing `documents:` block and the v1.2 schema-versioning prose in `SKILL.md` (lines ~30–88).
**Test expectation:** none — schema/doc definition only. Verified structurally by U2–U5 consuming the slots.
**Verification:** the two config shapes in `SKILL.md` show the new slots; the backward-compat paragraph names v1.3 and the absent-`issues` default.

---

### U2. Single-Issue reconcile/push guard + marker label (shared primitive)

**Goal:** Add a mode-agnostic primitive that adopts-or-creates exactly one tracker issue without duplicating, mirroring the single-Document push guard.
**Requirements:** R7, R10, R11 (origin)
**Dependencies:** U1
**Files:** `SKILL.md` (Reconcile state per-path table; new "single-Issue push guard" primitive in Step 5; MCP target)
**Approach:**
- Ensure the marker label exists: `list_issue_labels` (team) → if `linear-project:<slot>` absent, `create_issue_label`. Idempotent.
- Reconcile for one target issue (config id-slot + milestone + slot label), per the decision-tree above: update-by-id → adopt marker-labeled issue under the milestone → surface ambiguous unmarked candidates → create.
- **Project-scoped reads are mandatory (prevents cross-project adoption).** Labels are *team-scoped*, and every `/linear-project` project in a RevOps team has a milestone named "Brainstorm" carrying a `linear-project:brainstorm`-labeled issue. So a label match alone is not unique within a team. Every issue read MUST be hard-filtered by `linear_project_id` — use `list_issues(project: <id>, ...)` with the project id, never resolve the milestone by name across the team. The adopt step matches the marker label **within issues already scoped to this project's milestone id**, not across the team. Without this, the guard can bind two projects to one issue silently.
- On create: `save_issue(team, project, milestone, title, description, labels:[<slot label>], state:<open>)`.
- **Issue body carries a managed-by orientation header.** Every skill-managed issue body begins with a one-line marker — e.g. `> Managed by /linear-project — <slot> tracker for this project's <Milestone> milestone.` — so a teammate opening a closed/auto-completed issue immediately understands it is tooling-managed, not a dropped work item (serves the legibility goal). The marker line is part of the derived body, regenerated on every body write.
- **Ambiguous-match prompt shape (R11).** When two-or-more unmarked candidates resolve and none is labeled, the guard presents a numbered list — each row showing issue identifier (e.g. REVOPS-8), title, state, and assignee — and asks the owner to pick one number to adopt (or "none — create a fresh tracker"). The non-chosen candidates are **left untouched** (not closed, not relabeled); the skill notes them in the post-run summary so the owner can clean up manually. Invalid input re-prompts; it never falls through to a guess.
- Read-back rule: record the returned issue id into config only after a non-error result with a non-null id.
- `--dry-run`: suppress `create_issue_label` and `save_issue`; print `would: create/update issue <slot>`.
- Add an **Issue** row to the Reconcile-state per-path heal table (read via `list_issues(project: <id>, milestone)` scoped to the project id, or `get_project`; adopt-or-create on mutating paths; report-only under `--status`).
**Patterns to follow:** the single-Document push guard (`SKILL.md` Step 5, ~lines 255–260) and the Reconcile-state table (~lines 105–120).
**Test scenarios (behavioral, manual/dry-run):**
- Covers R10. Config id resolves → guard updates by id, creates nothing (dry-run shows `update`).
- Covers R10. Id null but a `linear-project:brainstorm`-labeled issue exists under Brainstorm → adopts it, records id, no duplicate.
- Covers R11. Two unmarked issues under Brainstorm (REVOPS-7, REVOPS-8) and no labeled one → guard surfaces a numbered list (id, title, state, assignee) + a "create fresh" option, adopts the chosen one, leaves the other untouched, notes it in the summary.
- **Cross-project isolation.** Two `/linear-project` projects in the same team, each with a `linear-project:brainstorm`-labeled issue under its own "Brainstorm" milestone → the guard for project A adopts only A's issue (reads are project-id-scoped), never B's.
- Nothing matches → guard creates with team+project+milestone+label+open state.
- Label absent on the team → `create_issue_label` runs once, then is reused (idempotent).
**Verification:** re-running the guard on an already-reconciled stage creates no second issue; ambiguous case prompts rather than auto-picking.

---

### U3. CE scaffold seeds tracker issues (Step 4)

**Goal:** After milestones are scaffolded, seed one open tracker issue per milestone (none for CE, two for AI Review) via the U2 guard.
**Requirements:** R1, R2, R4, R6 (origin)
**Dependencies:** U1, U2
**Files:** `SKILL.md` (Step 4 six-milestone scaffold)
**Approach:**
- After each milestone is created/confirmed, invoke the U2 guard to ensure its tracker issue(s) exist in an **open** state, body = a stub derived from the milestone's done-signal (from `references/milestones.md`).
- AI Review seeds two issues whose titles/stubs name their reviewer slot (e.g. "AI Review — Claude", "AI Review — Codex"), each carrying its own slot label; CE seeds none.
- Incremental writeback: persist each issue id into the `issues` block immediately after creation (parity with the milestone incremental-writeback rule). Continue-on-error and transient-vs-terminal classification identical to the milestone loop.
- This runs every time (self-healing), like the milestone scaffold — the U2 guard makes re-runs non-duplicating.
**Patterns to follow:** Step 4 idempotent read-then-create guard + incremental writeback (`SKILL.md` ~lines 225–245).
**Test scenarios (behavioral, manual/dry-run):**
- Covers R1/R2. Fresh project → scaffold creates 5 single trackers + 2 AI Review trackers, 0 for CE; all open.
- Covers R4. CE milestone gets no issue.
- Half-seeded project (interrupted) → re-run creates only the missing trackers, adopts existing.
- `--dry-run` → prints `would: create issue` per slot, writes nothing.
**Verification:** after scaffold, every non-CE milestone shows ≥1 open issue; progress bars are at 0% but now *movable*.

---

### U4. CE push relocates content onto the issue + auto-completes owned stages (Step 5)

**Goal:** Move synopsis + Document links from the milestone description onto the tracker issue, and complete Brainstorm/Plan issues on push.
**Requirements:** R3, R5, R6 (origin)
**Dependencies:** U2, U3
**Files:** `SKILL.md` (Step 5 a.2/b push steps; Step 5 re-push path; Step 6 note)
**Approach:**
- Step 5 **b** change: after pushing the two Documents, write the short synopsis + summary-Document link + git path onto the **tracker issue body** (U2 update-by-id), **not** the milestone description. The milestone description stays exactly the Step 4 done-signal stub — push no longer rewrites it (removes the current "preserve stub + append synopsis" dance; the stub simply stays).
- Auto-complete: for Brainstorm and Plan, resolve the team's completed-type state via `list_issue_statuses` (pick the `completed` type) and set the issue `state` to it — only after the body write succeeds (a transient body-write failure must not leave a milestone reading 100% with no synopsis on its issue). Work / AI Review / Human Review issues are left in their open state.
- Re-push path (changed content): when the full Document is re-pushed, regenerate the summary **and** update the issue body; do **not** change a completed issue's state (editing a done issue's body is fine).
- **Human reopened an auto-completed issue.** Auto-complete fires only on the *first* completion (when the issue is read as not-yet-completed). If a human has since reopened a Brainstorm/Plan tracker, a re-push refreshes its body but does **not** re-complete it — the human's reopen is a deliberate signal (they reverted the stage) and the skill must not stomp it. Concretely: only set completed-state when the live-read state is non-completed *and* the slot has not already been auto-completed once in this project's history (detectable as: the issue exists, is currently open, but the run is a re-push rather than a first push). Simpler safe rule the implementer may adopt: on re-push, never change state at all — only first-push auto-completes. State the chosen rule explicitly in SKILL.md.
- Step 6 note: `content_hash` stays on the **full** Document (unchanged); the issue body, like the summary, is **derived** and regenerated whenever the full Document is re-pushed — it carries no independent hash (resolves origin OQ4).
**Patterns to follow:** current Step 5 a.2 summary generation + Step 5 b synopsis composition (`SKILL.md` ~lines 264–268); Step 6 hash normalization (~lines 301–305).
**Test scenarios (behavioral, manual/dry-run):**
- Covers R3. Push Brainstorm → synopsis + links land on the issue body; milestone description == done-signal stub only.
- Covers R5. After Brainstorm push, its issue state == completed; milestone reads 100%.
- Covers R6. After Work push (if any), Work issue stays open; milestone stays <100% until the owner closes it.
- Re-push changed Plan → issue body + summary regenerate; completed state unchanged; no duplicate issue or Document.
**Verification:** on the live project, pushing Brainstorm/Plan turns their bars green automatically; Work/AI Review/Human Review require human closure.

---

### U5. Custom path co-designs milestone/issue structure and creates issues (Step C)

**Goal:** Extend the custom-mode discovery interview to distinguish phases (milestones) from work (issues), and create the co-designed issues under each phase.
**Requirements:** R8, R9, R10 (origin)
**Dependencies:** U1, U2
**Files:** `SKILL.md` (Step C — add issue-creation step after C.6); `references/custom-milestone-mode.md` (elicitation guidance)
**Approach:**
- `references/custom-milestone-mode.md`: add a thinking-partner elicitation step with a concrete **decision grammar**, not just an instruction to "separate phases from issues." The grammar the implementer writes into the reference:
  - **Distinguishing rule given to the owner:** "A *phase* (milestone) is a span of the project that has a meaningful done-state you'd report on — it groups work. An *issue* is one discrete piece of work inside a phase that one person could pick up and close." 
  - **Elicitation sequence, one question per turn:** (1) "What are the major phases this project moves through, start to finish?" → these become milestones, in order. (2) For each phase in turn: "What discrete pieces of work, if completed, would mean this phase is done?" → these become that phase's issues. (3) Confirm the full phase→issue tree back to the owner before any creation.
  - **Ambiguity resolution:** when an owner names something that could be either ("GTM rollout"), the skill asks one disambiguating question — "Is that a span with multiple pieces of work under it (a phase), or one thing someone closes (an issue)?" — and routes by the answer. It never silently classifies.
  - **Stopping criterion:** elicitation ends when every named phase has either ≥1 issue or an explicit owner "no discrete work for this one."
- New `C.7` after the milestone-creation guard (C.6): for each co-designed issue under a phase, invoke the U2 guard (open state, owner-closed — no skill auto-complete, since custom mode has no skill-performed done-signal). Writeback into the per-milestone `issues` list.
- **Custom adoption key differs from CE — the plan must say so.** CE slots are unique per milestone, so the U2 label (`linear-project:<slot>`) is a unique adopt key. Custom phases hold *multiple* issues (R9), so one shared `linear-project:custom` label is **not** a unique key. For custom, the **config-stored issue id is the sole reconcile key**, with the `linear-project:custom` label used only to recognize skill-managed issues (not to disambiguate which one). The U2 guard's "adopt marker-labeled issue under this milestone" step therefore applies only when the label uniquely resolves one issue; under a custom phase with multiple custom-labeled issues and a lost config id, the guard surfaces them as ambiguous (R11) rather than guessing — it does not auto-adopt. This is the one place the "shared primitive" parameterizes by path; call it out explicitly in U2's guard description and here.
- The shared reconcile (U2) means custom re-runs adopt the issues created last time **by config id** and never duplicate.
**Patterns to follow:** Step C.6 ordered-list read-then-create milestone guard (`SKILL.md` ~lines 347–352); the discovery one-question discipline in `references/custom-milestone-mode.md`.
**Test scenarios (behavioral, manual/dry-run):**
- Covers R8. A fuzzy ops goal → interview applies the decision grammar, yields an owner-confirmed phase→issue tree; both created.
- Covers R9. Custom issues are owner-meaningful work items, all open, owner-closed.
- Covers R10. Re-run adopts the prior issues **by config id**; no duplicates, no repeated ambiguity prompt when ids are intact.
- Lost config id on a phase with two custom-labeled issues → guard surfaces them as ambiguous (does not auto-adopt by shared label).
- Empty phase (owner defined no issues for it) → milestone created, reads 0%, no tracker forced.
**Verification:** a custom project's phases advance as the owner closes the real work issues designed in the interview.

---

### U6. Parity, MCP surface, and error handling

**Goal:** Bring the manual fallback, the milestone reference, the MCP target, and the error policy into line with the issue-backed model.
**Requirements:** R2, R7, R10, R11 (origin)
**Dependencies:** U1, U2, U3, U4, U5
**Files:** `references/milestones.md`; `references/native-template.md`; `SKILL.md` (MCP target, Errors, the "Why" / Reconcile-principle prose)
**Approach:**
- `references/milestones.md`: note that each stage's tracker issue is what drives milestone progress; the done-signal stub stays on the milestone, the synopsis/links live on the issue; AI Review = two issues; CE = none.
- `references/native-template.md`: manual-fallback parity (R2, R7) — the hand-built template instructs creating one tracker issue per milestone (two for AI Review, none for CE), each carrying its marker label, so a manually-created project advances the same way.
- `SKILL.md` MCP target: add `save_issue`, `list_issue_statuses`, `list_issue_labels`, `create_issue_label`, `list_issues` with one-line semantics each.
- `SKILL.md` Errors: issue write failure (transient → bounded retry; terminal 401/403 → fail loud, parity with `save_milestone`); ambiguous-match → surface to owner, never guess; `create_issue_label` failure → fail loud before applying.
- Update the "Reconcile reads existence, never lifecycle" prose and the legibility "Why" note to mention issue-driven progress; note `--status` reports issue/milestone progress read-only and `--dry-run` suppresses issue writes.
**Patterns to follow:** existing MCP target list (`SKILL.md` ~lines 419–427), Errors section (~lines 402–419), R15 parity language in `references/milestones.md`.
**Test expectation:** none for the doc-prose edits (no behavioral change). The MCP-target and Errors additions are verified indirectly by U2–U5 scenarios exercising those calls.
**Verification:** native-template and milestones references describe the same issue model the skill builds (structural parity between the automated and manual paths); MCP target lists every issue call the plan uses.

---

## System-Wide Impact

- **Post-run summary (owner-facing terminal output).** Every mutating run ends with a concise summary of what changed at the issue layer: issues created, adopted, auto-completed, and any ambiguous candidates surfaced/left-untouched (with their ids, so the owner can clean up). Without it the owner cannot tell from the terminal whether the run did anything — progress would change silently in Linear only. This extends the skill's existing end-of-run reporting (Step 7) to the issue layer; U2/U3/U4/U5 each feed it. `--dry-run` prints the same summary as `would:` lines.
- **`--status`** must now read and report issue/milestone progress (read-only, via the new Issue row in the Reconcile table) — no writes.
- **`--dry-run`** must suppress `save_issue`, `create_issue_label`, and label/state mutations at each call site (U2/U3 enforce the `would:` prefix).
- **`--repush`** re-pushes Documents and, by U4, refreshes the issue body; it does not change completion state.
- **Live dogfood migration:** the first mutating run after this ships reconciles existing hand-made issues — REVOPS-8 vs REVOPS-7 under Brainstorm is the ambiguous case (surface to owner), REVOPS-5 adopts as the Codex slot, and the Claude slot is created. No data is destroyed.

---

## Scope Boundaries

**In scope:** tracker-issue backing for the CE spine, content relocation onto issues, the auto-complete boundary, custom-mode interview-driven issue co-design, and the shared single-Issue reconcile guard — both paths.

**Deferred to Follow-Up Work:**
- Modeling Work as *many* real task issues derived from plan units (the richer "issues = real work" CE model) — this round keeps Work as a single tracker.
- Automated Work-progress % from git/PR state — still owner-set manual %.

**Outside this product's identity:**
- No Atlas coupling of any kind (no `.atlas-config.yaml`, no vault paths) — confirmed across prior sessions.
- The skill does not run reviews or generate the owner's real ops work; it scaffolds structure and reconciles state.

---

## Risks & Dependencies

- **Completed-state resolution.** Auto-complete depends on finding the team's `completed`-type workflow state via `list_issue_statuses`. Risk: a team with a non-standard workflow. Mitigation: pick the first `completed`-type state; if none resolves, fail loud rather than guessing a name.
- **Ambiguous adoption on the live project.** REVOPS-7/REVOPS-8 both sit under Brainstorm unmarked. Mitigation is the R11 surface-don't-guess path (U2) — this is a feature, exercised on first migration.
- **Label proliferation.** The marker labels become part of the RevOps shared label set (the trade-off the owner accepted choosing labels over a description marker). Bounded: one label per slot, created once, reused.
- **`save_milestone` description no longer carries synopsis.** Anyone reading only the milestone description (not the issue) sees just the done-signal stub. Accepted: issues are the clickable work item; the synopsis follows the reader to where progress lives. Open follow-up the owner should sanity-check during dogfood: the milestone-*list* view (skim without clicking in) is plausibly the primary surface for non-terminal teammates, and it now shows bare stubs — confirm that view still reads well, or consider a one-line synopsis staying in the stub.
- **Project-rollup reads what the stages actually are, not "work shipped."** Linear's project bar aggregates milestone completion. With Brainstorm+Plan auto-completed and CE pinned open forever (R4), a project whose brainstorm+plan are genuinely done but with no Work shipped reads ~2-of-6 at the rollup. This is *not* a lie — those two stages are genuinely complete (the artifacts exist) — but it does mean the rollup % weights ceremony stages equally with Work. Accepted for this round; if stakeholders read the rollup as "% of the feature built," the v-next "Work as real task issues" + git-derived % deferral is what closes that gap. Flag it so the owner sets stakeholder expectations.

---

## Verification (whole-plan)

The skill has no automated test suite. Acceptance is demonstrated on the live dogfood project after implementation:
1. A bare `/linear-project` run reconciles issues: adopts REVOPS-5 as the Codex slot, creates the Claude slot, surfaces the REVOPS-7/8 ambiguity, and seeds open trackers for Plan, Work, Human Review.
2. Re-pushing Brainstorm and Plan moves their synopsis/links onto the trackers and auto-completes them — both milestones read 100% without manual issue work.
3. A second bare run creates and completes nothing new (idempotent) and prompts on no resolved ambiguity.
4. `--dry-run` over the same project writes nothing and prints the `would:` lines for every issue it would touch.
