---
name: linear-project
description: Turn a project into a Linear project under the RevOps team, in two modes. CE-build mode takes a Compound Engineering brainstorm, scaffolds the six CE milestones (Brainstorm, Plan, Work, AI Review, Human Review, CE), and backs each with a skill-managed tracker issue so milestone progress is movable (Linear computes % from completed issues, not descriptions). It pushes the artifact-bearing stages (Brainstorm, Plan) as two project Documents each — a plain-language summary plus the full markdown — and auto-completes their trackers on push. Custom-milestone mode is for ad hoc ops projects (list-building, vendor evals): inline lightweight discovery, user-defined phases with tracker issues, and project-level Discovery + Plan Documents. On a fresh project it asks which mode to use. Use when the user says "set up a Linear project", "push this to Linear", "scaffold the CE project", or invokes /linear-project. Self-contained — discovers and caches its own Linear team. Requires the linear-server HTTP MCP.
---

# linear-project

Create and maintain one Linear project that mirrors the Compound Engineering workflow, so a project's stage and progress are legible to teammates and stakeholders who don't live in the terminal. The skill scaffolds a fixed six-milestone spine, backs each stage with a skill-managed **tracker issue** (AI Review gets two, the ongoing CE milestone gets none), populates the project page from a CE brainstorm, and pushes each **artifact-bearing** stage's artifact (Brainstorm and Plan — the other four stages carry no pushed artifact and are tracked by hand) into Linear as two native Documents — a plain-language summary (primary, reader-facing) plus the full markdown it links to.

**Progress is issue-driven.** Linear computes milestone and project progress from the **issues** completed under each milestone, not from milestone descriptions. So the plain-language synopsis + Document links live on the tracker **issue** (where they move the bar), the milestone description stays a thin done-signal stub, and the skill auto-completes the two stages it performs (Brainstorm, Plan on artifact push) while leaving Work / AI Review / Human Review for a human to close. `--status` reports issue/milestone progress read-only; `--dry-run` suppresses every issue write. This is the mechanism behind the legibility goal — a movable progress bar, not a misleading 0%.

**Linear is the source of truth for project/milestone state. Git is canonical for artifact content.** A push is a visibility snapshot, not a live mirror — see "Post-create change classification" for how the skill handles work that evolves after creation.

**Reconcile reads existence, never lifecycle.** Every mutating path first reads current Linear state and reconciles it against cached config (see "Reconcile state"). That read inspects **existence** — "does this project / milestone / Document / tracker-issue id still resolve in Linear?" — and acts on it (this is how `--status` detects a Document deleted in the UI). It must **never** import Linear-owned **lifecycle/workflow state** (project status planned/started/done, milestone progress) as authoritative content input. Git + config remain authoritative for content; Linear owns lifecycle state. **Issue completion state is the one read the skill consults live** (for `--status` reporting and the first-vs-re-push auto-complete decision) but **never caches** — a stale cached flag would risk reporting a milestone done after the owner reopened its issue; only the issue *id* is cached, never its state. This delivery is one-directional: do not treat "one-directional delivery" as license to skip the existence read — existence reconciliation and lifecycle-state import are different things.

**This skill is self-contained and has no Atlas coupling.** It discovers and caches its own team in two of its own files — a repo-local `.linear-project.yaml` and a user-global `~/.config/linear-project/defaults.yaml` (the team default, so the team question fires once per machine, not once per repo — see Step 1). It never reads `.atlas-config.yaml` and never touches Atlas themes, commitments, stakeholders, or ledger records.

## Invocation

- `/linear-project` — smart default: inspect repo + config state and do the next right thing (discover team → create → push a new stage → report status). **On a fresh project it first asks the project-kind question** — a standard **CE build** (fixed six milestones) or a **custom-milestone ops project** (user-defined phases, inline discovery) — and routes accordingly. The CE path is unchanged; see Step 2 and `references/custom-milestone-mode.md`.
- `/linear-project --create` — force the **CE** create lifecycle (project page + six milestones + push Brainstorm). This flag is CE-only and bypasses the project-kind question; custom-milestone projects are reached via bare `/linear-project` (answer "custom" at the mode question) or a config already set to `mode: custom`.
- `/linear-project --push-brainstorm` — push the brainstorm artifact into the Brainstorm milestone.
- `/linear-project --push-plan` — push the plan artifact into the Plan milestone.
- `/linear-project --repush [stage]` — re-push a changed-but-same-shape artifact (e.g. a typo-fixed plan) over its existing snapshot. Scoped to re-snapshotting; does NOT trigger the post-create change classification prompt.
- `/linear-project --status` — read-only: report each stage's state without writing.
- `/linear-project --dry-run` — preview what would change; write nothing to Linear or config.

## Config — `.linear-project.yaml`

Repo-local, written on first run. The config has **two shapes selected by the top-level `mode` field** — `ce` (the fixed six-milestone CE spine) and `custom` (user-defined ops milestones). **`mode` is absent in v1/v1.1 configs and an absent `mode` is treated as `ce`** (backward compatible — see below). The two shapes are disjoint: a `mode: ce` config uses the stage-keyed `milestones` map and two-Document `documents` block; a `mode: custom` config uses an ordered milestone list and single-Document `documents` slots. No run ever has to disambiguate a list-vs-map block — `mode` decides.

### CE shape (`mode: ce` — the default / six-milestone spine)

```yaml
mode: ce                         # absent ⇒ ce (v1/v1.1 backward compat)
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
documents:                       # per-stage pushed Documents (authoritative match keys)
  # id/pushed_at/content_hash describe the FULL markdown Document (source of truth).
  # summary_id/summary_pushed_at describe the plain-language summary Document (primary, reader-facing).
  brainstorm: { id: <full-doc-id|null>, pushed_at: <ISO8601|null>, content_hash: <sha|null>, summary_id: <summary-doc-id|null>, summary_pushed_at: <ISO8601|null> }
  plan: { id: <full-doc-id|null>, pushed_at: <ISO8601|null>, content_hash: <sha|null>, summary_id: <summary-doc-id|null>, summary_pushed_at: <ISO8601|null> }
issues:                          # per-stage tracker issue id — drives milestone progress (Linear computes % from completed issues)
  # id is the ONLY cached field; completion state is read live from Linear during reconcile, never cached
  # (a stale cached flag would risk showing a milestone done when the owner reopened its issue).
  brainstorm:   { id: <issue-id|null> }
  plan:         { id: <issue-id|null> }
  work:         { id: <issue-id|null> }
  ai_review:    { claude: { id: <issue-id|null> }, codex: { id: <issue-id|null> } }   # two slots, one per reviewer
  human_review: { id: <issue-id|null> }
  # no `ce` slot — CE is an ongoing milestone with no tracker (never reaches 100%)
previous_projects: []            # prior projects, never destroyed: [{project_id, url, archived_at}]
v2_of: <project-id|null>         # set when this project is a v2 of an earlier one
last_run: <ISO8601|null>
```

The per-stage **milestone ids and document ids are the authoritative match keys** for later pushes and updates. Each stage pushes **two Documents**: the **full markdown** (id = `documents.<stage>.id`) and a **plain-language summary** (id = `documents.<stage>.summary_id`). Title prefixes are only a fallback match, used when config has no id (e.g. a project hand-created via the native-template path): the summary fallback prefix is `{Stage} —` and the full-doc fallback prefix is `{Stage} (full) —`. These two prefixes are disjoint — `{Stage} (full) —` does not start with `{Stage} —` (the `(full)` segment intervenes), so a prefix match on `{Stage} —` resolves the summary unambiguously.

