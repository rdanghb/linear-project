---
date: 2026-06-04
topic: linear-milestone-issue-architecture
---

# /linear-project — Milestone/Issue Progress Architecture

## Summary

Linear computes milestone and project progress from **issues** completed under each milestone, not from milestone **descriptions**. The skill currently writes all stage content into milestone descriptions, so milestones never advance — they read 0% even when a stage is genuinely complete, and the owner has to hand-create issues to move the progress bar. This brainstorm reshapes both paths (CE and custom) so the spine actually advances: each stage is backed by a lightweight skill-managed **tracker issue**, the rich stage content moves onto that issue, and the skill auto-completes the issues whose done-signal it performs. Custom mode draws its milestone/issue structure out of its existing forced-discovery interview rather than imposing a fixed shape. One shared adopt-existing-never-duplicate reconcile rule governs issues across both paths.

---

## Problem Frame

The skill's whole reason for existing is **legibility** — teammates and stakeholders who don't live in the terminal should see a project's stage and progress at a glance. But Linear derives milestone progress (and project rollup) from issues assigned to a milestone and their completion state. Milestone *descriptions* — where the skill puts all its rich content — contribute **nothing** to progress.

Observed on the live dogfood project (`f0b07701-…`) on 2026-06-04:

| Milestone | Actual state | Linear shows | Why |
|---|---|---|---|
| Brainstorm | done | **100%** | owner hand-created REVOPS-8 "Brainstorm Done" and completed it |
| Plan | done | **0%** | no issue |
| Work | shipped | **0%** | no issue |
| AI Review | done | **100%** | REVOPS-5 "Codex Review" issue completed |
| Human Review | pending | 0% | no issue |
| CE | ongoing | 0% | no issue |

The progress bar is not merely absent — it is **actively misleading** (Plan and Work read 0% while done). That is worse for the legibility goal than no bar at all. The owner's current workaround is to manually create and complete issues per milestone, which is exactly the friction the skill is supposed to remove. This must be fixed for **both** the CE path and the custom-milestone path.

---

## Actors

- A1. Project owner: RevOps engineer who runs `/linear-project`, drives the human-completed stages, and owns the project in Linear.
- A2. `/linear-project` skill: creates and reconciles tracker issues, moves stage content onto them, and auto-completes the issues whose done-signal it performs.
- A3. AI reviewers: Claude (`/ce-code-review`) and Codex, each run by a human; their two slots map onto two issues under AI Review.
- A4. Stakeholders: perform UAT against Human Review and complete its issue on signoff.
- A5. Linear (RevOps team): system of record; computes milestone/project progress from issue completion.

---

## Key Flows

- F1. CE stage advance (artifact stages)
  - **Trigger:** Owner finishes Brainstorm or Plan and runs `/linear-project`.
  - **Steps:** Skill pushes the artifact Documents (unchanged) → ensures a single tracker issue exists under the stage's milestone (reconcile: adopt or create) → writes the plain-language synopsis + summary/full Document links onto the **issue body** → marks the issue **Done** (the push *is* the done-signal).
  - **Outcome:** The milestone advances to 100% automatically; the issue is the clickable home for the recap and links.
  - **Covered by:** R1, R2, R3, R5, R7

- F2. CE stage advance (human-driven stages)
  - **Trigger:** Work reaches owner-set 100%, an AI review is captured, or a stakeholder signs off UAT.
  - **Steps:** Skill ensures the tracker issue(s) exist (Work = 1, AI Review = 2 for Claude + Codex, Human Review = 1) and writes their content, but **leaves them open** — the human completes them. CE gets **no** issue (ongoing milestone, never 100%).
  - **Outcome:** The owner closes the issue when the real-world done-signal is met; the milestone advances on their action, not the skill's.
  - **Covered by:** R1, R4, R6, R7

- F3. Custom-mode structure design (during discovery interview)
  - **Trigger:** Owner runs custom-mode `/linear-project`; the forced-discovery interview is already running.
  - **Steps:** The interview additionally acts as a thinking partner on structure — "what is a phase (milestone) vs. what is a discrete piece of work inside it (issue)?" — and the owner + skill co-define the milestone + issue breakdown. Skill creates both from that conversation.
  - **Outcome:** Custom phases carry real, owner-meaningful work issues that drive progress, designed in the interview rather than imposed by a fixed rule.
  - **Covered by:** R8, R9

- F4. Re-run reconcile (both paths)
  - **Trigger:** Any re-invocation on an existing project, including one with pre-existing hand-made issues.
  - **Steps:** Skill reads current Linear issues per milestone → matches by skill-marker first, then by milestone+stage → adopts what resolves, creates only what's missing, never duplicates → surfaces ambiguous matches to the owner instead of guessing.
  - **Outcome:** Idempotent re-runs; the owner's existing issues (e.g. REVOPS-8, REVOPS-5) are adopted, not duplicated.
  - **Covered by:** R10, R11

