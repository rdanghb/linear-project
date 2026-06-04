---
date: 2026-06-04
topic: linear-project-custom-milestone-mode
---

# /linear-project — Custom-Milestone Mode for Ad Hoc Ops Projects

## Summary

Extend the existing `/linear-project` skill with a second path for ad hoc operations projects that don't fit the fixed six-milestone Compound Engineering (CE) spine. On a new project, the skill first asks which kind of project this is: a standard **CE build** (the current fixed Brainstorm → Plan → Work → AI Review → Human Review → CE spine) or a **custom-milestone ops project** (user-defined milestones, e.g. Justin's Franchise Lead List). The custom path bakes a short discovery + solution-brainstorming conversation directly into the skill — its core purpose is to force the discovery step that RevOps teammates currently skip — then captures that thinking as project-level Discovery and Plan documents and pushes the user's own milestones into Linear as pure execution-tracking phases. One skill, no rename.

---

## Problem Frame

The `/linear-project` skill (shipped and dogfooded) creates the identical six-milestone CE structure every time. That fits product/feature builds but not the ad hoc, manual-task ops work that fills much of RevOps' actual workload — list-building, vendor evaluations, data-matching trials. For that work the fixed spine is the wrong shape: there's no "AI Review" or "code review," and the real phases are domain milestones like "Franchisor" and "Clay," not CE stages.

The deeper problem is behavioral, not structural. Lee and Justin jump straight to Plan mode and start solving immediately, without a discovery step — they don't think through the problem before attacking it. The current skill assumes a completed `/ce-brainstorm` already exists, so it does nothing to close that gap; it just pushes whatever thinking already happened (often none). A custom-milestone path is only worth building if it carries the forcing function with it: you should not be able to get a Linear project out of an ops idea without first answering "what are you actually solving, and what's uncertain about it?" That discovery-forcing is the CE grounding for ops work — not imposing CE's review milestones.

---

## Actors

- A1. Project owner: a RevOps teammate (e.g. Justin, Lee, Rich) who has an ad hoc ops project and runs `/linear-project` to think it through and stand it up in Linear.
- A2. `/linear-project` skill: asks the project-kind question, runs the inline discovery + solution-brainstorming conversation on the custom path, drafts Discovery + Plan docs, and pushes the project, documents, and user-defined milestones to Linear.
- A3. Linear (RevOps team): system of record for project state and milestone progress; legible to non-terminal stakeholders.
- A4. Stakeholders / collaborators named in the work (e.g. Roi, Frandata, AM team) — referenced inside the discovery and milestones but not skill operators.

---

## Key Flows

- F1. Project-kind routing (new entry point)
  - **Trigger:** Owner runs `/linear-project` on a project with no cached config (a fresh project).
  - **Actors:** A1, A2
  - **Steps:** Skill asks: "Standard CE build (fixed six milestones) or a custom-milestone ops project?" → routes to the existing CE flow or the new custom flow → records the chosen mode in `.linear-project.yaml`.
  - **Outcome:** Existing CE behavior is unchanged for the CE answer; the custom answer enters F2.
  - **Covered by:** R1, R2

- F2. Inline discovery + solution brainstorming (the forcing function)
  - **Trigger:** Owner picks the custom-milestone path.
  - **Actors:** A1, A2
  - **Steps:** Skill detects what the owner brought — rough structured milestones/tasks (like the Franchise bullets) or only a fuzzy goal. It runs a short, scope-appropriate discovery: what are you solving, who's it for, what's uncertain, what decisions are open. For embedded decisions ("verify existing franchisees vs find net-new," "how to match existing customers already in the DB") it brainstorms creative options rather than just recording the question. One question at a time.
  - **Outcome:** The owner has actually thought through the problem; the open decisions are surfaced and explored. The skill has enough to draft a Discovery doc and a Plan doc.
  - **Covered by:** R3, R4, R5

