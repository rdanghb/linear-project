---
name: linear-project
description: Turn a completed Compound Engineering brainstorm into a fully-formed Linear project under the RevOps team — scaffolds the six CE workflow milestones (Brainstorm, Plan, Work, AI Review, Human Review, CE), populates the project page, and pushes each stage's markdown artifact as a project-scoped Linear Document with a linked milestone synopsis. Use when the user says "set up a Linear project", "push this to Linear", "create the Linear project for this", "scaffold the CE project", or invokes /linear-project. Self-contained — discovers and caches its own Linear team. Requires the `linear-server` HTTP MCP at https://mcp.linear.app/mcp.
---

# linear-project

Create and maintain one Linear project that mirrors the Compound Engineering workflow, so a project's stage and progress are legible to teammates and stakeholders who don't live in the terminal. The skill scaffolds a fixed six-milestone spine, populates the project page from a CE brainstorm, and pushes each stage's markdown artifact into Linear as a native Document with a linked milestone synopsis.

**Linear is the source of truth for project/milestone state. Git is canonical for artifact content.** A push is a visibility snapshot, not a live mirror — see "Post-create change classification" for how the skill handles work that evolves after creation.

**This skill is self-contained and has no Atlas coupling.** It discovers and caches its own team in a repo-local `.linear-project.yaml`. It never reads `.atlas-config.yaml` and never touches Atlas themes, commitments, stakeholders, or ledger records.

## Invocation

- `/linear-project` — smart default: inspect repo + config state and do the next right thing (discover team → create → push a new stage → report status).
- `/linear-project --create` — force the create lifecycle (project page + six milestones + push Brainstorm).
- `/linear-project --push-brainstorm` — push the brainstorm artifact into the Brainstorm milestone.
- `/linear-project --push-plan` — push the plan artifact into the Plan milestone.
- `/linear-project --repush [stage]` — re-push a changed-but-same-shape artifact (e.g. a typo-fixed plan) over its existing snapshot. Scoped to re-snapshotting; does NOT trigger the post-create change classification prompt.
- `/linear-project --status` — read-only: report each stage's state without writing.
- `/linear-project --dry-run` — preview what would change; write nothing to Linear or config.

## Config — `.linear-project.yaml`

Repo-local, written on first run. Schema:

```yaml
team_id: <uuid>                  # Linear team that holds the project
team_key: <KEY>                  # cosmetic; team_id drives all API calls
linear_project_id: <uuid|null>   # null until --create runs
linear_project_url: <url|null>
milestones:                      # per-stage milestone id (authoritative match key)
  brainstorm: <milestone-id|null>
  plan: <milestone-id|null>
  work: <milestone-id|null>
  ai_review: <milestone-id|null>
  human_review: <milestone-id|null>
  ce: <milestone-id|null>
documents:                       # per-stage pushed Document (authoritative match key)
  brainstorm: { id: <doc-id|null>, pushed_at: <ISO8601|null> }
  plan: { id: <doc-id|null>, pushed_at: <ISO8601|null> }
v2_of: <project-id|null>         # set when this project is a v2 of an earlier one
last_run: <ISO8601|null>
```

The per-stage **milestone ids and document ids are the authoritative match keys** for later pushes and updates. A `{Stage} —` title prefix is only a fallback match, used when config has no id (e.g. a project hand-created via the native-template path).

## Steps

### 1. First-run team discovery

Read `.linear-project.yaml` in the repo root. If it is missing OR `team_id` is null:

a. Call `list_teams`.
b. Render a numbered list of teams to the user (`id`, `key`, `name`).
c. Prompt: "Which team should hold this CE project?" (default to the RevOps team if present).
d. Write `team_id` + `team_key` into `.linear-project.yaml`.
e. Continue to the smart-default router (do not exit — discovery is not a terminal step).

Discovery uses only `list_teams` and this skill's own `.linear-project.yaml`. It reads no external config.

### 2. Smart-default router (bare `/linear-project`)

| Config state | Brainstorm artifact in repo? | Action |
|---|---|---|
| No `linear_project_id` | No | Stop. Tell the owner to run `/ce-brainstorm` first (AE2). |
| No `linear_project_id` | Yes | Run the create lifecycle (Step 3) → scaffold milestones (Step 4) → push Brainstorm (Step 5). |
| Has `linear_project_id` | — | Inspect state (Step 5 state inspection); push any new stage artifact not yet pushed; report status (Step 7). |

