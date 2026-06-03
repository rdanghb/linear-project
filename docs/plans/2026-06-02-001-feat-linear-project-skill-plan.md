---
title: "feat: /linear-project — CE workflow template for Linear"
type: feat
status: completed
date: 2026-06-02
origin: docs/brainstorms/2026-06-02-linear-project-ce-workflow-template-requirements.md
---

# feat: /linear-project — CE workflow template for Linear

## Summary

Build a self-contained `/linear-project` skill (a `SKILL.md` prompt-spec plus companion docs) that turns a completed Compound Engineering brainstorm into a fully-formed Linear project under the RevOps team: it scaffolds the six CE workflow milestones, populates the project page in one `save_project` call, and pushes each stage's markdown artifact as a project-scoped Linear Document with a linked milestone synopsis. Ships with a native-template fallback (documented manual Linear-UI setup + parity checklist) and a setup README for teammates who already run Claude Code. The skill is independent of Atlas — it discovers and caches its own team config.

---

## Problem Frame

The RevOps team is adopting Compound Engineering and Linear at the same time, with no shared, consistent place where a project's stage and progress live (see origin: docs/brainstorms/2026-06-02-linear-project-ce-workflow-template-requirements.md). Work happens in a practitioner's terminal and is invisible to teammates and stakeholders, and without a template each person would improvise their own Linear structure. This is the team's first structured Linear workflow, so it has to be identical every time and teachable from a README.

---

## Requirements

**Project creation & scaffolding**
- R1. Skill is invoked after a CE brainstorm exists; first invocation creates the project (does not pre-create empty).
- R2. On create, populate the project page (Name, Short Description, Project Brief, Priority, Start/End dates); derive Name/Description/Brief from the brainstorm, prompt for Priority + dates.
- R3. On create, create all six milestones at once, in order: Brainstorm, Plan, Work, AI Review, Human Review, CE.
- R4. On create, surface the project's git repo URL on the project page — embedded as a markdown link in the project Brief/`description` (read from `git remote`). Linear's MCP exposes no project-link create tool, so the repo URL lives in the Brief, not a separate link resource.
- R8. Projects are created under the RevOps team; the skill discovers/caches the team itself (no Atlas config dependency).

**Artifact push**
- R5. After Brainstorm, push the brainstorm requirements markdown to its stage (Milestone 1 / Brainstorm Document).
- R6. After Plan, push the plan markdown to its stage (Milestone 2 / Plan Document).
- R7. Pushes are one-time snapshots; `--repush` re-pushes a changed artifact. Git is canonical for content; Linear owns project/milestone state.

**Per-milestone semantics**
- R9. AI Review is scaffold-and-capture: two slots (Claude, Codex); humans run both, skill records results; skill does not run reviews in v1.
- R10. Work tracks completeness via owner-set manual %; git repo linked at project level (R4).
- R11. Human Review is a UAT milestone completed by stakeholder signoff (manual).
- R12. CE is an ongoing milestone fed post-launch and per bug via `/ce-compound`; never "closed" like build milestones.
- R13. Skill and README document each milestone's distinct "done" signal.

**Native template fallback**
- R14. A native Linear template encodes the same six milestones for manual hand-creation when complexity exceeds the standard scaffold.
- R15. Skill scaffold and native template stay structurally identical (same six milestones, same order).

**Documentation**
- R16. README walks a teammate (Claude Code already installed) through: install Linear MCP + OAuth, install the Compound Engineering skill repo, enable `/linear-project`, run it once.
- R17. README documents the workflow itself (six stages, done-signals, when to invoke) for training.

**Origin actors:** A1 Project owner, A2 `/linear-project` skill, A3 AI reviewers (Claude + Codex), A4 Stakeholders (UAT), A5 Linear (RevOps team, system of record).
**Origin flows:** F1 Project birth (post-Brainstorm create), F2 Stage artifact push, F3 Review capture.
**Origin acceptance examples:** AE1 (covers R1, R2, R3), AE2 (covers R1), AE3 (covers R7), AE4 (covers R9).

---

## Scope Boundaries

- Skill auto-running the Claude review and auto-posting it — out (v1 captures human-run reviews).
- Git/PR-state-derived Work % — out; Work % is manual/owner-set.
- Driving Codex from the skill — out; Codex is human-run, result captured.
- Artifact drift detection / auto re-sync — out; v1 is one-time snapshot + manual `--repush`.
- Pulling Linear state back into the repo — out; Linear owns state, no repo-side consumer in v1.
- Bare-laptop install (no Claude Code) in the README — out; README assumes Claude Code present.
- Raw `.md` file blobs attached to project/milestone — out; Linear attachments are issue-only + deprecated. Content is mirrored as native Linear Documents instead.