- F3. Milestone elicitation (adaptive)
  - **Trigger:** Discovery is sufficient; the skill needs the project's phases.
  - **Actors:** A1, A2
  - **Steps:** If the owner pasted structured milestones, the skill structures those into Linear milestones (in the owner's order) and confirms. If the owner brought only a goal, the skill interviews to draw the phases out. Either way the milestones are the owner's — no fixed spine, no imposed review/CE stages.
  - **Outcome:** An ordered set of user-defined milestones ready to create in Linear.
  - **Covered by:** R6, R7

- F4. Push to Linear (project-level docs + execution milestones)
  - **Trigger:** Discovery, plan, and milestones are agreed.
  - **Actors:** A2, A3
  - **Steps:** Skill creates the project under the RevOps team, populates the page (name, summary, brief, repo/source link if any, priority + dates prompted), pushes the Discovery and Plan as **project-level Documents**, and creates the user-defined milestones as pure execution-tracking phases.
  - **Outcome:** A complete, owner-shaped Linear project: two project documents holding the thinking, custom milestones tracking the doing. Git/source remains canonical for any artifacts.
  - **Covered by:** R8, R9, R10

---

## Requirements

**Routing & mode**
- R1. On a fresh project, the skill asks a single project-kind question (CE build vs custom-milestone ops project) before any other work.
- R2. The chosen mode is recorded in `.linear-project.yaml` so re-runs and `--status` know which path the project uses. The CE path's behavior, config shape, and existing milestones are unchanged.

**Inline discovery (forcing function)**
- R3. The custom path runs discovery *inside the skill*; it does not require or assume a prior `/ce-brainstorm` or `/ce-plan` run. A Linear project cannot be produced on the custom path without the owner answering the discovery questions.
- R4. Discovery is right-sized and one-question-at-a-time: problem, beneficiary, what's uncertain, open decisions. It is lightweight relative to full `/ce-brainstorm` — enough to force real thinking, not a heavyweight PRD.
- R5. For open decisions embedded in the owner's input, the skill brainstorms creative options (acts as a thinking partner), not just a transcriber of the question.

**Milestone elicitation**
- R6. The skill accepts both shapes: structured milestone bullets pasted by the owner (structure them into Linear milestones, preserving the owner's order) OR a fuzzy goal (interview to derive the phases).
- R7. Milestones are fully user-defined. The custom path imposes no fixed spine and no CE review/CE-stage milestones.

**Push to Linear**
- R8. On create, the skill populates the project page (name, summary, brief, priority, dates) the same way the CE path does; priority/dates are prompted from the owner.
- R9. The Discovery and Plan are pushed as **project-level Documents** attached to the project, not to any milestone.
- R10. User-defined milestones are created as execution-tracking phases (no artifact pushed into them by default).

---

## Scope Boundaries

**In scope (v1 of this feature)**
- The project-kind routing question and the custom-milestone path on the existing `/linear-project` skill.
- Inline lightweight discovery + solution brainstorming as the forcing function.
- Adaptive milestone elicitation (paste-structured or interview-from-goal).
- Project-level Discovery + Plan documents and user-defined execution milestones.

**Deferred for later**
- The two-Document (plain-language summary + full markdown) treatment for custom-path docs — the CE path uses it because it ingests large pre-written artifacts; custom-path docs are born short from the inline conversation, so whether they need the summary/full split is a planning-time call, not assumed here.
- Per-milestone discovery/brainstorm (explicitly rejected in favor of project-level docs).
- Re-running discovery / change-classification flows specific to the custom path beyond what the CE path already does.

**Outside this skill's identity**
- No rename of `/linear-project` (the originally-floated `/linear-project-ce` + `/linear-project-new` split is dropped — one skill, branched by the project-kind question).
- Zero Atlas coupling — no `.atlas-config.yaml`, no vault paths. The skill stays standalone.
- The custom path does not impose CE's review/accountability milestones; "CE grounding" here means forced discovery, not the six-stage spine.

---

## Success Criteria

- SC1. A RevOps teammate can run `/linear-project` on an ad hoc ops idea and cannot reach a created Linear project without first going through discovery.
- SC2. Justin's Franchise Lead List (pasted as rough Milestone 1: Franchisor / Milestone 2: Clay bullets) produces a Linear project with those milestones as execution phases, a project-level Discovery doc capturing the thinking, and a Plan doc — with the open decisions ("verify existing vs net-new," "match existing customers in DB") brainstormed, not just listed.
- SC3. The existing CE path is byte-for-byte unchanged for anyone who answers "CE build."
- SC4. The mode is legible from config and `--status` so re-runs behave correctly per path.

---

## Dependencies / Assumptions

- Builds on the shipped, hardened `/linear-project` skill (SKILL.md + references) and its Linear MCP integration. Assumes the v1.1 hardening (read-then-reconcile discipline, idempotent push) is the foundation the custom path extends.
- Assumes Linear supports project-level Documents distinct from milestone-attached Documents (the CE path already pushes Documents; this attaches them at project scope).
- Assumes the inline discovery can be lightweight enough that teammates who currently skip discovery will tolerate it — if it feels as heavy as full `/ce-brainstorm`, the forcing function backfires (they'll route around the skill). Right-sizing R4 is the key risk.

---

## Outstanding Questions

_Resolved in this brainstorm:_ solution shape (one branched skill, no rename), elicitation model (accept both), artifact home (project-level docs), discovery flow (inline lightweight).

_Deferred to planning:_
- Whether custom-path Discovery/Plan docs use the summary+full two-Document treatment or a single Document each.
- Exact discovery question set and stopping condition (how the skill decides discovery is "enough" for an ops project).
- How the project-kind question and chosen mode are represented in `.linear-project.yaml` alongside the existing CE schema.
