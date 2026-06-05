# Custom-Milestone Mode — Discovery, Elicitation, and Doc Generation

The reference for the `mode: custom` path of `/linear-project`. The CE spine (`references/milestones.md`, `references/native-template.md`) does **not** govern custom mode — custom projects have **no fixed milestones, no AI Review / Human Review / CE stages, and no manual-template parity path.** This file carries the inline discovery question core, the forcing-function rule (floor + ceiling), the stopping condition, the adaptive elicitation heuristics, the phase-vs-issue decision grammar, the solution-brainstorming behavior, and the Discovery/Plan doc-generation shape. `SKILL.md` owns the routing gate and the custom-path execution steps; it points here for the conversational substance.

**Why this mode exists.** Much of RevOps' real work is ad hoc, manual ops — list-building, vendor evals, data-matching trials — not product/feature builds. The fixed CE spine is the wrong shape for it. But the behavioral gap the mode closes is *discovery-skipping*: owners jump straight to executing without thinking through what they're solving or what's uncertain. The custom path's whole point is the **forcing function** — you cannot get a Linear project out of an ops idea without first answering "what are you solving, and what's uncertain about it?" Custom milestones just make the structure fit ops work; the forced discovery is the value.

---

## Discovery core (the forcing function)

Run inline, **one question at a time** (mirror the CE brainstorm discipline — never stack questions). Discovery is deliberately **lighter than `/ce-brainstorm`** — a small scope-appropriate core, not a PRD. If it feels as heavy as a full brainstorm, owners route around the skill and the forcing function backfires.

**The four-question core** (the ceiling — discovery asks **at most these four**, not counting milestone elicitation, the priority/dates prompt, or follow-up brainstorming on a specific open decision):

1. **Problem** — what are you actually solving? (the underlying need, not the task list)
2. **Beneficiary** — who is this for / who uses the result?
3. **Uncertainty** — what's uncertain or risky about it?
4. **Open decisions** — what decisions are still open inside this work?

Questions 3 and 4 are the heart of the forcing function; 1 and 2 frame the work. When the owner's opening already answers a dimension clearly, acknowledge it and skip that question — but never skip the floor (below).

### Floor (non-skippable)

**Even when the owner arrives with milestones already pasted, the owner MUST answer at least the uncertainty / open-decision question (3 and/or 4) before a project can be created.** Pasted milestones satisfy *elicitation* (the phases are known) but NOT *discovery* (the thinking). "Clear on arrival" can short-circuit questions 1 and 2 but can never short-circuit the floor. If the owner tries to proceed without it, hold — the project is not created until the floor is met. This is what makes the central bet falsifiable: a paste-structured run that has not surfaced what's uncertain cannot produce a project.

### Ceiling

Discovery is capped at the **four core questions**. This makes "lighter than `/ce-brainstorm`" measurable rather than aspirational — a full brainstorm may run many probes; custom discovery runs at most four plus targeted brainstorming on the open decisions surfaced.

### Stopping condition

Discovery is sufficient when **both** hold:
1. The **floor is satisfied** (uncertainty / open decisions surfaced), and
2. The milestones and their open decisions are clear enough to draft the Discovery + Plan docs.

The floor binds first: clarity on arrival never lets the run skip surfacing uncertainty.

---

## Adaptive elicitation — paste-structured vs fuzzy goal

Detect what the owner brought and branch:

**Paste-structured** (owner pasted milestone bullets — e.g. "Milestone 1: Franchisor / Milestone 2: Clay"):
- Structure the bullets into the ordered milestone list, **in the owner's order** (do not reorder).
- Confirm the structure back to the owner.
- Still run the discovery **floor** against the pasted work, then **brainstorm each open decision** embedded in the bullets (see below). Pasting phases does not skip discovery.

**Fuzzy goal** (owner brought only a goal, no phases):
- Interview to draw the phases out — ask what the major steps or stages are, in what order, what each produces.
- Derive an ordered milestone list from the answers and confirm it.
- Run the discovery core as normal.

Either way the milestones are **the owner's** — no fixed spine, no imposed CE review/CE stages, no AI Review.

---

## Phase-vs-issue decision grammar (co-design the structure, don't impose it)

Linear computes a phase's progress from the **issues** completed under it, so a custom phase with no issues can never read anything but 0%. Elicitation therefore produces a **phase→issue tree**, not just a milestone list. Custom mode does not impose a fixed one-tracker-per-phase shape — the owner co-designs the breakdown with the skill as a thinking partner.

**Distinguishing rule (give this to the owner verbatim when it helps):** "A *phase* (milestone) is a span of the project that has a meaningful done-state you'd report on — it groups work. An *issue* is one discrete piece of work inside a phase that one person could pick up and close."

**Elicitation sequence — one question per turn (mirror the discovery discipline):**
1. **Phases:** "What are the major phases this project moves through, start to finish?" → these become the ordered milestones, in the owner's order.
2. **Issues, per phase in turn:** "What discrete pieces of work, if completed, would mean this phase is done?" → these become that phase's `issues` list.
3. **Confirm the full phase→issue tree** back to the owner before any creation (parity with the milestone-list confirmation).

**Ambiguity resolution (never silently classify).** When an owner names something that could be either a phase or an issue (e.g. "GTM rollout"), ask one disambiguating question — "Is that a span with multiple pieces of work under it (a phase), or one thing someone closes (an issue)?" — and route by the answer. Do not guess.

