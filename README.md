# /linear-project

Turn a completed Compound Engineering brainstorm into a fully-formed Linear project — the RevOps team's standard, repeatable way to run a build in Linear.

## Why this exists

1. **Easy Linear Project adoption** — every CE project gets the identical six-milestone spine, so status is legible at a glance across projects and to stakeholders who don't live in the terminal.
2. **Higher-quality builds with fewer bugs** — the project structure walks you through the Compound Engineering workflow (Brainstorm → Plan → Work → AI Review → Human Review → CE) instead of improvising.
3. **Less manual setup** — the skill auto-scaffolds the project, the six milestones, and pushes your Brainstorm/Plan markdown into Linear.

**What it does NOT automate (honest scope for v1):** Work completeness % is owner-set by hand. AI Review captures human-run Claude + Codex reviews (the skill does not run them). Human Review is stakeholder UAT signoff. CE is fed manually post-launch. The skill removes the *setup* toil; the *judgment* steps stay human.

## Prerequisites

- **Claude Code is already installed.** This README does not cover installing Claude Code itself.
- A Linear account with access to the **RevOps** team (or whichever team will hold your CE projects).

<!-- BEGIN UAT-SETUP-REVIEW — temporary v1 dogfood block. Remove this whole section before resharing the README more widely. -->

## 📋 UAT setup review (v1 dogfood — Lee & Justin)

**You two are the first people running this setup other than me.** The goal of this pass is not just to get you up and running — it's to catch every hiccup in *these instructions* so the next person who gets this README has a clean run. Treat anything that confuses you, breaks, or makes you guess as a bug in the doc, not a failure on your part.

**As you go through "Setup (one-time)" below, please note:**

- **Any step that was unclear** — wording you had to re-read, a term you didn't know, a choice you weren't sure how to make.
- **Anything that errored or didn't match the doc** — exact command, exact error text, and what you expected vs. what happened.
- **Anything missing** — a step you had to figure out yourself that isn't written down (e.g. a permission you had to request, a tool you had to install first).
- **How long it took** and where you got stuck longest.
- **The OAuth / first-run moments specifically** — the Linear MCP browser auth (Step 1) and the team-discovery prompt (Step 4) are the most likely friction points.

**Where to send feedback:** DM Rich directly, or drop notes in our RevOps Slack channel. Raw and messy is fine — a screenshot of an error beats a polished writeup. Even "everything worked, no notes" is useful signal.

**Quick log template (copy/paste into your feedback):**

```
Step 1 (Linear MCP + OAuth):  ✅ / ⚠️ / ❌  — notes:
Step 2 (install CE skill repo): ✅ / ⚠️ / ❌  — notes:
Step 3 (enable /linear-project): ✅ / ⚠️ / ❌  — notes:
Step 4 (first run + team pick):  ✅ / ⚠️ / ❌  — notes:
Total time:
Biggest sticking point:
```

*This block is here only for the v1 UAT pass. Once Lee & Justin's feedback is folded in, delete everything between the UAT-SETUP-REVIEW markers before resharing.*

<!-- END UAT-SETUP-REVIEW -->

## Setup (one-time)

### 1. Install the Linear MCP and complete OAuth

```bash
claude mcp add --transport http linear-server https://mcp.linear.app/mcp
```

The first time the MCP connects, a browser OAuth flow opens — authorize it. If you later see auth errors, re-run the command above and re-authenticate.

### 2. Install the Compound Engineering skill repo

`/linear-project` ships alongside the Compound Engineering skills. Install/enable the CE plugin per its own setup, so the `ce-*` skills (`/ce-brainstorm`, `/ce-plan`, `/ce-work`, `/ce-code-review`, `/ce-compound`) are available.

### 3. Enable `/linear-project`

Copy the skill into your Claude Code skills directory:

```bash
cp -R skills/linear-project ~/.claude/skills/
```

Restart Claude Code so it picks up the new skill (and the MCP loads at startup).

### 4. First run

From inside a repo that has a CE brainstorm (`docs/brainstorms/*-requirements.md`):

```
/linear-project
```

On the **first run** the skill asks which Linear team should hold your CE projects (pick RevOps) and caches the choice in a repo-local `.linear-project.yaml`. It then creates the project, scaffolds the six milestones, and pushes your brainstorm. That's it — you're set up.

## The workflow

The Linear project mirrors the six Compound Engineering stages, in order. Each stage has a distinct "done" signal — see [`references/milestones.md`](references/milestones.md) for the canonical list.