### Deferred to Follow-Up Work

- Any Atlas integration (reading `.atlas-config.yaml`, coupling to `atlas-linear-sync`, mirroring themes/commitments): explicitly v2/v3, a separate effort. v1 must have zero Atlas coupling.
- Downloadable `.md` file object in Linear (representative-issue + attachment workaround): v2 if ever needed.

---

## Context & Research

### Relevant Code and Patterns

- `skills/atlas-linear-sync/SKILL.md` — the structural template for a Linear-touching skill: frontmatter (`name`, `description`), `## Invocation` with flags, numbered `## Steps`, `## Errors`, `## MCP target`, `--dry-run` discipline, fail-loud-on-MCP-unavailable. Mirror this shape; do NOT inherit its Atlas/theme coupling or its `.atlas-config.yaml` dependency.
- Other `skills/atlas-*/SKILL.md` — frontmatter + invocation conventions for Rich's skills; `~/.claude/skills/{name}/SKILL.md` is the install location.

### Institutional Learnings

- `docs/solutions/architecture-patterns/atlas-three-layer-personal-workflow-2026-05-21.md` — only existing solution doc; informs skill-spec conventions, not Linear specifics. No Linear-specific learnings exist yet (candidate for a `ce-compound` entry after this ships).

### External References

- Linear MCP (`linear-server`, HTTP transport) tool schemas, parameter lists verified live against the MCP during planning:
  - `save_project`: create-or-update (pass `id` to update an existing project). `name`, `summary` (≤255 chars), `description` (markdown, the Brief), `priority` (0=None, 1=Urgent, 2=High, 3=Medium, 4=Low), `startDate`/`targetDate`, `addTeams`/`setTeams`, `lead`, `state`. Entire project page is one call. **No project-link / resource-create field exists** — see R4.
  - `save_milestone`: create-or-update — pass `id` (accepts a milestone **name or ID**) to update an existing milestone's `description`/`targetDate`; omit `id` and pass `name` to create. `project` required. This confirms the post-push milestone-synopsis writeback is supported (it is an update, not a second create).
  - `save_document`: create-or-update — pass `id` (document ID or slug) to overwrite an existing Document's `content`; omit `id` and pass `title` + a single parent (`project` here) to create. This confirms `--repush` (update-in-place) is supported.
  - `get_project`: `includeMilestones: true` returns the project's milestones (backs the six-milestone count/order verification and the idempotency read-check); `includeResources: true` returns documents, links, attachments (backs pushed-state detection). Both are real flags. Dedicated `list_milestones` and `get_milestone` tools also exist.
  - `create_attachment`: issue-only + deprecated. **There is no project-link create tool anywhere in the MCP surface** — the git repo URL must be embedded in the project Brief, not added as a separate link resource (R4).

---

## Key Technical Decisions

