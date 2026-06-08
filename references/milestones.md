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

## Tracker issues per milestone (CE)

Each progress-bearing milestone is backed by skill-managed **tracker issue(s)** assigned to it (SKILL.md Step 4b). This is what gives a stage a real Backlog / In Progress / Done state and what drives the milestone's progress bar — a Linear milestone has no status of its own, and one with zero issues sits at 0% forever. Each tracker's description **reuses the done-signal stub above**, and each carries a `linear-project:<slot>` label (a fallback reconcile key; the cached id is primary). Tracker count per milestone:

- **Brainstorm, Plan, Work, Human Review** → **1 tracker** each.
- **AI Review** → **2 trackers** — a Claude-review slot and a Codex-review slot — so the milestone reads an honest **50%** when one of the two is captured.
- **CE** → **0 trackers** (ongoing milestone, never 100%).

When the skill moves a tracker to **Done** (SKILL.md Step 5c):

- **Brainstorm / Plan** — moved to Done **automatically** when the skill pushes the artifact (the push satisfies the done-signal). On upgrading a pre-existing project whose artifact was *already* pushed, the tracker is **migration-seeded already-Done** at creation, so the milestone isn't stranded at 0%.
- **Work / both AI-Review slots / Human Review** — **not** auto-completed; a human moves the tracker when the manual done-signal is met (100% work, each review captured, UAT signoff).
- **CE** — no tracker; never moved to Done.

The Done state is discovered per team via `list_issue_statuses` (the `completed`-type state) — never hardcoded. Tracker completion is read live for status only, never cached.

## Why these signals differ

The six stages do not share one definition of "done" — that is the point of stating each one explicitly:

- **Brainstorm / Plan** are *artifact* milestones: done = the markdown is in Linear as a Document.
- **Work** is a *progress* milestone: done = manual 100% (no git/PR-derived % in v1).
- **AI Review** is a *capture* milestone: done = two distinct review slots filled (the skill does not run the reviews — humans do).
- **Human Review** is a *signoff* milestone: done = a stakeholder records UAT acceptance.
- **CE** is an *ongoing* milestone: it has no "done" — it accrues compounded learnings indefinitely.
