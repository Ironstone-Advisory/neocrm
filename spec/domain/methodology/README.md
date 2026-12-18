# Sales methodology packs

**Status:** Proposed (2026-10-25; roster extended 2026-12-17). Planned implementation; no evidence yet. Governing requirement: FR-METHOD-001 in [proposed requirements](../../requirements/proposed-2026-10-25.md).

NeoCRM is sales-methodology independent. The base workflows, objects, authority and stops are the same whether a team sells with MEDDPICC, Challenger or nothing written down at all. A methodology arrives as a **pack**: versioned data that extends attributes. It never changes the workflow.

The test is simple. Turn every pack off and every workflow still runs, with the same steps, in the same order, under the same authority. Turn one on and the results get richer vocabulary, sharper questions and better-targeted gaps.

## What a pack may extend

| Extension point | Canonical object | Example |
| --- | --- | --- |
| Qualification dimensions, criteria and evidence rules | OBJ-093 QualificationDefinition | MEDDPICC's eight dimensions |
| Scoring rubrics, with intended and prohibited uses | OBJ-095 ScoreDefinition | JOLT indecision signals |
| Reusable plays and steps inside a Plan | OBJ-100 PlaybookDefinition | Challenger commercial-teaching play |
| Attribute sets on Relationship, Opportunity or Plan, recorded as expiring Insights | OBJ-070 Insight | Crossing the Chasm adopter segment |
| Buying-group role vocabulary, as Role projections with evidence | Party / Role / Relationship (D21) | Challenger "Mobilizer" |
| Account plan sections | OBJ-031 Plan (FR-ACCOUNTPLAN-001) | LAMP account strategy and political map |
| Coaching rubrics, opt-in only | OBJ-126 Competency (FR-EDU-001) | Trusted Advisor trust-equation reflection |
| Labels and prompts in results | Presentation only | "Economic buyer" instead of "budget authority" |

## What a pack must not do

- Add, remove, reorder or skip workflow steps.
- Change result mode, write intent, authority, budgets, policy gates or stop conditions.
- Introduce new canonical objects or vendor schemas.
- Turn a pack attribute into a permanent Party fact. Pack outputs are Insights with evidence, counter-evidence, expiry and permitted use (FR-QUALIFY-001).
- Score a person's character, trustworthiness or personality, customer or employee. Person-level coaching attributes stay opt-in, visible and appealable (SAFE-SURVEIL-001).

When two active packs disagree, both readings are shown with their evidence. NeoCRM does not average methodologies.

## Pack roster

| Pack | Source | Extends | Status |
| --- | --- | --- | --- |
| [MEDDPICC](meddpicc.md) | Dunkel and Napoli, PTC, 1990s; Paper process and Competition added later | QualificationDefinition | Proposed reference instance (QD-001) |
| [MEDDIC](meddic.md) | Dunkel and Napoli, PTC, 1990s | QualificationDefinition; the six original dimensions, same definitions as QD-001 | Proposed pack (QD-002) |
| [SPICED](spiced.md) | Winning by Design | QualificationDefinition: situation, pain, impact, critical event, decision; its owner positions it across the customer journey | Proposed pack (QD-003) |
| [The Challenger Sale](challenger.md) | Dixon and Adamson, 2011; *The Challenger Customer*, 2015 | Buying-group roles (Mobilizer, Talker, Blocker) with evidence; reframe Insights; insight-led conversation play | Proposed pack (CH-001) |
| [The JOLT Effect](jolt.md) | Dixon and McKenna, 2022 | Opportunity indecision band and signals; JOLT play | Proposed pack (JL-001) |
| [LAMP (Large Account Management Process)](lamp.md) | Miller and Heiman; now Korn Ferry | Account plan sections: field of play, situation, buy-sell hierarchy, charter, investments, single sales objectives; strategic players | Proposed pack (LA-001); layering open (OD-METHOD-001) |
| Crossing the Chasm | Geoffrey Moore, 1991 | Account and Relationship Insights: adopter segment, beachhead fit, whole-product gaps; feeds marketing intent and campaign workflows | Planned stub |
| Consultative Selling | Mack Hanan, 1970 | CustomerNeed and ValueHypothesis: quantified customer profit-improvement case | Planned stub |
| The Trusted Advisor | Maister, Green and Galford, 2000 | Opt-in seller self-reflection rubric on the trust equation; relationship-history prompts. Never a score of the customer's trust | Planned stub |

Stubs become packs one at a time, each with a definition file shaped like [meddpicc.md](meddpicc.md): purpose, dimensions or attributes, evidence rules, states, expiry, permitted and prohibited use, source and credit, traceability.

**IDs.** A pack that only extends a QualificationDefinition keeps a QD number. A pack that extends several points gets a pack ID (CH, JL, LA) with one suffix per extension instance, so `JL-001.S` is the JOLT ScoreDefinition and `JL-001.P` its play.

**Names and credit.** Methodology names belong to their owners, some as registered marks. Each pack credits its source, describes the method in NeoCRM's own words and copies no published text or worksheet. NeoCRM is not affiliated with or endorsed by any methodology owner.

## How the packs fit together (proposed reading)

The packs do different jobs, so a team can run more than one without conflict:

- **Qualify the deal:** MEDDIC, MEDDPICC or SPICED. A team would normally pick one per opportunity; running two is allowed, and their readings are shown side by side.
- **Work the buying group and the conversation:** Challenger roles and play.
- **Unstick a stalled decision:** JOLT signal and play.
- **Plan the account:** LAMP.

Where two active packs read the same evidence differently (for example a MEDDPICC Champion and a Challenger Talker on the same person), both readings are shown with their evidence, per FR-METHOD-001.

## Open decisions

These are recorded here and in the pull request that introduced them. Nothing below is settled until the product owner records a decision.

- **OD-METHOD-001: is LAMP a layer or a peer?** Option A: LAMP is the account layer, and deal-level assessments under MEDDIC, MEDDPICC or SPICED roll up into it through single sales objectives (a rollup view, no new steps). Option B: LAMP is a peer pack like the others, and the link to opportunities is a reference only. Both fit FR-METHOD-001. Option A gives account reviews one view of every deal's evidence, but needs a rollup view and a rule for showing deals qualified under different packs side by side. Option B is simpler and keeps packs fully independent, but an account plan then shows its deals as links, not as rolled-up evidence. The LAMP pack is written to work under either.

## Decided

- **OD-METHOD-002: MEDDPIC or MEDDPICC. Decided 2026-12-18: MEDDPICC.** The product owner's note listed "MEDDIC and MEDDPIC"; the product owner confirmed MEDDPICC was meant. MEDDPICC (QD-001, with Competition) stays the first-class reference pack, alongside MEDDIC (QD-002). MEDDPIC remains possible as QD-001 with Competition switched off, as a team configuration, not a pack of its own.

## Evidence plan

EXP-018 tests qualification packs (start with MEDDPICC, then compare a no-pack baseline). EXP-019 tests plays and account plan sections. EXP-023 tests coaching rubrics under its surveillance hard stop. A pack is not "supported" until its own fixture has run.