---

## Requirements

- **R1. Tracker issue per stage (CE).** Each CE milestone is backed by exactly one skill-managed tracker issue, except AI Review (two) and CE (none). The issue's completion is what drives the milestone's progress.
- **R2. AI Review = two issues.** AI Review's done-signal ("Claude slot + Codex slot") maps onto two distinct issues, one per reviewer.
- **R3. Content lives on the issue.** The plain-language synopsis and the summary/full Document links move onto the tracker issue body. The milestone description shrinks to a thin done-signal stub. The project-level Documents themselves (summary + full) are unchanged.
- **R4. CE milestone has no issue.** CE is an ongoing milestone that never reaches 100%; it gets no tracker issue and accrues links/notes as today.
- **R5. Auto-complete what the skill owns.** The skill marks Brainstorm and Plan tracker issues **Done** when it pushes their artifact (the push is the done-signal it performs).
- **R6. Create-but-leave-open for human-driven stages.** Work, the two AI Review issues, and Human Review are created (with content) but left open for the human to complete; the skill never flips their status.
- **R7. Skill marker on managed issues.** Issues the skill creates or adopts carry a machine-readable marker (analogous to the project Brief markers) so re-runs recognize them. This is the primary match key for reconcile.
- **R8. Custom mode co-designs structure in the interview.** Custom mode does not impose a fixed tracker shape. The existing forced-discovery interview elicits the milestone (phase) vs. issue (discrete work) breakdown with the owner, and the skill creates both from that conversation.
- **R9. Custom issues are real work.** Custom-mode issues represent the owner's actual ops work (the interview's output), not a uniform one-tracker-per-phase rule.
- **R10. One shared reconcile primitive for issues.** Both paths use the same adopt-existing-never-duplicate rule: match by skill-marker, then by milestone+stage; adopt what resolves; create only what's missing; never duplicate. This extends the skill's existing project/milestone existence-reconcile to issues.
- **R11. Surface ambiguous matches, never guess.** When more than one existing issue could be the tracker for a stage (e.g. REVOPS-7 "Brainstorm test issue" vs REVOPS-8 "Brainstorm Done"), the skill asks the owner to resolve rather than guessing.

---

## Scope Boundaries

**In scope**
- Tracker-issue backing for the CE spine, content relocation onto issues, auto-complete boundary, custom-mode interview-driven structure, and the shared issue reconcile rule — for both paths.

**Deferred for later**
- Modeling Work as *many* real task issues derived from plan units (richer "issues = real work" CE model). This round keeps Work as a single tracker; per-unit issue sync is a possible v-next.
- Any automated Work-progress % derived from git/PR state (still owner-set manual %, unchanged from v1).

**Outside this product's identity**
- No Atlas coupling of any kind (no `.atlas-config.yaml`, no vault paths). Confirmed out of scope across prior sessions.
- The skill does not run reviews or generate the owner's real ops work for them; it scaffolds structure and reconciles state.

---

## Dependencies / Assumptions

- **Linear progress is issue-driven** — verified against the live project on 2026-06-04 (milestones with completed issues read 100%; those without read 0% regardless of description). This is the load-bearing premise; the whole redesign rests on it.
- **The Linear MCP can create, update, and complete issues** assigned to a project milestone (`save_issue` with `projectMilestone`), and read them back per milestone for reconcile.
- **Config schema must grow** to record tracker-issue ids per stage (CE) and per co-designed issue (custom), alongside the existing milestone/document blocks. Exact shape is a plan-time decision.
- **Migration of the live dogfood project**: existing hand-made issues (REVOPS-7/8 under Brainstorm, REVOPS-5 under AI Review) are adopted via R10/R11 on the next run, not wiped.

---

## Open Questions (resolve before / during planning)

- **OQ1.** Config shape for issue ids — a new top-level `issues` block, or extend the per-stage `milestones`/`documents` entries? (Plan-time.)
- **OQ2.** Exact marker format/location on an issue (description footer marker like the Brief markers, vs a label). Must survive issue edits and be queryable.
- **OQ3.** For custom mode, does the interview also set per-issue completion expectations (who closes what), or is every custom issue simply owner-closed? (Lean: owner-closed, since custom mode has no skill-performed done-signal.)
- **OQ4.** Does relocating content from milestone description to issue body change the `content_hash` change-detection target (hash now tracks issue body, not milestone description)? (Plan-time; likely yes.)
