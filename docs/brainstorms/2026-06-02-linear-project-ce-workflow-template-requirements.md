---
date: 2026-06-02
topic: linear-project-ce-workflow-template
---

# /linear-project — CE Workflow Template for Linear

## Summary

A new `/linear-project` skill that turns a completed Compound Engineering brainstorm into a fully-formed Linear project under the RevOps team: it scaffolds all six CE workflow milestones, populates the project page, and pushes each stage's markdown artifact into its milestone as the team progresses. Ships alongside a native Linear project template (manual fallback) and a setup README for teammates who already run Claude Code.

---

## Problem Frame

The RevOps team is adopting the Compound Engineering workflow (Brainstorm → Plan → Work → AI Review → Human Review → CE), but there is no shared, consistent place where a project's state and stage progress live. CE artifacts are generated as markdown in the git repo and reviewed in chat; nothing surfaces "what stage is this in, what's done, who's reviewing" to teammates or stakeholders who don't live in the terminal. This is also the team's first structured Linear workflow — it has to be teachable and identical every time, or the training won't take. Today the work happens, but its status is invisible outside the practitioner's session, and each person would otherwise improvise their own Linear structure.

---

## Actors

- A1. Project owner: a RevOps engineer (e.g. Rich, Lee) who runs `/linear-project`, supplies Priority + Start/End dates, sets the Work %, and owns the project in Linear.
- A2. `/linear-project` skill: scaffolds the project + milestones, populates the project page, and pushes stage artifacts.
- A3. AI reviewers: Claude (via `/ce-code-review`) and Codex, run separately by a human; their outputs are captured into the AI Review milestone.
- A4. Stakeholders: perform UAT against the Human Review milestone and record signoff.
- A5. Linear (RevOps team): system of record for project state, milestone progress, and the team-visible workflow.

---

## Key Flows

- F1. Project birth (post-Brainstorm create)
  - **Trigger:** Owner runs `/linear-project` after a CE brainstorm has produced a requirements doc in the repo.
  - **Actors:** A1, A2, A5
  - **Steps:** Skill locates the brainstorm artifact → derives Name, Short Description, and Brief → prompts owner for Priority + Start/End dates → creates the project under the RevOps team → creates all six milestones in order → attaches the git repo link → pushes the brainstorm artifact into Milestone 1.
  - **Outcome:** A complete, consistently-structured Linear project exists; Milestone 1 holds the brainstorm; the other five are empty placeholders awaiting their stages.
  - **Covered by:** R1, R2, R3, R4, R8

- F2. Stage artifact push
  - **Trigger:** Owner finishes a later stage (e.g. Plan) and re-invokes `/linear-project`.
  - **Actors:** A1, A2
  - **Steps:** Skill inspects current state (which artifacts exist, which milestones are filled) → pushes the new artifact into its milestone → reports what changed. A `--repush` flag re-pushes a changed artifact over a stale snapshot.
  - **Outcome:** The milestone reflects the latest pushed snapshot of the artifact; git remains canonical.
  - **Covered by:** R5, R6, R7

- F3. Review capture
  - **Trigger:** Claude and Codex reviews are run by a human during the AI Review stage.
  - **Actors:** A1, A3
  - **Steps:** Owner runs the reviews → records each result into the AI Review milestone's two slots (Claude, Codex).
  - **Outcome:** Both reviews are visible and linked under AI Review; the dual-review discipline is enforced by structure.
  - **Covered by:** R9

---

## Requirements

**Project creation & scaffolding**
- R1. The skill is invoked *after* a CE brainstorm exists; the first invocation creates the Linear project (it does not pre-create an empty project).
- R2. On create, the skill populates the project page: Name, Short Description, Project Brief, Priority, Start date, End date. Name/Short Description/Brief are derived from the brainstorm artifact; Priority and Start/End dates are prompted from the owner.
- R3. On create, the skill creates all six milestones at once, in order: Brainstorm, Plan, Work, AI Review, Human Review, CE.
- R4. On create, the skill attaches the project's git repo as a project link (read from `git remote`).
- R8. Projects are created under the RevOps team and coexist with `atlas-linear-sync` theme-projects in the same team without collision (distinct project class).

**Artifact push**
- R5. After Brainstorm completes, the brainstorm requirements markdown is pushed into Milestone 1.
- R6. After Plan completes, the plan markdown is pushed into Milestone 2.
- R7. Pushes are one-time snapshots; a `--repush` flag re-pushes a changed artifact. Git remains the canonical copy; Linear is the source of truth for project/milestone state.

**Per-milestone semantics**
- R9. AI Review is scaffold-and-capture: the skill provides two slots (Claude review, Codex review); humans run both reviews and the skill records the results. The skill does not run the reviews in v1.
- R10. Work tracks completeness via an owner-set manual %; the git repo is linked at the project level (per R4).
- R11. Human Review is a UAT milestone completed by stakeholder signoff (manual).
- R12. CE is an ongoing milestone fed post-launch and after each bug triaged via `/ce-compound`; it is never "closed" in the way build milestones are.
- R13. The skill and README explicitly document each milestone's distinct "done" signal so the team is not confused about what "complete" means per stage.