Explicit flags (`--create`, `--push-*`, `--repush`, `--status`) override the router and run that path directly.

### 3. Create lifecycle (F1)

Runs once per project. Skip if `linear_project_id` is already set (unless `--create` is forced on an empty config).

a. Locate the brainstorm artifact: glob `docs/brainstorms/*-requirements.md`. If none, stop with the "brainstorm first" message (AE2). If multiple, pick latest-by-date and confirm the choice with the owner before proceeding.
b. Derive the project page fields from the brainstorm:
   - **Name** = the brainstorm title.
   - **Short Description** (`summary`, ≤255 chars) = a one-line distillation of the Summary block.
   - **Brief** (`description`, markdown) = the brainstorm's Summary block prose. The full requirements doc does NOT go here — it becomes the Brainstorm Document in Step 5. Keep the page scannable.
c. Prompt the owner (blocking question tool) for:
   - **Priority** — 0=None, 1=Urgent, 2=High, 3=Medium, 4=Low.
   - **Start date** and **Target date** (YYYY-MM-DD).
d. Read the git repo URL: `git remote get-url origin`. Fold it into the Brief as a markdown link (`[repo](<url>)`). **There is no project-link MCP tool** — the repo URL lives in the Brief, not a separate link resource (R4). If there is no `git remote`, warn and continue without the link.
e. Create the project:
   ```
   save_project(
     name        = <Name>,
     summary     = <Short Description ≤255>,
     description = <Brief + repo markdown link>,
     priority    = <0-4>,
     startDate   = <start>,
     targetDate  = <target>,
     addTeams    = [team_id],
   )
   ```
f. Capture the returned project id + url into `.linear-project.yaml`.
g. On `save_project` failure: do NOT write config; fail loud with the recovery hint (Errors). Do not proceed to milestones.

### 4. Six-milestone scaffold (idempotent)

Create the fixed CE spine, in order: **Brainstorm, Plan, Work, AI Review, Human Review, CE.** The canonical list, with each stage's done-signal, lives in `references/milestones.md` — read it as the single source of truth for names, order, and done-signal text.

**Idempotent read-then-create guard** (required — `save_milestone` does NOT dedupe by name; a second create with the same name makes a second milestone):

a. Read existing milestones first: `get_project(includeMilestones: true)` (or `list_milestones`).
b. For each of the six stages, in order: create the milestone only if a milestone with that name is absent. Leave existing ones untouched.
   ```
   save_milestone(project = <project-id>, name = <stage>, description = <stub + done-signal>)
   ```
c. Capture each returned milestone id into `.linear-project.yaml` under `milestones.<stage>`.
d. Each milestone's description stub states its **done-signal** (from `references/milestones.md`):
   - Brainstorm / Plan → "Done when the stage artifact is pushed here as a Document."
   - Work → "Done when owner-set completeness reaches 100%. Repo: <link>."
   - AI Review → "Done when both reviews are captured." Pre-seed two slots: **Claude review** and **Codex review**.
   - Human Review → "Done on stakeholder UAT signoff."
   - CE → "Ongoing — fed post-launch and after each bug triaged via /ce-compound. Never closed like a build milestone."

The read-then-create guard — not the MCP — is what enforces the six-milestone spine. Re-running the scaffold on an existing project must not duplicate milestones.

### 5. Artifact push engine + state inspection

**Push a stage artifact** (Brainstorm in the create lifecycle; Plan and others when their stage completes):

a. Locate the stage's git markdown (Brainstorm → `docs/brainstorms/*-requirements.md`; Plan → `docs/plans/*-plan.md`; latest-by-date, confirm if ambiguous).
b. Create the Document:
   ```
   save_document(project = <project-id>, title = "{Stage} — {Project Name}", content = <git markdown>)
   ```
c. Capture the returned doc id + `pushed_at` into config under `documents.<stage>`.
d. Update the stage milestone (by its config-stored id) with a synopsis + a link to the Document + the canonical git path:
   ```
   save_milestone(id = <milestones.<stage>>, description = <short synopsis + Document link + git path>)
   ```

**State inspection** (drives `--status` and the smart default):

- The **config-stored per-stage document id is the authoritative "is this pushed?" key.**
- `get_project(includeResources: true)` is the Linear-side cross-check (returns documents, links, attachments).
- The `{Stage} —` title prefix is a fallback match only when config has no id.

**Config ↔ Linear divergence reconciliation** (Linear is authoritative for existence):