- **Artifact landing = per-stage Linear Document + milestone synopsis/link** (resolves origin's only Resolve-Before-Planning question): full markdown → a project-scoped Document titled `{Stage} — {Project}`; milestone `description` holds a short synopsis + a link to the Document + the canonical git path. Rationale: `save_document` is purpose-built for long-form (milestone descriptions are not); Documents render natively and are searchable; `get_project includeResources` makes pushed-state detectable.
- **Self-contained, Atlas-independent config**: skill keeps a repo-local `.linear-project.yaml` (team_id/key, linear_project_id/url, per-stage document ids, pushed-at timestamps) and runs first-run team discovery (`list_teams` → prompt → cache). Rationale: teammates without the Atlas vault must be able to run it; Atlas is v2/v3.
- **Smart-default + flags invocation** (mirrors `atlas-linear-sync`): bare `/linear-project` inspects state and does the next right thing; `--create`, `--push-brainstorm`, `--push-plan`, `--repush [stage]`, `--status`, `--dry-run` for explicit control.
- **Project Brief ≠ full brainstorm**: project `description` (Brief) is a short derived summary (the brainstorm's Summary block); the full requirements doc goes into the Brainstorm Document. Keeps the project page scannable.
- **Native template is a documented manual setup, not an MCP artifact**: Linear's reusable project-template feature isn't creatable via MCP, so the fallback is a README-linked manual Linear-UI procedure + a parity checklist; the skill remains the only automated path. R15 parity is enforced by a shared milestone-list definition referenced by both.
- **Skill is net-new, not an extension of `atlas-linear-sync`**: different source (CE brainstorms), shape (single 6-milestone project), and zero Atlas coupling.
- **Post-create change = explicit classification, never silent drift** (resolves the P1 staleness concern): once a project exists, when the underlying work changes the skill does not silently re-snapshot. It surfaces a choice — (a) **post-hoc milestone**: an incremental change/addition tracked as a new milestone appended to the existing project (the six-milestone CE spine stays intact; the post-hoc milestone sits after CE), or (b) **new v2 project**: a significant evolution that gets its own fresh six-milestone project, linked back to the v1 project. The owner decides which; `--repush` remains the narrow remedy for re-snapshotting an *unchanged-in-shape* artifact (e.g. a typo-fixed plan), not for evolving the project. Rationale: a stale milestone silently diverging from git undercuts the "Linear as source of truth" adoption goal; forcing an explicit post-hoc-vs-v2 call keeps Linear legible.

---

## Open Questions

### Resolved During Planning

- Where do pushed artifacts land? → per-stage project-scoped Linear Documents + milestone synopsis/link (see Key Technical Decisions).
- Can artifacts hold the same markdown content as the git files? → Yes, as native Linear Documents (faithful content mirror). Raw `.md` file attachment is not available at project/milestone scope (issue-only, deprecated) and is out of scope.
- How does the skill detect pushed state for the smart default? → config-stored per-stage document id is authoritative; `get_project includeResources: true` is the Linear-side cross-check; `{Stage} —` title prefix is a fallback only when config has no id (e.g. native-template-created projects). Divergence reconciliation in U4 (Linear authoritative for existence).

### Deferred to Implementation

- Exact derivation of Short Description vs Brief from the brainstorm (which sections/précis) — settle against a real brainstorm during build.
- Artifact selection when multiple brainstorm/plan files exist in the repo (latest-by-date vs prompt) — decide against real repo contents; default latest-by-date with a disambiguation prompt.
- Milestone `targetDate` population — whether to spread project Start/End across milestones or leave milestone dates null in v1.

---

## Output Structure

    skills/linear-project/
      SKILL.md                  # the skill spec (U1–U4)
      README.md                 # setup + workflow training docs (U6)
      references/
        native-template.md      # manual Linear-UI setup + parity checklist (U5)
        milestones.md           # canonical 6-milestone list + done-signals, referenced by skill + template (U3/U5)

---

## High-Level Technical Design

> *This illustrates the intended approach and is directional guidance for review, not implementation specification. The implementing agent should treat it as context, not code to reproduce.*

**Invocation state machine (bare `/linear-project`):**

| Repo config state | Brainstorm artifact? | Action |
|---|---|---|
| No `linear_project_id` | No | Stop; tell owner to brainstorm first (AE2) |
| No `linear_project_id` | Yes | Run create lifecycle (F1): project page + 6 milestones + repo link + push Brainstorm (AE1) |
| Has `linear_project_id` | — | Inspect state via `includeResources`; push any new stage artifact not yet a Document (F2); report status |

**Stage → Linear mapping:**

| CE stage | Milestone | Artifact Document | "Done" signal |
|---|---|---|---|
| Brainstorm | M1 | `Brainstorm — {project}` | Document pushed |
| Plan | M2 | `Plan — {project}` | Document pushed |
| Work | M3 | — | Owner-set manual % |
| AI Review | M4 | capture (Claude + Codex slots) | Both reviews captured |
| Human Review | M5 | — | Stakeholder UAT signoff |
| CE | M6 | compound links | Ongoing (never closed) |

**Create lifecycle (F1) sequence:**

```
locate latest docs/brainstorms/*-requirements.md
  -> derive name, summary(<=255), brief
  -> prompt owner: priority (0-4), startDate, targetDate
  -> read git remote URL; embed as markdown link in brief
  -> save_project(name, summary, description=brief+repo-link, priority, dates, addTeams=[team_id])
  -> for stage in [Brainstorm..CE]: save_milestone(project, name, description=stub+done-signal)  # capture each returned milestone id
  -> save_document(project, title="Brainstorm — {name}", content=<brainstorm md>)  # capture returned doc id
  -> update M1: save_milestone(id=M1-id, description=synopsis + link to Document + canonical git path)
  -> write .linear-project.yaml (project id/url, milestone ids by stage, doc ids by stage, pushed-at)
```

---

## Implementation Units

### U1. Skill scaffold, config, and invocation contract

**Goal:** Establish the `SKILL.md` skeleton, the flag contract, the repo-local config schema, and Atlas-independent first-run team discovery.

**Requirements:** R8

**Dependencies:** None

**Files:**
- Create: `skills/linear-project/SKILL.md` (frontmatter + `## Invocation` + config schema + discovery step)

**Approach:**
- Frontmatter `name: linear-project`, description covering trigger phrases ("set up a Linear project", "push this to Linear", `/linear-project`) and the RevOps/CE context.
- `## Invocation`: bare (smart default), `--create`, `--push-brainstorm`, `--push-plan`, `--repush [stage]`, `--status`, `--dry-run`.
- Define `.linear-project.yaml` schema: `team_id`, `team_key`, `linear_project_id`, `linear_project_url`, `milestones` (per-stage milestone id), `documents` (per-stage document id + pushed-at), `last_run`. The per-stage milestone and document ids are the authoritative match keys for later pushes/updates (title-prefix is a fallback only — see U4).
- First-run discovery: if no team configured, `list_teams` → numbered prompt → cache. No `.atlas-config.yaml` read anywhere.

**Patterns to follow:** `skills/atlas-linear-sync/SKILL.md` Invocation + discovery shape (Steps 1), minus Atlas coupling.

**Test scenarios:**
- Happy path: fresh repo, no config → discovery prompts for team and writes `.linear-project.yaml`.
- Edge case: config present → discovery skipped, proceeds to dispatch.
- Integration: grep the finished skill for `.atlas-config.yaml` / `atlas` → zero matches (Atlas-independence guard).

**Verification:** SKILL.md parses as a valid skill; invocation table and config schema are complete and self-contained.

---

### U2. Project creation lifecycle (F1)

**Goal:** Specify the post-brainstorm create flow: locate artifact, derive page fields, prompt for priority/dates, create project, attach git link.

**Requirements:** R1, R2, R4

**Dependencies:** U1

**Files:**
- Modify: `skills/linear-project/SKILL.md` (`## Steps` — create lifecycle)

**Approach:**
- Locate latest `docs/brainstorms/*-requirements.md`; if none, stop with the "brainstorm first" message (AE2).
- Derive Name (title), Short Description (`summary`, ≤255), Brief (`description`, from Summary block).
- Prompt owner for Priority (0–4) + Start/End dates via the blocking question tool.
- Read `git remote get-url origin`; fold the repo URL into the Brief as a markdown link (no project-link MCP tool exists).
- `save_project(addTeams=[team_id], description=brief-with-repo-link, …)`; capture id/url to config.

**Patterns to follow:** `atlas-linear-sync` push step (Step 3) for create-then-writeback shape.

**Test scenarios:**
- Covers AE1. Happy path: brainstorm exists → project created with page populated, owner prompted for priority+dates.
- Covers AE2. Edge case: no brainstorm → no project created, owner told to brainstorm first.
- Error path: `save_project` fails → no config writeback, fail loud with recovery hint.
- Edge case: no `git remote` → skip link, warn, continue.

**Verification:** A dry-run prints the exact `save_project` field set and prompts; a live run creates a project whose page matches the brainstorm + prompted inputs.

---

### U3. Six-milestone scaffold + done-signal semantics

**Goal:** Create all six milestones in order with description stubs that encode each stage's distinct "done" signal; define the canonical milestone list shared with the template.

**Requirements:** R3, R9, R10, R11, R12, R13

**Dependencies:** U1, U2

**Files:**
- Modify: `skills/linear-project/SKILL.md` (milestone-scaffold step)
- Create: `skills/linear-project/references/milestones.md` (canonical list + done-signals, single source of truth)

**Approach:**
- Idempotent scaffold: read existing milestones first (`get_project includeMilestones` or `list_milestones`); for each of the six stages, create the milestone only if its name is absent, otherwise leave it. `save_milestone` does not dedupe by name on its own (a second create with the same name makes a second milestone), so the read-then-create guard — not the MCP — is what enforces the six-milestone spine. Capture each milestone id into config.
- Each milestone description stub states its done-signal (Brainstorm/Plan = artifact pushed; Work = manual %; AI Review = both reviews captured; Human Review = UAT signoff; CE = ongoing).
- AI Review stub pre-seeds the two capture slots (Claude, Codex).
- `references/milestones.md` is the canonical definition both the skill and the native template reference (R15 parity).

**Patterns to follow:** consistent ordered-creation loop; `references/` companion-doc pattern from ce-* skills.

**Test scenarios:**
- Covers AE1. Happy path: create → exactly six milestones exist in the correct order.
- Covers AE4. Happy path: AI Review milestone shows two distinct slots (Claude, Codex), not one undifferentiated note.
- Edge case: re-run of scaffold on an existing project does not duplicate milestones (idempotent by name).

**Verification:** `get_project includeMilestones` returns the six milestones in order; each description names its done-signal; AI Review shows both slots.

---

### U4. Artifact push engine + state inspection

**Goal:** Push stage artifacts as project Documents with milestone synopsis/link, detect already-pushed stages, and support idempotent `--repush` and the smart default.

**Requirements:** R5, R6, R7

**Dependencies:** U1, U2, U3

**Files:**
- Modify: `skills/linear-project/SKILL.md` (push engine + smart-default dispatch + `## Errors`)

**Approach:**
- Push: `save_document(project, title="{Stage} — {name}", content=<git md>)`; then update the stage milestone description (`save_milestone` with the config-stored milestone id) with synopsis + Document link + canonical git path; record the returned doc id + pushed-at in config.
- State inspection: the config-stored per-stage document id is the authoritative "is this pushed?" key. `get_project includeResources: true` is the cross-check against Linear; the `{Stage} —` title prefix is a fallback match only when config has no id (e.g. a project created via the native-template path).
- Config↔Linear divergence reconciliation: Linear is authoritative for existence. If a config doc id is missing in Linear (deleted) → recreate the Document and re-cache the new id. If a `{Stage} —` Document exists in Linear but isn't in config (created out-of-band) → adopt its id into config (heal, don't duplicate).
- `--repush [stage]`: update the existing Document by its config-stored id (`save_document` with id) to latest git content. If update-by-id returns not-found (Document was deleted), fall back to recreate + re-cache the new id. Without `--repush`, leave an existing snapshot untouched.
- Smart default: drive the invocation state machine (create vs push-new vs status).
- Post-create change classification: when a project exists and the owner signals the work has changed (or runs a re-push of an artifact whose shape has evolved, not just a typo fix), do not silently re-snapshot — prompt the owner to classify: (a) **post-hoc milestone** → append a new milestone after CE on the existing project; (b) **new v2 project** → run the create lifecycle for a fresh six-milestone project and cross-link it to the v1 project id in config. `--repush` stays scoped to re-snapshotting an unchanged-in-shape artifact and never triggers this prompt.
- `## Errors`: MCP unavailable/OAuth expired → fail loud with re-auth hint; per-stage API error → preserve config, continue, surface in summary.

**Patterns to follow:** `atlas-linear-sync` Steps 3–4 (push + writeback) and Step 7 (summary output); `--dry-run` discipline.

**Test scenarios:**
- Covers AE3. Happy path: plan pushed once → Plan Document exists + milestone linked.
- Covers AE3. Edge case: plan edited in git, `--repush plan` → Document updated to latest; without `--repush` → unchanged.
- Integration: bare run after brainstorm-only state → pushes Brainstorm, leaves later stages empty, reports status.
- Error path: `save_document` fails mid-run → config not corrupted, failure surfaced, other stages unaffected.

**Verification:** Dry-run reports exactly which stages would push; live run produces Documents whose content matches the git files and milestones that link to them.

---

### U5. Native Linear template fallback + parity checklist

**Goal:** Document the manual Linear-UI procedure to hand-create an equivalent project, with a parity checklist tying it to the canonical milestone list.

**Requirements:** R14, R15

**Dependencies:** U3

**Files:**
- Create: `skills/linear-project/references/native-template.md`

**Approach:**
- Step-by-step manual setup in the Linear UI: create project under RevOps, add the six milestones from `references/milestones.md` in order, set page fields, attach repo link.
- Parity checklist: the six milestone names/order + done-signals copied from `references/milestones.md`, with a note that this file is the single source of truth and both paths must match.
- Clarify why this is manual (Linear reusable-template feature not MCP-creatable).

**Patterns to follow:** `references/milestones.md` as shared source of truth (DRY across skill + template).

**Test scenarios:**
- Test expectation: none — documentation unit. Verification is a parity check.

**Verification:** The milestone names/order/done-signals in `native-template.md` match `references/milestones.md` exactly; a reader can hand-build an equivalent project from the doc alone.

---

### U6. README — setup + workflow training docs

**Goal:** Write the adoption README: prerequisites, install steps, first run, and the workflow itself with done-signals and goals.

**Requirements:** R16, R17

**Dependencies:** U1, U2, U3, U4, U5

**Files:**
- Create: `skills/linear-project/README.md`

**Approach:**
- Prereq: Claude Code already installed (state explicitly; bare-laptop install out of scope).
- Setup: (1) install Linear MCP via `claude mcp add --transport http linear-server https://mcp.linear.app/mcp` + complete browser OAuth; (2) install the Compound Engineering skill repo; (3) enable `/linear-project` (copy `skills/linear-project/` into `~/.claude/skills/`); (4) first run — `/linear-project` after a brainstorm, with the team-discovery prompt.
- Workflow section: the six stages, each one's done-signal, when to invoke the skill, and the native-template fallback pointer.
- Lead with the three goals: easy Linear Project adoption, higher-quality CE-driven builds with fewer bugs, removing manual work.

**Patterns to follow:** concise imperative setup prose; link to `references/native-template.md` and `references/milestones.md`.

**Test scenarios:**
- Test expectation: none — documentation unit. Verification is a clean-environment walkthrough.

**Verification:** A teammate with only Claude Code installed can follow the README end-to-end and stand up a correct CE project without help (dogfood against a real teammate or a clean profile).

---

## System-Wide Impact

- **Interaction graph:** Consumes the Linear MCP (`linear-server`) only; produces a repo-local `.linear-project.yaml`. No coupling to Atlas skills or `.atlas-config.yaml`.
- **Error propagation:** MCP unavailable/OAuth expired → fail loud with re-auth hint; per-stage API errors are isolated (preserve config, continue, surface in summary).
- **State lifecycle risks:** When the underlying work changes after create, the skill forces an explicit classification — post-hoc milestone vs new v2 project (see Key Technical Decisions) — rather than silently re-snapshotting. `--repush` is the narrow remedy for re-snapshotting an unchanged-in-shape artifact only. Config/Linear divergence mitigated by `includeResources` cross-check.
- **API surface parity:** Coexists with `atlas-linear-sync` in the same RevOps team; both create projects but of distinct classes — no shared state, no collision.
- **Integration coverage:** End-to-end create + push verified by dogfooding against a real Linear project (this build is the first dogfood, via the native-template path until the skill exists).

---

## Risks & Dependencies

| Risk | Mitigation |
|------|------------|
| Linear MCP OAuth lapses mid-use | Fail loud with the exact `claude mcp add` re-auth command; never silently no-op. |
| Milestone description length limits truncate long synopses | Synopsis is short by design; full content lives in the Document, not the milestone. |
| Teammates lack the RevOps team or correct permissions | First-run discovery lists teams + prompts; README calls out required Linear access. |
| Skill accidentally couples to Atlas | Atlas-independence grep guard in U1 test scenarios; explicit scope boundary. |
| Title-prefix fallback mismatches a renamed/duplicate Document when config has no id | Config-stored ids are the authoritative key (verified update-by-id support); title-prefix is used only when config is empty, and the U4 reconciliation heals untracked Documents into config. |
| A teammate renames the project after creation, breaking the `{Stage} — {project}` title convention | Document matching is by id, not title; the title is cosmetic. Only the config-less fallback path depends on the prefix. |

---

## Documentation / Operational Notes

- README (U6) is the primary adoption artifact; `references/` holds the milestone source-of-truth and native-template procedure.
- After ship, capture a `docs/solutions/` entry (via `/ce-compound`) on the Linear MCP capabilities + artifact-landing decision — currently no Linear learnings exist.
- First real project should be created to dogfood the workflow (manual native-template path now; skill path once built).

---

## Sources & References

- **Origin document:** [docs/brainstorms/2026-06-02-linear-project-ce-workflow-template-requirements.md](docs/brainstorms/2026-06-02-linear-project-ce-workflow-template-requirements.md)
- Related code: `skills/atlas-linear-sync/SKILL.md` (structural pattern; do not inherit Atlas coupling)
- Linear MCP: `linear-server` HTTP transport — `save_project`, `save_milestone`, `save_document`, `get_project(includeResources)`
- Institutional: `docs/solutions/architecture-patterns/atlas-three-layer-personal-workflow-2026-05-21.md`
