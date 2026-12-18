# The Challenger Sale methodology pack (CH-001)

**Status:** Proposed methodology pack (2026-12-17). Planned implementation; no evidence yet.

**Version:** 0.1.0 · **Owner:** Rob Tyrie, Ironstone Advisory · **Effective interval:** from acceptance until superseded

Challenger is not a qualification checklist. Its claim is that customers value a seller who teaches them something new about their own business, tailors it to each stakeholder, and keeps the conversation moving. The follow-up research added a view of the buying group: who actually moves a decision and who only talks. This pack carries both ideas into NeoCRM as data, under the rules of [methodology packs](README.md). It changes no workflow step.

## Purpose

Help a seller (1) find the people in a buying group who can drive change, with evidence, and (2) prepare an insight-led conversation that reframes the customer's problem using sourced facts. It is a preparation aid, not a script, and not a judgment of anyone's character.

## Extension instances

| ID | Extension point | What it adds |
| --- | --- | --- |
| CH-001.R | Buying-group Role vocabulary (D21) | Mobilizer, Talker, Blocker, as expiring Role projections with evidence |
| CH-001.I | Insight attribute set (OBJ-070) on Opportunity or Plan | Reframe hypothesis, status-quo cost, tailoring notes per role |
| CH-001.P | PlaybookDefinition (OBJ-100) | Insight-led conversation play |
| CH-001.L | Labels | "Mobilizer" in place of "advocate"; "reframe" in place of "insight" in results |

## Buying-group roles (CH-001.R)

| Role | Meaning in this pack | Evidence that counts |
| --- | --- | --- |
| Mobilizer | Someone who moves their organisation toward a decision | Observed actions: convened colleagues, pushed an agenda internally, challenged the status quo in writing, asked for material to take to others |
| Talker | Someone who shares information readily but has not been seen moving a decision | Shares information; no observed action that moved others |
| Blocker | Someone working to stop or stall the change | Stated opposition, or observed actions that delayed or narrowed the effort |
| Unassessed | Default for everyone | Nothing yet |

Rules:

- A role is a per-opportunity Role projection with evidence, date and expiry (60 days by default, a NeoCRM choice a tenant may change, or sooner on a material new conversation). It is never a Party fact and never follows a person to another deal.
- Roles describe **observed behaviour in this buying effort**, not personality. Seller impressions alone keep a person at Unassessed, with the impression noted as the seller's view.
- The customer-facing view never shows these labels.

### Deliberately left out

- **The seven customer profiles** from *The Challenger Customer* (Go-Getter, Teacher, Skeptic, Guide, Friend, Climber, Blocker). Several read as judgments of motive or character ("Climber", "Friend"), and assigning them to named customers would breach the pack rule against scoring a person's character (SAFE-SURVEIL-001, SAFE-SCORE-001). The three groupings above carry the useful signal.
- **The five seller profiles** from *The Challenger Sale* (Hard Worker, Challenger, Relationship Builder, Lone Wolf, Reactive Problem Solver). Classifying sellers is employee profiling. A seller may use the ideas for private self-reflection; NeoCRM stores no seller-profile labels.

## Insight attributes (CH-001.I)

| Attribute | What it holds | Evidence rule |
| --- | --- | --- |
| Reframe hypothesis | A one-paragraph statement of what the customer may be missing about their own problem | Every factual claim cites a source. Unsourced claims are marked as hypothesis and cannot be used in customer-facing drafts until checked (WF-MKT-005 claims review) |
| Status-quo cost | What staying put costs the customer | Built from the customer's own figures where possible; industry figures carry source and date |
| Tailoring notes | What each role in the buying group cares about | Only from what that person said or wrote; no inferred motives |

## Insight-led conversation play (CH-001.P)

A reusable plan pattern, used as steps inside a Plan (WF-SAL-010) or as call preparation (WF-SAL-001). Challenger describes its insight-led pitch as a six-step sequence that leads with a reframe and holds the product back until the end. This play follows that shape in NeoCRM's own words; the step names are NeoCRM's, not Challenger's:

1. **Open on what they told us.** Restate the customer's view of their situation in their words, so they recognise it.
2. **Offer the reframe.** Present the reframe hypothesis: a different way to see the problem.
3. **Show the cost of staying put.** Use the status-quo cost, with every number sourced.
4. **Connect it to people.** Use only consequences the customer has named for their own team. No invented fear.
5. **Describe a better way.** The approach, before any product.
6. **Only then, our offer.** How we help, and what the customer would need to believe.

Guardrails:

- The play produces drafts and talking points. Sending anything goes through WF-SAL-008 consent and contact checks.
- "Take control" in Challenger includes holding firm in commercial negotiation. Pricing, discounts and terms stay external human decisions (D06); this pack drafts no commercial positions.
- Fear-based pressure that the customer did not ground in their own facts is out of bounds (SAFE-SCORE-001).

## Permitted and prohibited use

- **Permitted:** buying-group mapping, call and meeting preparation, account plans, coaching conversations the seller has opted into.
- **Prohibited:** labelling customers by personality or motive; profiling or ranking sellers; performance or compensation decisions (SAFE-SURVEIL-001); unsourced claims in customer-facing material.

## Source and credit

*The Challenger Sale* (Matthew Dixon and Brent Adamson, Portfolio, 2011) and *The Challenger Customer* (Brent Adamson, Matthew Dixon, Pat Spenner and Nick Toman, Portfolio, 2015), from research at CEB, now part of Gartner. The methodology is now taught by Challenger (challengerinc.com). This pack describes the ideas in NeoCRM's own words and copies no text. Challenger and related names belong to their owners. NeoCRM is not affiliated with or endorsed by Challenger or Gartner.

## Traceability

FR-METHOD-001 · FR-ACCOUNTPLAN-001 · D21 · SAFE-SURVEIL-001 · SAFE-SCORE-001 · EXP-019 · EXP-023