| Stage | CE step | When you invoke `/linear-project` | "Done" means |
|-------|---------|-----------------------------------|---------------|
| **Brainstorm** | `/ce-brainstorm` | After the brainstorm — run `/linear-project` to create the project + push the brainstorm. | A plain-language summary Document (primary) plus the full brainstorm markdown Document are in the milestone. |
| **Plan** | `/ce-plan` | After planning — run `/linear-project` (or `--push-plan`) to push the plan. | A plain-language summary Document (primary) plus the full plan markdown Document are in the milestone. |
| **Work** | `/ce-work` | — (set the % in Linear yourself) | Owner-set completeness hits 100%; repo linked. |
| **AI Review** | `/ce-code-review` + Codex | — (capture both reviews in the milestone) | Both the Claude slot and Codex slot are filled. |
| **Human Review** | stakeholders | — (record signoff in Linear) | A stakeholder records UAT acceptance. |
| **CE** | `/ce-compound` | — (links accrue over time) | Never closed — fed post-launch and per bug. |

### Two Documents per stage — summary + full

Each artifact-bearing stage (Brainstorm, Plan) pushes **two Linear Documents**: a **plain-language summary** as the primary, reader-facing artifact, plus the **full markdown** it links to for technical depth. The milestone synopsis points at the summary. This keeps Linear legible to teammates and stakeholders who don't live in the terminal (the skill's adoption goal) without losing the full detail. The summary is generated from the full artifact and **regenerated whenever the full Document changes**, so it never drifts.

### When to invoke the skill

- **After Brainstorm:** `/linear-project` — creates the project and pushes the brainstorm.
- **After Plan:** `/linear-project` — pushes the plan into the Plan milestone.
- **Fixed a typo in an artifact already pushed:** `/linear-project --repush plan` — re-snapshots the same-shape artifact.
- **Check state:** `/linear-project --status` — read-only stage report.
- **Preview without writing:** add `--dry-run` to any invocation.

### When the work changes shape

If the work evolves *after* the project exists — new scope, a materially different plan, a follow-on effort — the skill does **not** silently re-snapshot. It asks you to classify the change:

- **Post-hoc milestone** — an incremental addition; a new milestone is appended after CE on the same project.
- **New v2 project** — a significant evolution; a fresh six-milestone project is created and linked back to the v1.

This keeps Linear honest as the source of truth instead of letting a milestone quietly drift from git. (`--repush` is only for unchanged-in-shape re-snapshots and never triggers this prompt.)

## Working across machines / teammates

`.linear-project.yaml` is **local to your clone** (gitignored — it holds your team and project ids and is never committed to the shared skill). So a teammate on a fresh clone has no project id cached. To avoid duplicate projects:

- **The skill adopts, it doesn't duplicate.** Before creating, it queries Linear for an existing project for this build (matched by a stable build key embedded in the project Brief, falling back to repo URL, then name). If it finds one, it shows you the project's owner/team and offers to **adopt** it — writing the existing ids into your local config — instead of creating a second project.
- **Point a fresh clone at an existing project:** just run `/linear-project` from the clone. When the adoption prompt appears, confirm to adopt the existing project (`<your-project-name>`). The skill caches its ids locally and you're synced.
- **Renames are safe.** Renaming the project in Linear does not defeat adoption — the build key, not the name, is the primary match.
- **Known residual — simultaneous first runs can race.** Because the check-then-create is not atomic, two teammates running the skill against the same brainstorm *at the same time* before either has created the project can both create one. The skill detects this right after creating (it re-queries and warns), but cannot prevent it. **Recommendation: let one owner create the project first**, then teammates adopt. If a duplicate slips through, archive one project in Linear and point the survivors' configs at the keeper.

(All examples here use placeholders like `<your-project-name>` and `https://github.com/<org>/<repo>` — substitute your own.)

## Manual / custom projects

For a project too unusual for the standard scaffold, hand-build it in the Linear UI following [`references/native-template.md`](references/native-template.md). It encodes the same six milestones and a parity checklist, and a hand-built project is still compatible with the skill afterward.

## Troubleshooting

- **"No brainstorm found"** — run `/ce-brainstorm` first; the skill creates a project only after a brainstorm exists.
- **Linear auth errors** — re-run the `claude mcp add` command in step 1 and re-authenticate, then retry.
- **Wrong team cached** — edit `team_id`/`team_key` in `.linear-project.yaml`, or delete the file to re-trigger team discovery.
