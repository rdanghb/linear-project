# Canonical CE Milestone Spine

**Scope: CE-build mode only.** This file governs the fixed six-milestone CE spine used by `mode: ce`. It does **not** govern `mode: custom` (custom-milestone ops projects), whose milestones are user-defined and carry no fixed names, order, done-signals, or CE review stages — see `references/custom-milestone-mode.md`.

**Single source of truth** for the six Compound Engineering milestones. Both the `/linear-project` skill (automated scaffold) and `references/native-template.md` (manual fallback) reference this file. The two paths must stay structurally identical — same six milestones, same order, same done-signals (R15 parity). Change them here, in one place.

The spine is fixed. Projects may append a **post-hoc milestone** after CE (see SKILL.md "Post-create change classification"), but the six core milestones below are always created, always in this order.

| # | Milestone | CE stage | Done-signal |
|---|-----------|----------|-------------|
| 1 | Brainstorm | `/ce-brainstorm` | The brainstorm requirements markdown is pushed here as a Linear Document. |
| 2 | Plan | `/ce-plan` | The plan markdown is pushed here as a Linear Document. |
| 3 | Work | `/ce-work` | Owner-set completeness reaches 100%; the git repo is linked on the project page. |
| 4 | AI Review | `/ce-code-review` + Codex | Both reviews are captured — a Claude slot and a Codex slot, each run by a human. |
| 5 | Human Review | (stakeholders) | Stakeholder UAT signoff is recorded. |
| 6 | CE | `/ce-compound` | Ongoing — fed post-launch and after each bug triaged via `/ce-compound`. Never "closed" like a build milestone. |

## Milestone description stubs

Each milestone is created with a short description that states its done-signal, so the "complete" bar is unambiguous per stage.

- **Brainstorm** — "Done when the brainstorm artifact is pushed here as a Document. Source: `/ce-brainstorm`."
- **Plan** — "Done when the plan artifact is pushed here as a Document. Source: `/ce-plan`."
- **Work** — "Done when owner-set completeness reaches 100%. Repo: `<git url>`. Source: `/ce-work`."
- **AI Review** — "Done when both reviews are captured. Two slots:\n- **Claude review:** _pending_\n- **Codex review:** _pending_"
- **Human Review** — "Done on stakeholder UAT signoff. Record who signed off and when."
- **CE** — "Ongoing milestone — never closed. Fed post-launch and after each bug triaged via `/ce-compound`. Links accumulate here over the project's life."

## Why these signals differ

The six stages do not share one definition of "done" — that is the point of stating each one explicitly:

- **Brainstorm / Plan** are *artifact* milestones: done = the markdown is in Linear as a Document.
- **Work** is a *progress* milestone: done = manual 100% (no git/PR-derived % in v1).
- **AI Review** is a *capture* milestone: done = two distinct review slots filled (the skill does not run the reviews — humans do).
- **Human Review** is a *signoff* milestone: done = a stakeholder records UAT acceptance.
- **CE** is an *ongoing* milestone: it has no "done" — it accrues compounded learnings indefinitely.