**Why two Documents per stage (CE).** Linear is the source of truth for *legibility* to teammates and stakeholders who don't live in the terminal — that is the skill's adoption goal. A wall of technical plan markdown pasted into a Linear Document is not legible to that audience. So each stage pushes a **plain-language summary Document as the primary, reader-facing artifact** and the **full markdown as a second Document** the summary links to for technical depth. The **tracker issue body** carries the synopsis that points at the summary (Step 5 b — this is what moves the milestone's progress bar). `content_hash` stays on the **full** Document (the source of truth); the summary and the issue body are both **regenerated from the full artifact whenever the full Document changes** (Step 5/6), so neither drifts from the content it summarizes.

### Custom shape (`mode: custom` — user-defined ops milestones)

```yaml
mode: custom                     # set at create time on the custom path
team_id: <uuid>
team_key: <KEY>
linear_project_id: <uuid|null>
linear_project_url: <url|null>
milestones:                      # ORDERED LIST of user-defined phases (not the stage-keyed map)
  # each phase carries its own ordered `issues` list — the discrete work co-designed in the discovery interview (Step C.7).
  # Linear computes the phase's progress from these issues' completion; an empty list means the phase has no tracker work yet.
  - { name: <phase-name>, id: <milestone-id|null>, issues: [ { title: <issue-title>, id: <issue-id|null> } ] }
  - { name: <phase-name>, id: <milestone-id|null>, issues: [] }
documents:                       # single project-level Document per slot (no summary split)
  discovery: { id: <doc-id|null>, pushed_at: <ISO8601|null>, content_hash: <sha|null> }
  plan:      { id: <doc-id|null>, pushed_at: <ISO8601|null>, content_hash: <sha|null> }
previous_projects: []
v2_of: <project-id|null>
last_run: <ISO8601|null>
```

In custom mode the **ordered `milestones` list preserves the owner's phase order** (D3); each entry's `id` is the authoritative match key once created, `name` is the create/heal key before an id exists. Each entry also carries an ordered **`issues` list** — the discrete work co-designed with the owner in the discovery interview (Step C.7) — whose completion drives that phase's progress. **Custom issues are owner-closed** (the skill never auto-completes them — there is no skill-performed done-signal in custom mode) and all carry one shared `linear-project:custom` label, so the **config-stored issue `id` is the sole reconcile key** for custom issues (the label is not unique per issue, unlike the CE per-slot labels). The `documents` block has exactly two slots — `discovery` and `plan` — each a **single project-level Document** (no `summary_id`, no two-Document split, per D5). `content_hash` lives directly on each single Document and uses the **same normalization rule as the CE path** (see Step 6 — LF newlines, strip trailing whitespace, exclude frontmatter, SHA-256 over the body); it is not restated here.

**Mode also lives in the Linear project Brief.** Because `.linear-project.yaml` is gitignored, a teammate on a fresh clone has no local `mode`. At create time the skill writes a `linear-project-mode: <mode>` marker into the project Brief alongside the existing `linear-project-key` build-key marker. The adoption path reads this marker so an adopted project re-establishes its mode **before** any scaffold or push runs. Config `mode` is the fast path; the Brief marker is the fresh-clone fallback.

### Schema versioning and backward compatibility

**Schema is v1.3 and backward-compatible.** The `issues` block (CE: stage-keyed map of tracker-issue ids; custom: per-milestone `issues` list) is new in v1.3; `mode` is new in v1.2; `content_hash` (per document), `summary_id` / `summary_pushed_at` (per document), and `previous_projects` (top-level) are from v1.1. **Absent fields default to null/empty/ce:**
- A missing `mode` is treated as `ce` — an existing v1/v1.1 config (including the current dogfood `.linear-project.yaml`) keeps working unchanged with no `mode` key.
- A missing CE `issues` block (or a null slot within it) means "no tracker issue for that stage yet" — the next run seeds it via the single-Issue reconcile/push guard (Step 4). A missing custom `issues` list on a milestone entry is treated as `[]` (no tracker work yet).
- A missing `content_hash` is "never hashed"; a missing `summary_id` is "summary never pushed" (CE only); a missing `previous_projects` is `[]`.

`content_hash` powers change detection (Step 6) and same-shape skip (Step 5). `summary_id` (CE only) tracks the plain-language summary Document so re-runs update it in place rather than duplicating it (Step 5). `previous_projects` is **write-mostly**: it is populated by v2 create (Step 6) and dead-project recreate (Step 3/Errors) and read by nothing beyond preserving the prior mapping — it earns its keep as a non-destructive record of superseded projects, not as a feature. The single active `linear_project_id` + `milestones` + `documents` block remains the "current project" pointer in both shapes.

## User-global team default — `~/.config/linear-project/defaults.yaml`

The team is a **per-user constant**; `.linear-project.yaml` is **per-repo**. Without a global default, every new repo re-asks the team question. This file holds the team default so the question fires **once per machine**:

```yaml
team_id: <uuid>
team_key: <KEY>
```

It is mode-agnostic and **only** holds these two keys — no project/milestone/document ids (those are inherently per-repo and live in `.linear-project.yaml`). Step 1 resolves the team in priority order: repo-local `team_id` (explicit per-repo override, always wins) → this global default (adopted into the repo-local config without asking) → discovery (prompt, then write **both** files). A stale/invalid global `team_id` re-prompts rather than failing loud. This is the skill's own config file — not Atlas config; see the self-contained note at the top.

## Steps

**`--dry-run` suppresses every write (required at each call site, not just the summary).** Under `--dry-run`, no `save_project` / `save_milestone` / `save_document` call and no config write executes — including first-run team discovery, which writes neither the repo-local `.linear-project.yaml` nor the user-global `~/.config/linear-project/defaults.yaml` (print `would: write team_id <id>` for each instead). Wrap **each** mutation site with the `would:` prefix as it is reached, not only the Step 7 summary. Read calls (`list_teams`, `list_projects`, `get_project`) still run so the preview is accurate. Blocking prompts are simulated/skipped (state the default that would be used). The dry run reports what *would* change and changes nothing.

### Reconcile state (shared primitive)

Every mutating path begins by reconciling Linear reality against cached config. The **read + compare** half is shared; the **heal action differs per path** — do not collapse the five heal policies into one verb (create has no cached project to read yet and reconciles against `list_projects` instead; `--status` must never write). Cite the relevant row by name from the steps below rather than re-specifying it.

**Shared read + compare:** for an existing project, call `get_project(includeMilestones: true, includeResources: true)` and compare the returned milestones and Documents against the cached `milestones` / `documents` ids in `.linear-project.yaml`. Note which cached ids still resolve, which are missing in Linear, and which Linear objects exist with no cached id.

**Per-path heal table:**

| Path | Read source | Heal policy |
|------|-------------|-------------|
| `--status` (Step 7 / Step 5) | `get_project(includeMilestones, includeResources)` + `list_issues(project: <id>)` | **Report-only** — flag divergence, report issue/milestone progress, never write or recreate |
| Scaffold (Step 4) | `get_project(includeMilestones)` | Create missing milestones (idempotent guard) |
| Push (Step 5) | `get_project(includeResources)` | Adopt-or-update the Document by id |
| Issue (Step 4 seed / Step 5 push / Step C) | `list_issues(project: <id>, milestone)` scoped to the project id, or `get_project` | Adopt-or-create exactly one tracker issue via the single-Issue push guard (Step 5); report-only under `--status` |
| Create (Step 3) | `list_projects` (+ `get_project` per candidate) | Adopt an existing matching project, else create |
| Dead id (Step 2) | `get_project` → not-found/archived | **Fail loud** — confirm-to-clear, never silent recreate |

**Issue reads MUST be hard-filtered by `linear_project_id`.** Marker labels are *team-scoped* — every `/linear-project` project in a team has a "Brainstorm" milestone with a `linear-project:brainstorm`-labeled issue — so a label match alone is not unique within a team. Always pass the project id to `list_issues`; never resolve a milestone by name across the team. Without this, the guard can silently bind two projects to one issue.

Reconcile reads **existence** only and never imports Linear lifecycle/state as content input (see the "Reconcile reads existence, never lifecycle" principle above). Issue *completion state* is read live during reconcile **for `--status` reporting and divergence flagging only** — it is **never cached** (a stale cached flag would risk reporting a milestone done after the owner reopened its issue) and it is **never an input to the auto-complete first-vs-re-push decision**. That decision keys solely off cached `documents.<stage>.pushed_at` (Step 5 b): live completion state cannot distinguish a genuine first push (issue open, never completed) from a re-push after a human reopened a completed tracker (issue also open) — only the cached push sentinel can.

### 1. First-run team discovery (with user-global default)

The team is a **per-user constant** (the same person almost always files every CE project under the same team), but the repo-local `.linear-project.yaml` is **per-repo** — so without a global default, every new repo re-asks the team question. To ask **once per machine** instead of once per repo, the skill keeps a user-global default file: **`~/.config/linear-project/defaults.yaml`** (this skill's OWN file — see the self-contained note below; it is not Atlas config). It holds only `team_id` + `team_key`.

Resolution order — first hit wins:

a. **Repo-local config.** Read `.linear-project.yaml` in the repo root. If `team_id` is set, validate it against `list_teams` (R11): if it is absent from / inaccessible in the returned teams, fail loud per Errors ("wrong / inaccessible cached `team_id`"). Otherwise use it and continue to the router — **do not ask, do not read the global default** (the repo-local value is an explicit per-repo override and always wins).
b. **User-global default.** If the repo-local `team_id` is missing/null, read `~/.config/linear-project/defaults.yaml`. If it has a `team_id`, validate it against `list_teams` the same way; on success, **adopt it into the repo-local `.linear-project.yaml`** (write `team_id` + `team_key`) and continue to the router **without asking**. If the global `team_id` fails validation, fall through to discovery (c) rather than failing loud — a stale global default should re-prompt, not block.
c. **Discovery (only when neither config has a usable `team_id`).** Call `list_teams`; render a numbered list (`id`, `key`, `name`); prompt "Which team should hold this project?" (default to the RevOps team if present). This runs before the mode question, so it is mode-agnostic. On answer, write `team_id` + `team_key` to **both** the repo-local `.linear-project.yaml` **and** the user-global `~/.config/linear-project/defaults.yaml` (creating the directory if absent) — the global write is what stops every future repo from re-asking.

Discovery is not a terminal step — after any branch resolves the team, continue to the smart-default router.

Under `--dry-run`, neither the repo-local nor the global write executes (print `would: write team_id <id>` for each); validation reads still run.

This skill is self-contained: `list_teams`, the repo-local `.linear-project.yaml`, and the user-global `~/.config/linear-project/defaults.yaml` are its **only** config sources. It reads no external config — in particular never `.atlas-config.yaml`.

### 2. Smart-default router (bare `/linear-project`)

**Mode gate (fresh project — fires before any brainstorm check).** When config has **no `linear_project_id`** (a fresh project), the FIRST action is the project-kind question — asked *before* the repo is even scanned for a brainstorm, because custom mode legitimately has no brainstorm and the missing-brainstorm stop must never fire ahead of the mode choice. **Skip the question if `mode` is already set in config** (an interrupted prior run persisted the choice before creating the project — line below); reuse the persisted `mode` rather than re-asking. Otherwise fire the blocking question tool:

> **"Standard CE build (fixed six milestones), or a custom-milestone ops project?"**
> - **CE build** — a product/feature build that follows the fixed CE spine (Brainstorm → Plan → Work → AI Review → Human Review → CE). Sourced from a `/ce-brainstorm` artifact.
> - **Custom-milestone ops project** — an ad hoc / manual ops project with user-defined phases (list-building, vendor eval, data-matching). Runs inline discovery; needs no prior brainstorm.

Persist the answer to `mode` in config immediately (read-back rule); the `linear-project-mode: <mode>` Brief marker is written at create time (Step 3 for CE, Step C for custom). Then dispatch by mode:

**`mode: ce` — fresh project (unchanged from v1.1):**

| Config state | Brainstorm artifact in repo? | Action |
|---|---|---|
| No `linear_project_id` | No | Stop. Tell the owner to run `/ce-brainstorm` first (AE2). |
| No `linear_project_id` | Yes | Run the create lifecycle (Step 3) → scaffold milestones (Step 4) → push Brainstorm (Step 5). |

The missing-brainstorm stop lives **inside the CE branch** — it must not fire before the mode question, because custom mode has no brainstorm.

**`mode: custom` — fresh project:** skip the brainstorm check entirely and enter the custom-milestone path (Step C): inline discovery → milestone + issue co-design → write local docs → create project → push project-level Discovery + Plan Documents → create user-defined milestones → create the co-designed tracker issues under each phase.

**Existing project (`Has linear_project_id` — both modes fork here too):** the dead-id guard is mode-agnostic and runs **first**; only then is `mode` read and the path chosen.

| Step | Action |
|---|---|
| 1. Dead-id guard (any mode) | **Dead-id guard first** (Step 3 / Errors: if `get_project` on the cached id returns not-found/archived, fail loud — confirm-to-clear, never silent recreate). |
| 2. Read `mode` | Read `mode` from config, or — on a fresh clone with no local config — from the `linear-project-mode` Brief marker of the adopted project (the dead-id guard's `get_project` already fetched the Brief). |
| 3a. `mode: ce` | **Re-run the Step 4 scaffold** (its idempotent guard self-heals a half-built spine); inspect state (Step 5); push any not-yet-pushed Brainstorm or Plan artifact (the only two artifact-bearing stages); report status (Step 7). |
| 3b. `mode: custom` | Run the **custom reconcile/heal (Step C)**: ordered-list milestone guard + single project-level Discovery/Plan doc push + co-designed issue reconcile (C.7, by config id). **Explicitly bypass the Step 4 six-milestone scaffold and the Step 5 two-doc push.** Report status (Step 7, custom variant). |

The CE "Has project" branch runs the Step 4 scaffold **every time**, not only on create. Step 4's read-then-create guard makes this safe (no duplicates), and it is what heals a project whose milestone loop died partway (e.g. an OAuth lapse after 3 of 6 milestones).

**Mode guard (both directions — protects against a lost-config re-run).** The Step 4 six-milestone scaffold refuses to run against a project whose Brief marker says `mode: custom`; the custom milestone guard (Step C) refuses a `mode: ce` project. So a re-run that lost its local config (and reads mode from the Brief marker) can never CE-fy a custom project or impose custom phases on a CE project.

Explicit flags (`--create`, `--push-*`, `--repush`, `--status`) override the router and run that path directly.

### 3. Create lifecycle (F1)

Runs once per project. Skip if `linear_project_id` is already set (unless `--create` is forced on an empty config).

a. **(CE mode only.)** Locate the brainstorm artifact: glob `docs/brainstorms/*-requirements.md`. If none, stop with the "brainstorm first" message (AE2). If multiple, pick latest-by-date and confirm the choice with the owner before proceeding. **When this lifecycle is reused by the custom path (Step C.4), step a is replaced** — custom mode has no brainstorm; it derives the page fields from the Discovery doc (`*-discovery.md`) instead. The brainstorm glob and the AE2 stop are CE-only and must not fire on the custom path.
b. Derive the project page fields from the brainstorm:
   - **Name** = the brainstorm title.
   - **Short Description** (`summary`, ≤255 chars) = a one-line distillation of the Summary block.
   - **Brief** (`description`, markdown) = the brainstorm's Summary block prose. The full requirements doc does NOT go here — it becomes the Brainstorm Document in Step 5. Keep the page scannable.
c. Prompt the owner (blocking question tool) for:
   - **Priority** — 0=None, 1=Urgent, 2=High, 3=Medium, 4=Low.
   - **Start date** and **Target date** (YYYY-MM-DD).
d. Read the git repo URL: `git remote get-url origin`. Fold it into the Brief as a markdown link (`[repo](<url>)`). **There is no project-link MCP tool** — the repo URL lives in the Brief, not a separate link resource (R4). If there is no `git remote`, warn and continue without the link. Also embed a **stable build-key marker** in the Brief — a machine-readable line `linear-project-key: <sha of (repo-remote-URL + brainstorm filename)>`. This key survives project renames and Brief prose edits and disambiguates multiple builds in one repo; it is the primary key the pre-create adoption query (step d.2) and any future adoption match on. Embed the **mode marker** alongside it — a line `linear-project-mode: ce` — so a fresh clone with no local config can re-establish mode from the Brief before any scaffold/push (the read-mode fallback at Step 2, and the bidirectional mode guards at Step 4 / Step C.6, both depend on this marker existing). This is the CE-side counterpart to Step C.4's `linear-project-mode: custom` marker.

d.1. **Pre-create adoption query (Reconcile state, Create row — required before any `save_project`):** query `list_projects` scoped to `team_id` and look for an already-existing project for this build, matching in priority order (Decision 3):
   1. **Build key (primary):** the `linear-project-key:` marker in the project Brief.
   2. **Repo URL (secondary):** the repo remote URL in the Brief (for projects created before the marker existed).
   3. **Brainstorm-derived name (tertiary):** name match, only when neither key nor URL is available.

   **`list_projects` field-shape fallback:** if `list_projects` does not return each project's Brief/description, the build-key and URL arms cannot be evaluated from the list call alone. In that case, match by **name first** to get a small candidate set, then call `get_project` on each name-near candidate to read its Brief and run the build-key / URL cross-check. Do not assume `list_projects` returns the Brief.

   **Known limitation of the fallback (rename gap — scoped, not closed):** because this fallback gathers candidates by **name**, a project that was **renamed** in Linear would not enter the candidate set, so its Brief is never fetched and the build-key match never runs — meaning the "renames are safe" guarantee (README) holds only on the normal path where `list_projects` returns Briefs. This is an accepted edge: closing it would require fetching every team project's Brief on each create (N extra `get_project` calls), which is not worth it for a path that only triggers if the Linear MCP omits Briefs. If a duplicate is created this way, recover via the same archive-one-and-repoint flow as the concurrent-create residual.

d.2. **Adopt-or-create decision:**
   - **Match found →** surface the matched project's **owner/lead + team** (from the query result) and prompt the owner to **adopt** it: write the existing project's id + url (and, via the Step 4 scaffold + Step 5 reconcile, its milestone/Document ids) into local config instead of creating. Adoption is the cross-machine dedup mechanism — config stays gitignored, so a teammate on a fresh clone adopts rather than duplicates.
   - **Multiple matches** (e.g. monorepo, same repo URL across builds) → list them and have the owner pick. **Never auto-adopt the first.**
   - **No match, or adoption declined →** proceed to create (step e).

e. Create the project (only when step d.2 resolves to "create"):
   ```
   save_project(
     name        = <Name>,
     summary     = <Short Description ≤255>,
     description = <Brief + repo markdown link + linear-project-key marker + linear-project-mode: ce marker>,
     priority    = <0-4>,
     startDate   = <start>,
     targetDate  = <target>,
     addTeams    = [team_id],
   )
   ```
   Create sets `name` / `summary` / `description` (+ milestones in Step 4) only. It does **not** write or later overwrite Linear-owned lifecycle/state fields (status, progress) — those belong to Linear (R14).
f. Capture the returned project id + url into `.linear-project.yaml` — subject to the read-back rule below.
f.1. **Concurrent-create detection:** immediately after `save_project`, re-run the build-key query (d.1). If it now returns **more than one** matching project, another run created one concurrently — surface `duplicate detected — another run created a project for this build concurrently` with a manual-merge hint (pick one project, archive the other, point config at the keeper). This is the documented residual of the non-atomic `list_projects`-then-create gap (README + Risks).
g. On `save_project` failure: do NOT write config; fail loud with the recovery hint (Errors). Do not proceed to milestones.
h. **Authz boundary on adopted ids:** being able to *read* an adopted project does not guarantee *write* access. If a later `save_milestone` / `save_document` on an adopted id returns **403**, fail loud as a permissions error (distinct from a 401 re-auth — see Errors/R10); do not retry.

**Dead-project recovery (fires on the Step 2 router's "Has `linear_project_id`" branch, before scaffold/push):** run **Reconcile state** (Dead-id row) — `get_project` on the cached `linear_project_id`. If it returns **not-found or archived**, the cached project is dead. **Fail loud** and offer **confirm-to-clear** (same interaction shape as the Step 1 team-discovery prompt): "the cached Linear project no longer exists — clear it and recreate, or restore it in Linear?" On confirm, the skill itself clears the active pointer (do not instruct a manual yaml edit), and **before** recreating, pushes the dead `{project_id, url}` onto `previous_projects` with `archived_at` (symmetry with the v2 path, Step 6) so the dead id is preserved, not discarded. Then recreate via the normal create lifecycle (including the adoption query). **Never silently recreate from a dead id**, and never write into a tombstoned/archived project. See the matching Errors entry.

**Verify-before-record (read-back rule — applies to every `save_*` call site in Steps 3, 4, 5):** never write an id (or hash) to `.linear-project.yaml` until the `save_*` call has returned a non-error result with a non-null id — and, for `save_document`, non-empty content. If the call returns an error envelope or a null/empty result, do **not** record it; surface the failure and retry-or-abort per the Errors retry policy (R10). A config entry must always point at a write that actually landed.

### 4. Six-milestone scaffold (idempotent)

Create the fixed CE spine, in order: **Brainstorm, Plan, Work, AI Review, Human Review, CE.** The canonical list, with each stage's done-signal, lives in `references/milestones.md` — read it as the single source of truth for names, order, and done-signal text.

**Mode guard (D2 — required before scaffolding):** this scaffold is CE-only. If the project's `linear-project-mode` Brief marker says `custom` (or config `mode` is `custom`), **refuse to run** and fail loud — never impose the six-milestone spine on a custom ops project. This guards the lost-config fresh-clone case where mode is read from the Brief marker. (Symmetric with Step C.6's reverse-guard refusing a `mode: ce` project.)

**Idempotent read-then-create guard** (required — `save_milestone` does NOT dedupe by name; a second create with the same name makes a second milestone):

a. Read existing milestones first: `get_project(includeMilestones: true)`.
b. For each of the six stages, in order: create the milestone only if a milestone with that name is absent. Leave existing ones untouched.
   ```
   save_milestone(project = <project-id>, name = <stage>, description = <stub + done-signal>)
   ```
c. **Incremental writeback (required):** capture each returned milestone id into `.linear-project.yaml` under `milestones.<stage>` **immediately after each successful `save_milestone`**, not at the end of the loop — a verified id (Step 3 read-back) must be persisted before moving to the next stage, so an interruption never orphans an already-created milestone.

   **Continue-on-error policy:** if one `save_milestone` fails, do not abort the whole scaffold. Record the milestones that already succeeded (their ids are already persisted via incremental writeback), surface the failed stage in the summary (Step 7), and rely on the next run — which re-enters this scaffold via the self-healing router — to create the remaining milestones. Distinguish **transient** errors (timeout/429/5xx → bounded retry per Errors/R10) from **terminal** ones (401/403/4xx → fail loud, no retry).
d. Each milestone's description stub states its **done-signal**. **`references/milestones.md` is the single source of truth for the exact stub strings — use the "Milestone description stubs" block there verbatim; do not restate the wording here.** Two skill-mechanics notes that are not part of the stub text:
   - **Work:** there is **no numeric milestone-progress MCP setter** — the owner records % in the milestone description by hand (manual boundary).
   - **AI Review:** pre-seed the two capture slots (**Claude review**, **Codex review**) exactly as the stub in `references/milestones.md` shows.
e. **Seed one tracker issue per milestone (required — this is what makes progress movable).** Linear computes milestone/project progress from completed issues, not descriptions, so a milestone with no issue can never read anything but 0%. After each milestone is created/confirmed, invoke the **single-Issue reconcile/push guard** (Step 5) to ensure its tracker issue(s) exist, with a body derived from the milestone's done-signal stub. The per-stage tracker counts are canonical in `references/milestones.md` ("Tracker issues drive progress") — restated here for the seeding mechanics, not redefined:
   - **Brainstorm, Plan, Work, Human Review** → one tracker each (slots `brainstorm`, `plan`, `work`, `human_review`).
   - **AI Review** → **two** trackers, titled to name their reviewer slot (e.g. "AI Review — Claude", "AI Review — Codex"), each carrying its own slot label (`ai-review-claude`, `ai-review-codex`).
   - **CE** → **no** tracker (ongoing milestone, never reaches 100%).
   - **Seed state — open by default, with one migration exception:** a tracker is created **open** unless it is a Brainstorm/Plan slot whose artifact is **already pushed** (`documents.<stage>.pushed_at` is set) **and** has **no tracker yet** (`issues.<stage>.id` is null). That signature is a legacy/out-of-order project — the artifact's done-signal was already met before the tracker existed — so seed that tracker **completed** (resolve the completed-type state via `list_issue_statuses`; if none resolves, create it open and report, per Errors), so a migrated project does not strand its already-done milestones at 0%. Work / AI Review / Human Review are **always** seeded open (the skill never auto-completes them). **A tracker that already exists in config (`issues.<stage>.id` set) is adopted by id and its state is left untouched** — the seed never re-completes or reopens it (this is what makes the migration-complete safe: a human can't have reopened a tracker that does not yet exist, and an existing tracker's state is the human's to own).
   - Incremental writeback: persist each returned issue id into the `issues` block **immediately after creation**, with the same continue-on-error + transient-vs-terminal classification as the milestone loop (c). The single-Issue reconcile/push guard makes this safe to re-run — a half-seeded project adopts what exists and creates only the missing trackers.

The read-then-create guard — not the MCP — is what enforces the six-milestone spine. Re-running the scaffold on an existing project must not duplicate milestones **or tracker issues**.

### 5. Artifact push engine + state inspection

**Push a stage artifact** (Brainstorm in the create lifecycle; Plan and others when their stage completes):

a. Locate the stage's git markdown (Brainstorm → `docs/brainstorms/*-requirements.md`; Plan → `docs/plans/*-plan.md` **excluding `*-ops-plan.md`**; latest-by-date, confirm if ambiguous). The `*-ops-plan.md` exclusion is load-bearing: the bare `*-plan.md` glob would otherwise match a custom project's `<slug>-ops-plan.md` in a mixed repo and ingest an ops plan as a CE Plan artifact. The CE plan locator must filter out `*-ops-plan.md` so the two modes' plan artifacts stay disjoint.

Each push writes **two Documents** — the **full markdown** (source of truth) and a **plain-language summary** (primary, reader-facing). Both are idempotent (update-by-id, never duplicate). The full Document is pushed first so the summary can link to it.

**Single-Document push guard (shared primitive — both the CE two-Document push below AND the custom path's Step C call this).** For ONE target Document identified by a config **id-slot** and a **title prefix**, before `save_document` run **Reconcile state** (Push row — `get_project(includeResources)`):
   - If the config id-slot is set and still resolves in Linear → update-by-id (`save_document` **with** `id`); do not create.
   - Else if a Document matching the target title prefix exists in Linear but the config id-slot is empty (out-of-band create, e.g. native-template path) → adopt its id into the slot, then update by id; do not create.
   - Else (neither config nor Linear has a match) → create with `save_document(project = <project-id>, title = <title>, content = <content>)`.

   Capture the returned id (plus `pushed_at`, plus a normalized `content_hash` for slots that carry one) into config — **only after** the read-back rule passes (non-null id, non-empty content; Step 3). Re-running must **never** create a duplicate — this mirrors the Step 4 milestone guard, and applies to the explicit `--push-*` / `--repush` flags AND the bare-run push, not only the smart default. This guard is genuinely mode-agnostic: the CE path invokes it twice per stage (full, then summary) and adds a.2 + b on top; the custom path invokes it once per slot and adds neither.

**Single-Issue reconcile/push guard (shared primitive — sibling to the single-Document guard; the Step 4 CE scaffold, the Step 5 push, and the custom Step C all call this).** For ONE target tracker issue identified by a config **id-slot**, its **milestone**, and a **slot marker label**, adopt-or-create exactly one issue without duplicating. Linear computes milestone/project progress from completed issues, so this guard is what makes the progress bar movable.

1. **Ensure the marker label exists (idempotent).** Each managed issue carries a `linear-project:<slot>` label. Slot→label slugs map mechanically by replacing **both `_` and `.` with `-`** (the `.` is the config nesting separator for the two AI Review sub-slots, and it maps the same way as `_`): `brainstorm`, `plan`, `work`, `ai_review.claude`→`ai-review-claude`, `ai_review.codex`→`ai-review-codex`, `human_review`→`human-review`; custom co-designed issues all share `linear-project:custom`. Call `list_issue_labels` (team); if the label is absent, `create_issue_label` once. Fail loud (do not apply) if label creation errors.
2. **Reconcile for the one target issue**, in order:
   - **Config id-slot is set AND resolves in Linear** → `save_issue(id = …)` (update by id). Create nothing.
   - **Config id-slot is set but does NOT resolve in Linear** (the tracker was deleted in the UI) → **report the divergence** in the Step 7 summary (`<slot> tracker deleted in Linear — recreating`), clear the stale id, and fall through to the adopt-or-create steps below to recreate it. A deleted *tracker* is recreated automatically (it is lower-stakes than a deleted *project*, which fails loud per the dead-id guard), but the recreation is **always reported, never silent** (see the matching Errors entry).
   - **Else** read issues **hard-scoped to this project** — `list_issues(project: <linear_project_id>, milestone: <milestone-id>)`, never resolve the milestone by name across the team (labels are team-scoped; see the Reconcile-state note). Then, by how many issues under this milestone carry the slot marker label:
     - **Exactly one** → **adopt** it (record its id, keep the label). Create nothing.
     - **Two or more** → **ambiguous: surface to the owner, never auto-adopt** (R11). Duplicate same-label trackers under one milestone are a corrupted state the skill must not resolve by guessing. Present the numbered list (identifier, title, state, assignee) plus a "none — create a fresh tracker" option; adopt only the chosen one, leave the rest untouched, and note them in the Step 7 summary (see Errors). This is the marker-label sibling of the unmarked-candidate ambiguity below.
     - **Zero marked** → fall through to the unmarked-candidate check below.
   - **Else if one or more *unmarked* issues under this milestone could plausibly be this stage** → **surface to the owner, never guess** (R11). Present a numbered list — each row showing the issue identifier (e.g. `REVOPS-8`), title, state, and assignee — plus a final "none — create a fresh tracker" option. Adopt only the chosen issue (apply the slot label + record its id). Leave the non-chosen candidates **untouched** (not closed, not relabeled) and note them in the Step 7 post-run summary so the owner can clean up manually. Invalid input re-prompts; it never falls through to a guess.
   - **Else (nothing matches)** → create: `save_issue(team, project = <linear_project_id>, milestone = <milestone-id>, title, description = <derived body>, labels: [<slot label>], state: <open>)`.
3. **Body carries a managed-by orientation header.** Every skill-managed issue body begins with a one-line marker — `> Managed by /linear-project — <slot> tracker for this project's <Milestone> milestone.` — so a teammate opening an auto-completed issue sees it is tooling-managed, not a dropped work item. The marker is part of the derived body and is regenerated on every body write.
4. **Read-back rule:** record the returned issue id into config only after a non-error result with a non-null id (parity with the Document/milestone read-back).
5. **`--dry-run`:** suppress `create_issue_label` and every `save_issue`; print `would: create/update issue <slot>` (and `would: surface ambiguous candidates <ids>` where applicable). Read calls still run so the preview is accurate.

**Custom-mode parameterization (the one place the shared primitive forks by path).** For CE, each slot label is unique per milestone, so the "adopt marker-labeled issue" branch (exactly-one-marked → adopt) is a sound unique key. **Custom mode disables the label-adopt branch entirely:** every custom issue shares the one `linear-project:custom` label, so the label is **never** a unique adopt key — not even when exactly one `custom`-labeled issue happens to sit under a phase. For custom, the **config-stored issue id is the sole reconcile key**, and the label only marks an issue as skill-managed. So under a custom phase with a lost config id, the guard **never auto-adopts by the shared label regardless of match count** — one or more `custom`-labeled issues are treated as **ambiguous (R11) and surfaced** to the owner (a single match included), and zero matches falls through to create. (The CE exactly-one-marked adopt is safe only because CE labels are per-slot unique; do not let a custom run take it.)

**a.1 — Full Document.** Invoke the single-Document push guard with **id-slot** `documents.<stage>.id` and **title** `{Stage} (full) — {Project Name}`, content = the stage's git markdown. Record the returned **`id` immediately** under `documents.<stage>` (read-back rule — this is what makes the retry idempotent, since update-by-id never duplicates). **Defer recording `pushed_at` and the normalized `content_hash` (Step 6, Decision 4) until the end of step b, after the auto-complete step has succeeded** — `pushed_at` is the first-push sentinel, so recording it before the issue is completed would mask a stranded completion (see step b and Errors). For Work / AI Review / Human Review there is no auto-complete and no `pushed_at` (those stages are not artifact-bearing), so this deferral applies only to Brainstorm and Plan.

**a.2 — Summary Document.** Generate a **plain-language summary** of the stage artifact — a "what we did and why, in simpler terms" recap for readers who don't live in the terminal (no implementation jargon, no file paths; a few short paragraphs or bullets). The skill (the agent at push time) generates this from the full artifact. End the summary with a link to the full Document from a.1 (e.g. `Full detail: [{Stage} (full) — {Project Name}](<full-doc-url>)`). Then invoke the same single-Document push guard with **id-slot** `documents.<stage>.summary_id` and **title** `{Stage} — {Project Name}` (the summary prefix; not `{Stage} (full) —`), content = the summary. Record the returned id + `summary_pushed_at`. The summary has **no** separate `content_hash` — it is derived from the full Document, whose hash governs regeneration (Step 6).

b. **Synopsis lands on the tracker issue body, not the milestone description.** Linear computes progress from completed issues, so the content that proves a stage is done belongs on its issue. Invoke the **single-Issue reconcile/push guard** (Step 5) for the stage's tracker (`issues.<stage>.id`, its milestone, its slot label) and set the issue body = the managed-by orientation header + a short synopsis + a link to the **summary** Document + the canonical git path (the summary itself links onward to the full Document). The **milestone description is left exactly as the Step 4 done-signal stub** — push no longer rewrites it (no more "preserve stub + append synopsis" dance; the stub simply stays, and the issue carries the synopsis).

   **Auto-complete only Brainstorm and Plan (R5) — the two stages whose done-signal the skill itself performs (the push *is* the signal).** On a **first push only** (`documents.<stage>.pushed_at` was null at the start — see the human-reopen rule below): after the issue **body write succeeds**, resolve the team's completed-type workflow state via `list_issue_statuses` (pick the first state of `completed` type; if none resolves, fail loud rather than guessing a name) and set the issue `state` to it. **Strict order — body write → auto-complete → record `pushed_at` + `content_hash`:**
   - Complete **only after** the body write succeeds — a transient body-write failure must never leave a milestone reading 100% with no synopsis on its issue.
   - Record `documents.<stage>.pushed_at` + `content_hash` (deferred from a.1) **only after the auto-complete succeeds.** If the body write succeeds but the completion call fails, **leave `pushed_at`/`content_hash` unset** — the full Document `id` is already recorded (a.1), so the next run reads the stage as a still-first push (`pushed_at` null), re-runs the push (Document update-by-id is idempotent — no duplicate), re-writes the body, and **retries the completion**. This is what prevents a body-written-but-completion-failed strand (see the matching Errors entry). When `list_issue_statuses` resolves no completed state, the body write still stands but `pushed_at` stays unset and the skipped completion is reported, so the next run retries once a completed state exists.
   - **Work, the two AI Review issues, and Human Review are left open** — the skill never flips a human-driven issue's state; the human closes them when the real-world done-signal is met.

   **Human-reopen rule (chosen rule — state it once, here): only a *first* push auto-completes; a re-push never changes issue state.** **"First push" is defined precisely as: `documents.<stage>.pushed_at` was null/absent at the *start* of this push operation.** This is a purely cached signal — the decision **never consults live Linear completion state** (an open issue is indistinguishable between "first push, never completed" and "re-push after a human reopened it"; only the cached `pushed_at` sentinel separates them). If a human reopened an auto-completed Brainstorm/Plan tracker, `pushed_at` is already set, so the next run reads it as a re-push and leaves the reopen untouched — the skill must not stomp that deliberate signal. So auto-complete fires only on the first push (`pushed_at` was null); on any `--repush` or re-push of changed content (`pushed_at` already set), the skill refreshes the issue body but leaves its state untouched (editing a done — or reopened — issue's body is always fine).

**State inspection** (drives `--status` and the smart default):

- The **config-stored per-stage `id` (full Document) is the authoritative "is this pushed?" key.** `summary_id` tracks the summary Document alongside it.
- `get_project(includeResources: true)` is the Linear-side cross-check (returns documents, links, attachments).
- Title prefixes are a fallback match only when config has no id: `{Stage} (full) —` for the full Document, `{Stage} —` for the summary.

**`--status` is strictly read-only and drift-aware (required):** it MUST run **Reconcile state** (`--status` row — `get_project(includeMilestones, includeResources)`) and report state **against live Linear**, not solely from cached `pushed_at`. It flags divergence read-only and **writes nothing** — no recreate, no adopt, no config write. Healing happens only on a mutating run, never under `--status`.

- **`mode: ce`** — report each of the six stages; check **both** the full Document (`documents.<stage>.id`) and the summary (`summary_id`) against live Linear; a stage missing either is divergent. Example divergence line: `Plan — summary present, but full Document MISSING in Linear (deleted in UI). Run /linear-project to heal.`
- **`mode: custom`** — report the **user-defined milestones** (from the ordered `milestones` list) and the **Discovery / Plan single Documents** (`documents.discovery.id` / `documents.plan.id`) against live Linear. There is no summary to check (single Document per slot). A milestone in config but missing in Linear, or a Document id that no longer resolves, is divergent. Example: `Discovery — cached as pushed but MISSING in Linear (deleted in UI). Run /linear-project to heal.`

**Config ↔ Linear divergence reconciliation** (Linear is authoritative for existence; applies on a **mutating run**, never under `--status`):

- Config has a full-doc id (`documents.<stage>.id`) or `summary_id` but it's **missing in Linear** (deleted) → recreate that Document, re-cache the new id. The summary recreate regenerates from the full artifact and re-links to the full Document.
- A `{Stage} (full) —` or `{Stage} —` Document exists in Linear but is **not in config** (created out-of-band, e.g. native-template path) → adopt its id into the matching slot (`id` or `summary_id`) (heal; do not duplicate).

**`--repush [stage]` (mode-aware validation — D7):** first **validate `[stage]` against the project's actual `mode`**:
   - **`mode: ce`** → valid values `{brainstorm, plan}`.
   - **`mode: custom`** → valid values `{discovery, plan}`.
   - Reject a value that is not valid for the project's mode with a **mode-aware hint**: e.g. `discovery is not a pushable stage for a CE project; valid: brainstorm, plan` / `brainstorm is not a pushable stage for a custom project; valid: discovery, plan`. (Note `plan` is valid in both modes but resolves to different Documents — the CE two-Document plan vs the custom single Plan Document.)

   Then guard on prior push: if the stage's `documents.<stage>.id` is null (never pushed), **refuse** with "nothing to re-push for `<stage>` — push it first". Otherwise re-push:
   - **`mode: ce`** → re-push **both Documents**: update the full Document by its config-stored `id` (`save_document` with `id`) to the latest git content and **re-record the normalized `content_hash`** (Step 6); then **regenerate the summary** from the updated full artifact and update it by `summary_id`. Also **refresh the tracker issue body** (update-by-id via the single-Issue guard) so its synopsis/links match the re-snapshotted artifact — but **never change the issue's state** (per the human-reopen rule, a re-push never auto-completes or reopens; a completed or human-reopened tracker keeps its state).
   - **`mode: custom`** → re-push the **single** Document for that slot via the single-Document push guard (update-by-id to the latest local `*-discovery.md` / `*-ops-plan.md` content, re-record the normalized `content_hash`). No summary to regenerate. (Custom trackers are owner-closed, so there is no issue-state change here either.)

   In either mode, if update-by-id returns not-found (the Document was deleted), fall back to recreate + re-cache the new id for that slot. Without `--repush`, leave an existing snapshot untouched. `--repush` is for re-snapshotting an artifact whose *shape* hasn't changed (typo fix, small edit) — not for evolving the project; it re-snapshots without firing the classification prompt.

   The stage-named **`--push-brainstorm` / `--push-plan`** flags are **CE-only**. Invoked against a `mode: custom` project, they fail loud with the mode-aware hint (custom mode re-pushes by re-running the bare path or `--repush {discovery, plan}`).

### 6. Post-create change classification

**Content-hash change detection (Decision 4 — the trigger).** The hash lives on the **full** Document (`documents.<stage>.content_hash`) — it is the source of truth; the summary has no independent hash and is **regenerated from the full artifact every time the full Document is (re-)pushed**, so it never drifts from what it summarizes. The **tracker issue body is likewise derived** — it is regenerated from the full artifact whenever the full Document is (re-)pushed and carries **no independent hash** (resolves origin OQ4); the full Document's hash governs when both the summary and the issue body regenerate. A first push records `pushed_at` + a normalized `content_hash` together (Step 5 b — both deferred until auto-complete succeeds, for the two auto-completing stages). **"Already-pushed stage" means `documents.<stage>.pushed_at` is set.** A stage with `pushed_at` null — never pushed, or a body-written-but-completion-failed strand — is **not** already-pushed: the router re-runs its push (Step 5), it does not enter this change-detection path. On a **bare run over an already-pushed stage** (`pushed_at` set), compute the git artifact's normalized hash and compare it to the cached hash:

- **Cached hash is null / absent (never hashed — a v1/v1.1 config, including the current dogfood `.linear-project.yaml`) →** there is **no baseline to compare against**, so this is **not** a detected change. **Silently backfill** the computed hash into `documents.<stage>.content_hash` (subject to the read-back rule) and treat the stage as current — **do not re-push, do not fire the classification prompt.** This is the load-bearing backward-compat branch: without it, `null ≠ <any hash>` would wrongly route every v1.1 stage to the heavyweight post-hoc-vs-v2 prompt on the very first bare run. The null hash means "unknown baseline," not "changed shape." Only two **non-null** hashes that differ constitute a detected change.
- **Equal hash →** already current; no-op (do not re-push, do not prompt).
- **Differing hash (both non-null) →** the pushed artifact has changed; do **not** silently no-op and do **not** blindly overwrite. Surface the change and route to the classification prompt below. (This is the conscious, minimal extension that makes drift *visible* via a prompt — it deliberately does not *auto-sync*, which stays out of scope.)

**Normalization rule (load-bearing, not an execution detail).** Hash a **normalized** form so cosmetic churn never fires the heavyweight prompt: line endings → LF, strip trailing whitespace, **exclude YAML frontmatter** from the hashed body, then SHA-256 over the normalized body. Without normalization, a CRLF↔LF difference or an editor reformatting frontmatter would flip the hash with no semantic change and train the owner to dismiss the prompt. (The exact algorithm beyond "SHA-256 over the normalized body" is an execution detail; the normalization rule itself is not.)

When the work has **changed in shape** (not just a typo — new scope, materially different plan, a follow-on effort), prompt the owner to classify the change (blocking question tool):

- **(a) Post-hoc milestone** — an incremental change or addition. Append a new milestone *after* CE on the existing project (the six-milestone CE spine stays intact). Use `save_milestone(project, name = <post-hoc name>, description = <what changed + its own done-signal>)`.
- **(b) New v2 project** — a significant evolution. **Strict ordering, verify before overwrite** (this path is itself a partial-failure surface, so it must not reintroduce the bug the rest of this skill hardens):
   1. Append the current active `{linear_project_id, url, archived_at}` to `previous_projects` and **confirm it persisted** to `.linear-project.yaml`.
   2. Run the create lifecycle (Step 3) for a fresh six-milestone project and **verify the new project's id** (read-back rule).
   3. **Only then** swap the active `linear_project_id`/`linear_project_url` to the new project and set `v2_of: <v1-project-id>`. Add a markdown back-link to the v1 project in the new project's Brief.

   Never overwrite the active pointer before the v1 entry is durably in `previous_projects` and the new id is verified — an interruption at any point must always leave a recoverable pointer to v1.

Rationale: a milestone silently diverging from git undercuts the "Linear as source of truth" adoption goal. Forcing an explicit post-hoc-vs-v2 call keeps Linear legible. `--repush` never triggers this prompt — it is scoped to unchanged-in-shape re-snapshots (it re-snapshots and re-records the hash without classification).

**Custom mode (`mode: custom`) uses the hash trigger but NOT the post-hoc-vs-v2 classification prompt.** The post-hoc-milestone and v2-project concepts are CE-spine constructs that do not map to ops projects. On a bare custom re-run where a Discovery/Plan Document's normalized hash differs, the change-detection path simply **re-snapshots the changed Document in place** (update-by-id via the single-Document push guard, re-record the hash) — equal hash is still a no-op. Milestones are reconciled by the Step C ordered-list guard. A materially different ops project is handled by the documented mode-mis-pick / fresh-project recovery (archive in Linear, clear config, re-run), not a v2 fork.

### C. Custom-milestone path (`mode: custom`)

The parallel branch for ad hoc ops projects (Step 2 routes here when `mode: custom`). It reuses the mode-agnostic primitives **by reference** — Reconcile state (Create / Push / Scaffold / Issue rows), first-run team discovery (Step 1), the read-back rule (Step 3), the single-Issue reconcile/push guard (Step 5), the retry/error policy (Errors), and `--dry-run` write-suppression — and adds only the discovery → elicitation → local-doc-write sequence, the single-Document pushes, the ordered-list milestone guard, and the co-designed issue creation (C.7). **It never runs the Step 4 six-milestone scaffold or the Step 5 a.2/b two-Document push.** The conversational substance (discovery core, floor/ceiling, elicitation heuristics, the phase-vs-issue decision grammar, solution brainstorming, doc shape) lives in `references/custom-milestone-mode.md` — read it before running this path.

**C.1 — Inline discovery (the forcing function, floor-gated).** Run the discovery core from `references/custom-milestone-mode.md`: one question at a time, at most the four-question ceiling (problem, beneficiary, uncertainty, open decisions). The **uncertainty / open-decision floor is non-skippable** — even when the owner pasted milestones, the project is NOT created until the floor is satisfied. Brainstorm creative options for each embedded open decision (be a thinking partner, not a transcriber).

**C.2 — Milestone elicitation (adaptive).** Detect what the owner brought (see the reference): **paste-structured** → structure the bullets into the ordered `milestones` list in the owner's order, confirm; **fuzzy goal** → interview to derive the phases, then confirm the ordered list. Either way the milestones are the owner's — no fixed spine, no imposed CE review/CE stages.

**C.3 — Write local docs (git is canonical).** Generate the plain-language Discovery and Plan docs from the conversation (shapes per the reference) and **write them to local git markdown first**, using these globs: Discovery → `docs/brainstorms/<slug>-discovery.md`, Plan → `docs/plans/<slug>-ops-plan.md` (`<slug>` = the project name, kebab-cased). Discovery is disjoint from CE's `*-requirements.md` by suffix. Plan is NOT disjoint by suffix alone — `<slug>-ops-plan.md` matches the bare `*-plan.md` CE glob — so the disjointness is enforced on the **CE side**: the Step 5 CE plan locator explicitly excludes `*-ops-plan.md` (Step 5 a). A mixed repo never cross-matches as long as that exclusion holds. Re-runs detect content change via the same normalized `content_hash` (Step 6 normalization rule).

**C.4 — Create the project.** Reuse Step 3's create lifecycle **by reference** — same page-population field derivation and the same pre-create adoption query (Reconcile Create row, build-key / repo-URL / name match, adopt-or-create decision, concurrent-create detection, read-back rule). Differences for custom:
   - **Name / Short Description / Brief** are derived from the **Discovery doc** (problem + beneficiary prose), not a brainstorm.
   - Prompt the owner for **priority + start/target dates** (same as CE).
   - Fold in the repo URL markdown link + the `linear-project-key` build-key marker (same as Step 3 d) **and** the `linear-project-mode: custom` marker in the Brief (D2 — this is what lets a fresh clone re-establish mode before any scaffold/push).
   - **Adoption-query scope:** carry only the page-population fields and the build-key / repo-URL dedup match. Do **not** carry any CE-spine-specific prompts (e.g. stage readiness) into the custom path.

**C.5 — Push Discovery + Plan as single project-level Documents.** For each of the two slots, invoke the **single-Document push guard** (the shared primitive in Step 5) exactly once:
   - Discovery → id-slot `documents.discovery.id`, title `Discovery — {Project Name}`, content = the local `*-discovery.md` markdown.
   - Plan → id-slot `documents.plan.id`, title `Plan — {Project Name}`, content = the local `*-ops-plan.md` markdown.

   Record id + `pushed_at` + normalized `content_hash` per slot (read-back rule). **Do NOT invoke Step 5 a.2 (summary generation) or Step 5 b (milestone synopsis link)** — custom docs are born legible (single Document each, D5) and the user-defined milestones carry no artifact (R10).

**C.6 — Create the user-defined milestones (execution-only).** Create the ordered `milestones` list as plain execution phases using an **idempotent read-then-create guard analogous to Step 4**, but iterating the owner's ordered list instead of the fixed spine:
   - **Mode reverse-guard (D2):** before creating, confirm the project's Brief marker is NOT `linear-project-mode: ce`. If it is, fail loud (a CE project must not receive custom phases) — symmetric with the Step 4 scaffold refusing a `mode: custom` project.
   - Read existing milestones: `get_project(includeMilestones: true)`. For each entry in the ordered list, in order: create it only if a milestone with that `name` is absent; leave existing ones untouched. `save_milestone(project = <project-id>, name = <phase name>, description = "<short phase description>")` — **no done-signal stub, no artifact, no synopsis link** (these are execution-tracking phases, not CE stages).
   - **Incremental writeback:** capture each returned milestone id into the ordered list entry's `id` immediately after each successful `save_milestone` (parity with Step 4 — an interruption never orphans a created milestone). Continue-on-error and transient-vs-terminal classification are the same as Step 4 / Errors.

**C.7 — Create the co-designed tracker issues under each phase.** The phase→issue tree elicited in C.1/C.2 (per the decision grammar in `references/custom-milestone-mode.md`) becomes real issues — without them a custom phase reads 0% forever, exactly as a CE milestone would. For each issue under each phase, in order, invoke the **single-Issue reconcile/push guard** (Step 5):
   - Create in an **open** state — `save_issue(team, project = <linear_project_id>, milestone = <phase milestone-id>, title = <issue title>, description = <managed-by header + short description>, labels: [linear-project:custom], state: <open>)`. **Custom issues are owner-closed**: the skill never auto-completes them (custom mode has no skill-performed done-signal), so there is no `list_issue_statuses` / completed-state step here.
   - **Reconcile key is the config-stored issue id, not the label.** All custom issues share the one `linear-project:custom` label, so it is not a unique adopt key (see the single-Issue guard's custom-mode parameterization). Re-runs adopt prior issues **by config id** and never duplicate; a phase with multiple `custom`-labeled issues and a lost config id is surfaced as ambiguous (R11), never auto-adopted by the shared label.
   - **Incremental writeback:** persist each returned issue id into that phase entry's `issues` list immediately after creation (parity with C.6 / Step 4). Continue-on-error and transient-vs-terminal classification are the same as Step 4 / Errors.
   - An **empty phase** (owner explicitly defined no discrete work for it) creates no issue — the milestone exists, reads 0%, and no tracker is forced.

The read-then-create guard heals a partially-created list (creates only the milestones absent by name, in the owner's order) exactly as Step 4 self-heals the CE spine. Re-running the custom path duplicates neither milestones, Documents, nor tracker issues.

### 7. Summary output

Print to the user. **The template branches on `mode`** — CE renders the fixed six-stage block; custom renders the user-defined milestones + the two project-level Documents.

**Every mutating run MUST report what changed at the issue layer (required).** Progress now changes via issues, so without an issue-layer summary the owner cannot tell from the terminal whether the run did anything — progress would shift silently in Linear only. Each mutating step (the single-Issue reconcile/push guard, Step 4 seed, Step 5 auto-complete, Step C.7) feeds this. The `Issues` block reports: issues **created**, **adopted**, **auto-completed**, and any **ambiguous candidates surfaced/left-untouched** (with their ids, so the owner can clean up). `--dry-run` prints the same block as `would:` lines.

**`mode: ce`:**

```
Linear project — {YYYY-MM-DD HH:MM}
  Project:        {name} → {url}
  Milestones:     {N}/6 present {(created M new) if any}
  Pushed:         {stages pushed this run, with Document links}
  Issues:         {created X · adopted Y · auto-completed Z}
    {ambiguous: <ids> surfaced — left untouched, resolve manually}  ← only when applicable
  Status:
    Brainstorm    {pushed <date> · issue done | empty}
    Plan          {pushed <date> · issue done | empty}
    Work          {manual % · issue open | not started}
    AI Review     {Claude: captured/pending · Codex: captured/pending}
    Human Review  {UAT signoff: yes/pending}
    CE            {ongoing — {n} entries}

Config: .linear-project.yaml ({created | updated})
```

**`mode: custom`:**

```
Linear project (custom) — {YYYY-MM-DD HH:MM}
  Project:        {name} → {url}
  Milestones:     {N} present {(created M new) if any}
    {for each user-defined phase, in order}: {phase name} ({k} issues)
  Issues:         {created X · adopted Y}   (custom issues are owner-closed — never auto-completed)
    {ambiguous: <ids> surfaced — left untouched, resolve manually}  ← only when applicable
  Documents:
    Discovery     {pushed <date> | empty}
    Plan          {pushed <date> | empty}

Config: .linear-project.yaml ({created | updated})
```

The custom summary lists the owner's milestones in order (with each phase's issue count), the co-designed issues created/adopted this run, and the two single Documents; it shows **no per-milestone progress hint** beyond the issue counts (the owner closes the issues to advance phases) and **no CE review/CE stages**.

Under `--status` (and whenever a run has performed the Reconcile read), status lines derive from the **live Linear read**, not solely from cached `pushed_at` — a Document cached as pushed but missing in Linear renders as a divergence line (e.g. CE `pushed <date> — full Document MISSING in Linear, run to heal`; custom `Discovery — pushed <date>, MISSING in Linear, run to heal`), not a bare `pushed`. A healthy CE stage shows both the summary and full Document present; a healthy custom slot shows its single Document present.

In `--dry-run`, prefix every write line with `would:` and write nothing.

## Deferred-to-implementation defaults (resolved here)

- **Short Description vs Brief:** Short Description = one-line distillation of the Summary block (≤255); Brief = the Summary block prose. Full requirements doc → Brainstorm Document, not the Brief.
- **Multiple artifacts in repo:** pick latest-by-date; confirm with the owner before using when more than one matches.
- **Milestone `targetDate`:** left null in v1. Do not spread project Start/End across milestones.

## Errors

- **Transient MCP error** (timeout, 429, 5xx) → retry the failed call up to a small bounded N (**≤3**) with exponential backoff before giving up. Only transient classes are retried.
- **401 (auth expired)** → fail loud with the re-auth hint: "Re-run `claude mcp add --transport http linear-server https://mcp.linear.app/mcp` and re-authenticate in the browser, then re-run /linear-project." Never silently no-op. **Do not retry.**
- **403 (forbidden / no write access)** → fail loud with a permissions message ("the Linear token lacks write access to this project — check team membership / project access"). This is *not* a re-auth case (re-auth won't help) and is a realistic outcome of adopting a project (Step 3 h). **Do not retry, do not re-auth-prompt.**
- **Other 4xx** → fail loud; never retry.
- **Linear MCP unreachable at startup** → restart Claude Code (the MCP loads at startup) and re-authenticate if prompted.
- **Wrong / inaccessible cached `team_id`** → after reading a cached `team_id`, cross-check it against `list_teams`. **Repo-local** (`.linear-project.yaml`): if it is absent or inaccessible, fail loud ("cached team_id is not in your accessible teams — fix `team_id` in `.linear-project.yaml` or delete the file to re-run discovery"); do not proceed against an unknown team. **User-global** (`~/.config/linear-project/defaults.yaml`): a stale/invalid `team_id` does **not** fail loud — it falls through to discovery (Step 1c re-prompts and overwrites the bad global default).
- **No brainstorm artifact found on create (CE mode only)** → stop with: "No brainstorm found. Run `/ce-brainstorm` first, then re-run /linear-project." (AE2) This stop is CE-only; custom mode has no brainstorm and never reaches it (the Step 2 mode gate fires first).
- **`save_project` fails on create** → do not write config; surface the error; do not create milestones.
- **Per-stage API error during push** → preserve config (do not corrupt it), continue with other stages, surface the failed stage in the summary.
- **`save_issue` failure** → transient (timeout/429/5xx) → bounded retry per the transient policy; terminal (401/403/4xx) → fail loud, parity with `save_milestone`. On a seed/create failure, persist the issues that already succeeded (incremental writeback), surface the failed slot in the summary, and rely on the next self-healing run to create the rest. Never leave config pointing at an unverified issue id.
- **`create_issue_label` failure** → fail loud **before** applying the label; do not create or update an issue with a label that failed to ensure. (A missing marker would break later adoption.)
- **No `completed`-type workflow state resolves** (`list_issue_statuses` returns none of `completed` type) → fail loud rather than guessing a state name; the body write still stands, but the auto-complete is skipped, `documents.<stage>.pushed_at` is left **unset**, and the skip is reported. The unset `pushed_at` means the next run (once a completed state exists, or via manual completion) re-reads the stage as a first push and retries.
- **Auto-complete fails after the body write succeeded** (`save_issue` body write landed, but the follow-up state-change to the completed status returned an error) → do **not** record `documents.<stage>.pushed_at` / `content_hash`. The full Document `id` is already recorded, so the next run re-reads the stage as a first push (`pushed_at` null), re-pushes idempotently (update-by-id — no duplicate), re-writes the body, and retries the completion. This is the explicit anti-strand path — a partial completion never leaves a stage permanently un-completable.
- **Ambiguous issue match** (two-or-more *unmarked* candidates under a milestone; **or two-or-more issues carrying the same CE slot label** under one milestone — a corrupted duplicate state; or, in custom mode, **one or more** `linear-project:custom` issues under a phase with a lost config id — custom never auto-adopts by the shared label, single match included) → surface the numbered list to the owner and adopt only the chosen one; never guess or auto-adopt. Non-chosen candidates are left untouched and noted in the summary.
- **Tracker issue deleted in Linear** (a cached `issues.<slot>.id` no longer resolves) → report the divergence in the summary (`<slot> tracker deleted in Linear — recreating`), clear the stale id, and recreate via the single-Issue guard's adopt-or-create path. Unlike a deleted *project* (which fails loud), a deleted *tracker* is recreated automatically — but always reported, never silent.
- **Cached project not found / archived** (`get_project` on `linear_project_id` returns not-found/archived) → fail loud; offer confirm-to-clear (Step 3 dead-project recovery). On confirm, archive the dead id to `previous_projects` and recreate. Never silently recreate from a dead id.
- **`.linear-project.yaml` malformed** → fail loud with the file path; do not silently recreate it.
- **Custom path — discovery floor unsatisfied** → do **not** create the project. The uncertainty / open-decision floor (Step C.1, `references/custom-milestone-mode.md`) is non-skippable; if the owner has not surfaced what's uncertain, hold and ask, even when milestones were pasted. A custom project is never produced from elicitation alone.
- **Cross-mode stage flag** (`--repush <stage>` or `--push-brainstorm`/`--push-plan` whose stage is not valid for the project's `mode`) → fail loud with the **mode-aware hint** (e.g. "`brainstorm` is not a pushable stage for a custom project; valid: discovery, plan"). Stage-named `--push-*` flags are CE-only. Do not silently no-op or guess.
- **Mode mis-pick** (the project-kind question is a one-shot gate; CE and custom schemas are disjoint, so there is no in-skill conversion) → point at the documented recovery path: archive the Linear project, clear `linear_project_id`/`mode` from `.linear-project.yaml`, and re-run to pick the other mode. The skill does not convert a project between modes in v1.

## MCP target

`linear-server` — HTTP transport at `https://mcp.linear.app/mcp` (registered via `claude mcp add --transport http linear-server https://mcp.linear.app/mcp`). OAuth runs in the browser on first connection.

Verified tools used by this skill:
- `list_teams` — first-run discovery.
- `save_project` — create-or-update by `id`. Whole project page in one call: `name`, `summary` (≤255), `description` (markdown Brief), `priority` (0–4), `startDate`/`targetDate`, `addTeams`. **No project-link / resource-create field** — the repo URL lives in the Brief.
- `save_milestone` — create-or-update; `id` accepts a milestone name or ID. `project` required. Does NOT dedupe by name (see Step 4 guard).
- `save_document` — create-or-update by `id`; on create pass `title` + a single parent (`project`). Backs `--repush`.
- `get_project` — `includeMilestones: true` (spine verification + idempotency read), `includeResources: true` (pushed-state detection). **All milestone reads — including single-milestone reads — go through `get_project(includeMilestones: true)`. There is no `get_milestone` / `list_milestones` on the verified surface; do not call them.**
- `list_projects` — pre-create adoption query (Step 3 d.1), scoped to `team_id`.
- `save_issue` — create-or-update tracker issues. `team` + `title` required on create; accepts `project`, `milestone` (name or ID), `state` (workflow state type/name/ID), `labels`, markdown `description`, `assignee`. Backs the single-Issue reconcile/push guard, the Step 4 seed, the Step 5 auto-complete, and Step C.7.
- `list_issues` — issue reconcile reads. **Always pass `project: <linear_project_id>`** (plus `milestone`) to hard-scope reads to this project — marker labels are team-scoped and not unique within a team.
- `list_issue_statuses` — resolve the team's `completed`-type workflow state for Brainstorm/Plan auto-complete (pick the first `completed`-type state; fail loud if none resolves).
- `list_issue_labels` — check whether a `linear-project:<slot>` marker label already exists on the team before creating it.
- `create_issue_label` — create a missing `linear-project:<slot>` marker label once (idempotent; fail loud on error before applying).

**All `save_*` content uses real newlines, not literal `\n`** — pass actual line breaks in markdown content, never the two-character escape.

If the MCP isn't reachable, restart Claude Code (the MCP loads at startup) and re-authenticate if prompted.