- Config has a doc id but it's **missing in Linear** (deleted) → recreate the Document, re-cache the new id.
- A `{Stage} —` Document exists in Linear but is **not in config** (created out-of-band, e.g. native-template path) → adopt its id into config (heal; do not duplicate).

**`--repush [stage]`:** update the existing Document by its config-stored id (`save_document` with `id`) to the latest git content. If update-by-id returns not-found (the Document was deleted), fall back to recreate + re-cache the new id. Without `--repush`, leave an existing snapshot untouched. `--repush` is for re-snapshotting an artifact whose *shape* hasn't changed (typo fix, small edit) — not for evolving the project (see next step).

### 6. Post-create change classification

When a project already exists and the underlying work has **changed in shape** (not just a typo — new scope, materially different plan, a follow-on effort), do NOT silently re-snapshot. Prompt the owner to classify the change (blocking question tool):

- **(a) Post-hoc milestone** — an incremental change or addition. Append a new milestone *after* CE on the existing project (the six-milestone CE spine stays intact). Use `save_milestone(project, name = <post-hoc name>, description = <what changed + its own done-signal>)`.
- **(b) New v2 project** — a significant evolution. Run the create lifecycle (Step 3) for a fresh six-milestone project; set `v2_of: <v1-project-id>` in the new project's config and add a markdown back-link to the v1 project in the new project's Brief.

Rationale: a milestone silently diverging from git undercuts the "Linear as source of truth" adoption goal. Forcing an explicit post-hoc-vs-v2 call keeps Linear legible. `--repush` never triggers this prompt — it is scoped to unchanged-in-shape re-snapshots.

### 7. Summary output

Print to the user:

```
Linear project — {YYYY-MM-DD HH:MM}
  Project:        {name} → {url}
  Milestones:     {N}/6 present {(created M new) if any}
  Pushed:         {stages pushed this run, with Document links}
  Status:
    Brainstorm    {pushed <date> | empty}
    Plan          {pushed <date> | empty}
    Work          {manual % | not started}
    AI Review     {Claude: captured/pending · Codex: captured/pending}
    Human Review  {UAT signoff: yes/pending}
    CE            {ongoing — {n} entries}

Config: .linear-project.yaml ({created | updated})
```

In `--dry-run`, prefix every write line with `would:` and write nothing.

## Deferred-to-implementation defaults (resolved here)

- **Short Description vs Brief:** Short Description = one-line distillation of the Summary block (≤255); Brief = the Summary block prose. Full requirements doc → Brainstorm Document, not the Brief.
- **Multiple artifacts in repo:** pick latest-by-date; confirm with the owner before using when more than one matches.
- **Milestone `targetDate`:** left null in v1. Do not spread project Start/End across milestones.

## Errors

- **Linear MCP unavailable / OAuth expired** → fail loud with the recovery hint: "Re-run `claude mcp add --transport http linear-server https://mcp.linear.app/mcp` and re-authenticate in the browser, then re-run /linear-project." Never silently no-op.
- **No brainstorm artifact found on create** → stop with: "No brainstorm found. Run `/ce-brainstorm` first, then re-run /linear-project." (AE2)
- **`save_project` fails on create** → do not write config; surface the error; do not create milestones.
- **Per-stage API error during push** → preserve config (do not corrupt it), continue with other stages, surface the failed stage in the summary.
- **`.linear-project.yaml` malformed** → fail loud with the file path; do not silently recreate it.

## MCP target

`linear-server` — HTTP transport at `https://mcp.linear.app/mcp` (registered via `claude mcp add --transport http linear-server https://mcp.linear.app/mcp`). OAuth runs in the browser on first connection.

Verified tools used by this skill:
- `list_teams` — first-run discovery.
- `save_project` — create-or-update by `id`. Whole project page in one call: `name`, `summary` (≤255), `description` (markdown Brief), `priority` (0–4), `startDate`/`targetDate`, `addTeams`. **No project-link / resource-create field** — the repo URL lives in the Brief.
- `save_milestone` — create-or-update; `id` accepts a milestone name or ID. `project` required. Does NOT dedupe by name (see Step 4 guard).
- `save_document` — create-or-update by `id`; on create pass `title` + a single parent (`project`). Backs `--repush`.
- `get_project` — `includeMilestones: true` (spine verification + idempotency read), `includeResources: true` (pushed-state detection).
- `list_milestones` / `get_milestone` — milestone reads.

If the MCP isn't reachable, restart Claude Code (the MCP loads at startup) and re-authenticate if prompted.