**Stopping criterion.** Elicitation of the tree ends when **every named phase has either ≥1 issue or an explicit owner "no discrete work for this one"** (an empty phase is allowed — it creates the milestone with no tracker and reads 0% until the owner adds work). This is in addition to the discovery floor, which still binds first.

**Custom issues are owner-closed.** Custom mode has no skill-performed done-signal, so the skill creates every co-designed issue **open** and never auto-completes it — the owner closes each as the real work finishes, which is what advances the phase. All custom issues carry one shared `linear-project:custom` label; the **config-stored issue id is the sole reconcile key** (the shared label is not unique per issue), so re-runs adopt prior issues by id and never duplicate. SKILL.md Step C.7 owns the creation mechanics.

---

## Solution brainstorming (be a thinking partner, not a transcriber)

For open decisions embedded in the work, **offer creative options** — don't just record the question. The point is to help the owner think, not to file their uncertainty verbatim.

Examples from the Franchise Lead List (below): for "verify existing franchisees vs find net-new," surface the trade-offs of each and a possible both/sequenced approach; for "how to match existing customers already in the DB," propose concrete match strategies (domain, brand name, address normalization, fuzzy match with a review queue) rather than leaving "how to match" as an open TODO. One decision at a time, same one-question discipline.

---

## Doc generation — Discovery + Plan

The custom path generates two plain-language docs from the inline conversation, writes them to **local git markdown first** (git is canonical for content; Linear is a visibility snapshot), then pushes each as a **single project-level Linear Document** (no summary+full split — custom docs are born legible).

**Filename globs (kept separable from CE artifacts — load-bearing):**
- Discovery → `docs/brainstorms/<slug>-discovery.md` (disjoint from CE's `*-requirements.md` by suffix)
- Plan → `docs/plans/<slug>-ops-plan.md` (**not** disjoint from CE's `*-plan.md` by suffix — see below)

The `-discovery` suffix is genuinely disjoint: CE's `*-requirements.md` glob can never match it. The `-ops-plan.md` suffix is **not** disjoint from the bare `*-plan.md` CE glob — `<slug>-ops-plan.md` ends in `-plan.md` and would match. Separability is therefore enforced on the **CE side**: the SKILL.md Step 5 CE plan locator globs `docs/plans/*-plan.md` **excluding `*-ops-plan.md`**. That exclusion is the load-bearing property in the plan direction: a CE run cannot glob a custom ops plan, an external `/ce-plan` or `/ce-work` scan that respects the same exclusion cannot ingest an ops plan as a build plan, and two custom projects in one repo stay separable by slug. The human-readable `<slug>` is the owner's project name, kebab-cased.

**Discovery doc shape** (plain language — for readers who don't live in the terminal):
- **Problem** — what's being solved (from question 1).
- **Beneficiary** — who it's for (from question 2).
- **Uncertainties** — what's uncertain/risky (from question 3, the floor).
- **Open decisions + options** — each embedded decision (question 4) with the brainstormed options, not just the question.

**Plan doc shape** (plain language):
- **Phases** — the ordered user-defined milestones.
- **Approach + work per phase** — what each phase does and produces, in the owner's order, and the discrete issues under it (the co-designed phase→issue tree) that, completed, mean the phase is done.

Both docs are deliberately short — they are born from a lightweight conversation, not a heavyweight artifact. No implementation jargon, no code, no file-layout detail.

---

## Worked example — Franchise Lead List

An owner arrives with pasted bullets:

> Milestone 1: Franchisor
> Milestone 2: Clay

**Elicitation (paste-structured):** structure into the ordered list `[{name: "Franchisor"}, {name: "Clay"}]`, in the owner's order; confirm. Then elicit the **issues under each phase** (the phase→issue tree): e.g. Franchisor → "pull franchisor master list", "verify each franchisor is active"; Clay → "build the Clay enrichment table", "QA the enriched output". Confirm the full tree before creation.

**Discovery floor (non-skippable, even though milestones are clear on arrival):** surface what's uncertain and the open decisions. Two embedded decisions emerge:
1. **"Verify existing franchisees vs find net-new"** — brainstorm: verifying existing reuses known accounts but misses growth; net-new expands the list but is unqualified; a sequenced approach (verify first, then net-new) may be best. Offer these, let the owner choose.
2. **"How to match existing customers already in the DB"** — brainstorm concrete match strategies (brand/domain match, address normalization, fuzzy match with a human review queue) rather than leaving "how to match" open.

**Docs generated:**
- `docs/brainstorms/franchise-lead-list-discovery.md` — problem (build a qualified franchise lead list), beneficiary (the AM team working franchise accounts), uncertainties, and the two open decisions **with** their brainstormed options.
- `docs/plans/franchise-lead-list-ops-plan.md` — the two milestones (Franchisor, Clay) with the approach for each phase.

**Push:** a project with two user-defined milestones (Franchisor, Clay) as pure execution phases — **no artifact attached to them, no synopsis link** — each carrying its co-designed **open tracker issues** (owner-closed, `linear-project:custom` label) so the phase progress is movable, plus the Discovery and Plan docs as two single project-level Documents.

This is the target shape: pasted rough milestones → execution-phase milestones, each backed by the discrete issues that drive its progress + a Discovery doc capturing the thinking + a Plan doc, with the open decisions brainstormed, not just listed.
