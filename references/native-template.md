# Native Linear Template — Manual Fallback

**Scope: CE-build mode only.** This manual fallback covers the fixed six-milestone CE spine (`mode: ce`). It does **not** cover `mode: custom` (custom-milestone ops projects) — those have user-defined milestones, no fixed spine, no CE review stages, and **no manual-parity path**: custom-milestone projects are skill-only. There is nothing to hand-build for them, because their structure is whatever the owner defines during the skill's inline discovery (see `references/custom-milestone-mode.md`).

The `/linear-project` skill is the standard, automated path. Use this manual procedure when a CE-build project's complexity exceeds the standard scaffold and you want to hand-create or customize it directly in the Linear UI.

**Why this is manual:** Linear's reusable project-template feature is not creatable via the MCP. There is no MCP tool to define or export a saved project template, so the fallback is a documented Linear-UI procedure plus the parity checklist below — not an MCP artifact. The skill remains the only automated path.

**Parity rule:** the milestone names, order, and done-signals here must match [`milestones.md`](milestones.md) exactly. That file is the single source of truth. If you change the spine, change it there first, then update this doc — never the reverse.

## Manual setup in the Linear UI

1. **Create the project** under the **RevOps** team. (Projects > New project, team = RevOps.)
2. **Set the page fields:**
   - **Name** — the brainstorm title.
   - **Summary** (short description) — one line distilled from the brainstorm's Summary block.
   - **Description** (Project Brief) — the brainstorm's Summary block prose, plus a markdown link to the git repo (`[repo](<git remote url>)`). The repo URL goes in the Brief because Linear has no separate project-link resource.
   - **Priority**, **Start date**, **Target date** — set per the owner's call.
3. **Add the six milestones, in this exact order** (copy names + done-signal stubs from [`milestones.md`](milestones.md)):
   1. Brainstorm
   2. Plan
   3. Work
   4. AI Review — include the two capture slots (Claude review, Codex review) in the description.
   5. Human Review
   6. CE
4. **Add one tracker issue per milestone (required for progress — this is what moves the bar).** Linear computes milestone/project progress from completed issues, not descriptions, so a milestone with no issue is stuck at 0%. The per-stage tracker counts below are canonical in [`milestones.md`](milestones.md) ("Tracker issues drive progress") — restated here for the manual-build mechanics, not redefined. Create, assigned to each milestone:
   - **Brainstorm, Plan, Work, Human Review** → one issue each.
   - **AI Review** → **two** issues ("AI Review — Claude", "AI Review — Codex").
   - **CE** → **none** (ongoing milestone, never 100%).
   - Give each issue a **marker label** `linear-project:<slot>` (`brainstorm`, `plan`, `work`, `ai-review-claude`, `ai-review-codex`, `human-review`) so the skill can adopt it on a later run. Create all issues **open**; the synopsis + Document links (step 5) go on the issue **body**, not the milestone description.
5. **Push artifacts as Documents** (optional, manual): for Brainstorm and Plan, create **two** project Documents per stage —
   - the **full markdown** titled `{Stage} (full) — {Project Name}` (paste the raw artifact markdown), and
   - a **plain-language summary** titled `{Stage} — {Project Name}` (a non-technical "what we did and why" recap that ends with a link to the full Document).

   Add a synopsis + a link to the **summary** Document to the matching **tracker issue body** (the summary links onward to the full Document). The milestone description stays the done-signal stub. Then **complete** the Brainstorm and Plan issues (their done-signal is "artifact pushed") so those milestones read 100%; leave Work / AI Review / Human Review issues open for a human to close.
6. **Hand it back to the skill (optional):** a hand-created project is compatible with `/linear-project`. On the next run, the skill's reconciliation step adopts the existing Documents into `.linear-project.yaml` by title-prefix (the config-less fallback match): `{Stage} (full) —` → `documents.<stage>.id`, `{Stage} —` → `summary_id`. Keep the two title prefixes distinct (`(full)` only on the full Document) so adoption maps each to the right slot. The skill adopts the **tracker issues** by their `linear-project:<slot>` marker label (project-scoped), recording each id into the config `issues` block — so label them correctly to avoid the skill creating duplicates.

## Parity checklist

Confirm the hand-built project matches the canonical spine:

- [ ] Project lives under the RevOps team.
- [ ] Exactly six milestones exist.
- [ ] Milestones are in order: Brainstorm → Plan → Work → AI Review → Human Review → CE.
- [ ] Each milestone's description states its done-signal (per [`milestones.md`](milestones.md)).
- [ ] AI Review shows two distinct slots: **Claude review** and **Codex review**.
- [ ] CE is framed as ongoing/never-closed, not a build milestone.
- [ ] Project Brief contains the git repo as a markdown link.
- [ ] Every milestone except CE has ≥1 tracker issue (AI Review has two), each carrying its `linear-project:<slot>` marker label; CE has none.
- [ ] Brainstorm and Plan tracker issues are completed (so their milestones read 100%); Work / AI Review / Human Review issues are open for a human to close.
- [ ] Each pushed stage has two Documents: a plain-language summary (`{Stage} —`) and the full markdown (`{Stage} (full) —`), with the synopsis + summary link on the **tracker issue body** (the milestone description stays the done-signal stub).
- [ ] Any extra milestone is appended *after* CE (post-hoc), never inserted into the six-milestone spine.