**Native template fallback**
- R14. A native Linear project template encodes the same six milestones (names + description stubs) so someone can hand-create or customize a project in the Linear UI when project complexity exceeds the standard scaffold.
- R15. The skill's scaffold and the native template stay structurally identical (same six milestones, same order) so the two paths never drift.

**Documentation**
- R16. A README walks a teammate (who already has Claude Code installed) through: installing the Linear MCP + completing OAuth, installing the Compound Engineering skill repo, enabling `/linear-project`, and running it successfully once.
- R17. The README documents the workflow itself (the six stages, their done-signals, and when to invoke the skill) for training and adoption.

---

## Acceptance Examples

- AE1. **Covers R1, R2, R3.** Given a brainstorm requirements doc exists in the repo, when the owner runs `/linear-project`, then a project is created under the RevOps team with all six milestones, the page populated from the brainstorm, and the owner prompted for Priority + Start/End dates.
- AE2. **Covers R1.** Given no brainstorm artifact exists yet, when the owner runs `/linear-project`, then the skill does not create a project and tells the owner to brainstorm first.
- AE3. **Covers R7.** Given the Plan markdown was already pushed and later edited in git, when the owner runs `/linear-project --repush`, then the Plan milestone is updated to the latest snapshot; without `--repush`, the existing snapshot is left as-is.
- AE4. **Covers R9.** Given the AI Review stage, when reviews are recorded, then the milestone shows two distinct captured slots (Claude, Codex) rather than a single undifferentiated note.

---

## Success Criteria

- A RevOps teammate with Claude Code installed can follow the README end-to-end and stand up a correctly-structured CE project in Linear without help.
- Every CE project created by the team has the identical six-milestone spine, so status is legible at a glance across projects.
- Stakeholders who do not use the terminal can see project state, stage progress, and review status in Linear.
- `ce-plan` can implement the skill without having to invent the create lifecycle, the artifact-to-milestone mapping, or the per-milestone done-signals.
- This build's own first project is created in Linear (manually for now, validating the template path), proving the structure before the skill automates it.

---

## Scope Boundaries

- Skill auto-running the Claude review (`/ce-code-review`) and auto-posting its result — deferred to phase 2; v1 captures human-run reviews.
- Git/PR-state-derived Work % — deferred; Work % is manual/owner-set in v1.
- Driving Codex from the skill — out; Codex is run by a human and the result is captured.
- Artifact drift detection / automatic re-sync — out; v1 is one-time snapshot + manual `--repush`.
- Pulling Linear state back into the repo — out; Linear owns state and no repo-side consumer needs it in v1.
- Bare-laptop install (no Claude Code) in the README — out; README assumes Claude Code is present.
- Mirroring commitments, stakeholders, or ledger records to Linear — out; that boundary belongs to `atlas-linear-sync` and is irrelevant to this team-engineering workflow.

---

## Key Decisions

- Skill scaffolds as primary path, native Linear template as manual fallback: automation for the standard project, hand-editing for unusually complex ones; the two stay structurally identical so they never drift.
- Git owns artifacts, Linear owns state: the milestone push is a visibility snapshot, not the canonical copy — mirrors the existing Atlas → Linear asymmetry.
- Project is born from a completed brainstorm: all six milestones are created at once (five start empty), rather than lazily creating each milestone when its stage begins — gives the team the full spine immediately.
- AI Review is scaffold-and-capture, not skill-run: Codex cannot be driven from this skill, so v1 enforces the dual-review discipline structurally and lets humans run both reviews.
- `/linear-project` is net-new, not an extension of `atlas-linear-sync`: different source (CE brainstorms vs Atlas themes), different shape (6-milestone single project vs themes-as-projects).

---

## Dependencies / Assumptions

- Linear MCP (`linear-server`, HTTP transport) is reachable and supports project create, milestone create/update, and project links. (Milestone tools `list_milestones` / `save_milestone` and project tools are present in the MCP; exact field support for pushing artifact content is to be confirmed in planning.)
- The RevOps team in Linear is `team_id: 40b1207d-8544-4a14-8677-5bc497ab185a`, key `REVOPS` (in `.atlas-config.yaml`).
- The Compound Engineering skill repo is installable by teammates and is the home for the new skill.
- `/ce-review` as referenced in the request maps to the available `/ce-code-review` skill — to confirm.

---

## Outstanding Questions

### Resolve Before Planning

- [Affects R5, R6][User decision] Where should a pushed artifact land — the milestone's markdown `description`, a Linear Document attached to the project, or the project Brief? (Brainstorm requirements docs can be long; milestone description length limits may force the Document route.)

### Deferred to Planning

- [Affects R2][Technical] How is the Project Brief derived from the brainstorm — first-N sections, the Summary block, or a generated précis — versus the full artifact that lands in Milestone 1?
- [Affects R7][Technical] How does the skill detect "which artifacts exist / which milestones are filled" to drive the smart-default invocation (repo glob vs Linear read)?
- [Affects R16][Needs research] Exact Linear MCP install + OAuth steps to document in the README, verified against a clean Claude-Code-only environment.
- [Affects R14][Technical] Can a native Linear project template be created/exported via MCP, or is it a one-time manual UI setup the README points to?
