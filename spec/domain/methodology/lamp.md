# Miller Heiman LAMP methodology pack (LA-001)

**Status:** Proposed methodology pack (2026-12-17). Planned implementation; no evidence yet. Its place in the pack structure is an open decision: see OD-METHOD-001 in the [pack README](README.md).

**Version:** 0.1.0 · **Owner:** Rob Tyrie, Ironstone Advisory · **Effective interval:** from acceptance until superseded

LAMP, the Large Account Management Process, is how Miller Heiman (now part of Korn Ferry) plans a strategic account over years rather than a deal over a quarter. Its sibling, Strategic Selling, works one opportunity at a time. The product owner ranks LAMP above Strategic Selling for NeoCRM, and the design supports that: NeoCRM is built around the relationship, CAP-001 (the relationship brief) already works above any single deal, and account plans are relationship-scoped Plans (FR-ACCOUNTPLAN-001). This pack adds LAMP's plan sections to that Plan under the rules of [methodology packs](README.md). It changes no workflow step.

## Purpose

Give an account team one evidence-linked plan for a large account: where we stand with them, where we want to stand, what we will invest and stop investing, and which opportunities serve that goal. It is a planning structure, not a forecast and not a commitment to the customer.

## Extension instances

| ID | Extension point | What it adds |
| --- | --- | --- |
| LA-001.A | Account plan sections on OBJ-031 Plan (FR-ACCOUNTPLAN-001) | The sections below |
| LA-001.R | Buying-group Role vocabulary (D21), account-wide | Strategic players, as expiring Role projections with evidence |
| LA-001.L | Labels | "Field of play", "charter statement", "buy-sell hierarchy" in results |

## Plan sections (LA-001.A)

Korn Ferry's public course outline describes three stages (data gathering, strategy, execution) worked on a single account worksheet it calls the Gold Sheet. The sections below follow that outline in NeoCRM's own words.

| Section | What it holds | Evidence rule |
| --- | --- | --- |
| **Field of play** | LAMP's term for the scope of the plan. NeoCRM reads it as the part of the account the plan covers (business unit, region or division); confirm against the course material before relying on that reading | Stated by the account team; changes are versioned |
| **Account situation** | Key players, revenue history with us, industry trends, the account's business and organisational issues, how the account sees us and our closest competitors | Revenue from commercial records; issues and views from customer sources with dates; seller views labelled as such |
| **Strategic analysis** | Trends and opportunities in the field of play, our strategic strengths there, our critical vulnerability | Each item cites evidence or is marked as the team's judgment |
| **Buy-sell hierarchy position** | Where we stand on Miller Heiman's five-level hierarchy, from supplying a commodity to specification up to contributing to the customer's organisational issues; our view, the account's view, and the target level | The account's view needs customer-sourced evidence (they said it, or acted on it). Without that it is Not assessable, never assumed equal to our view |
| **Charter statement** | A short statement of the relationship we are building and the value it creates for both sides | A draft for humans; never sent to the customer from this pack |
| **Relationship goals** | What we want the relationship to achieve, for them and for us | Linked to customer-stated goals where they exist |
| **Focus and stop investments** | Where the team will put effort and money, and what it will stop doing | Internal human decisions. NeoCRM drafts options; it allocates nothing |
| **Revenue targets** | The team's internal targets for the field of play | Internal plan figures. Not a forecast (forecasts use OBJ-106 to OBJ-110), not a quota, not a commitment |
| **Single sales objectives** | The specific opportunities that serve this plan | Links to Opportunity records; each keeps its own qualification under whichever deal pack is active |
| **Investment programs and actions** | Owned, dated actions and programs that carry out the strategy | Each has an owner and a date; nothing is executed by this pack |
| **Information needed** | What the team does not know yet and who will find out | Named gaps, never filled with guesses |

## Strategic players (LA-001.R)

People in the account who shape the relationship beyond any one deal, recorded as account-scoped Role projections. Each carries the evidence behind it (title, observed decisions, stated priorities), a date and an expiry. No personality, loyalty or trust ratings. The political map is a view over these roles and their relationships, not a new object.

## Review and expiry

LAMP plans are living plans. Each section carries its own last-reviewed date. Default review cadence is 90 days (a NeoCRM choice, not from the source; a tenant may change it), and a section expires sooner when its evidence does: a key player leaves, the field of play changes, a major opportunity closes, or the account's stated issues change. Expired sections stay readable as history and are flagged in the plan.

## Permitted and prohibited use

- **Permitted:** account planning, executive sponsor preparation, account reviews, investment discussions, services planning, coaching conversations the seller has opted into.
- **Prohibited:** treating revenue targets as forecasts or commitments; individual performance or compensation use (SAFE-SURVEIL-001); personality or trust scoring of customer contacts; sharing internal sections (vulnerability, investments, targets) in any customer-facing mutual plan.

## Relationship to the deal packs

Single sales objectives link this plan to opportunities, and each opportunity is qualified under its own pack (MEDDIC, MEDDPICC, SPICED, with Challenger and JOLT as plays). Whether LAMP is formally the account layer those deals roll up into, or a peer pack beside them, is open decision OD-METHOD-001. This pack is written to work either way: it references opportunities, and nothing else depends on it.

## Source and credit

*Successful Large Account Management* (Robert B. Miller and Stephen E. Heiman, with Tad Tuleja; Henry Holt, 1991) and Korn Ferry's public description of its Large Account Management Process course. Large Account Management Process and LAMP are shown by Korn Ferry as registered marks. This pack describes the ideas in NeoCRM's own words and copies no text or worksheet. NeoCRM is not affiliated with or endorsed by Korn Ferry.

## Traceability

FR-ACCOUNTPLAN-001 · FR-METHOD-001 · D21 · SAFE-SURVEIL-001 · EXP-019
