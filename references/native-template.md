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
4. **Push artifacts as Documents** (optional, manual): for Brainstorm and Plan, create **two** project Documents per stage —
   - the **full markdown** titled `{Stage} (full) — {Project Name}` (paste the raw artifact markdown), and
   - a **plain-language summary** titled `{Stage} — {Project Name}` (a non-technical "what we did and why" recap that ends with a link to the full Document).

   Add a synopsis + a link to the **summary** Document to the matching milestone description (the summary links onward to the full Document).
5. **Hand it back to the skill (optional):** a hand-created project is compatible with `/linear-project`. On the next run, the skill's reconciliation step adopts the existing Documents into `.linear-project.yaml` by title-prefix (the config-less fallback match): `{Stage} (full) —` → `documents.<stage>.id`, `{Stage} —` → `summary_id`. Keep the two title prefixes distinct (`(full)` only on the full Document) so adoption maps each to the right slot.

## Parity checklist

Confirm the hand-built project matches the canonical spine:

- [ ] Project lives under the RevOps team.
- [ ] Exactly six milestones exist.
- [ ] Milestones are in order: Brainstorm → Plan → Work → AI Review → Human Review → CE.
- [ ] Each milestone's description states its done-signal (per [`milestones.md`](milestones.md)).
- [ ] AI Review shows two distinct slots: **Claude review** and **Codex review**.
- [ ] CE is framed as ongoing/never-closed, not a build milestone.
- [ ] Project Brief contains the git repo as a markdown link.
- [ ] Each pushed stage has two Documents: a plain-language summary (`{Stage} —`) and the full markdown (`{Stage} (full) —`), with the milestone synopsis linking to the summary.
- [ ] Any extra milestone is appended *after* CE (post-hoc), never inserted into the six-milestone spine.
