# The JOLT Effect methodology pack (JL-001)

**Status:** Proposed methodology pack (2026-12-17). Planned implementation; no evidence yet.

**Version:** 0.1.0 · **Owner:** Rob Tyrie, Ironstone Advisory · **Effective interval:** from acceptance until superseded

JOLT is about the deal that stalls after the customer already agrees they should change. Its authors argue that many of these deals are lost not to a competitor or to the status quo, but to the customer's fear of making the wrong call. JOLT names where that fear comes from and what high performers do about it. This pack adds an opportunity-level indecision signal and a play, under the rules of [methodology packs](README.md). It changes no workflow step.

## Purpose

Tell apart two different stalls, "not convinced they should change" and "convinced, but afraid to choose", and give the seller a plan for the second one. It is a planning aid, not a pressure tactic and not a label on a person.

## Extension instances

| ID | Extension point | What it adds |
| --- | --- | --- |
| JL-001.S | ScoreDefinition (OBJ-095) | Opportunity indecision band: Low, Medium, High, or Not assessable |
| JL-001.I | Insight attribute set (OBJ-070) on Opportunity | Indecision signals by source, each with evidence |
| JL-001.P | PlaybookDefinition (OBJ-100) | JOLT play |

## Indecision signals (JL-001.I)

The book names three sources of customer indecision. Each signal is an expiring Insight on the **opportunity**, citing what the customer said or did.

| Source | What it looks like | Evidence that counts |
| --- | --- | --- |
| Valuation problems | The customer cannot tell options apart or cannot settle which matters more (cost or completeness, now or later) | Customer statements comparing options without resolving them; repeated reopening of settled criteria |
| Lack of information | The customer keeps asking for more (another reference, another demo, another analysis) past what the decision needs | A run of information requests after criteria were met, with dates |
| Outcome uncertainty | The customer doubts they will get the result, often after a past failure | Customer statements of doubt about delivery, adoption or their own team's capacity |

A practitioner article from Challenger describes the same three as choice, information and expectations overload. They are treated as the same three signals.

## Indecision band (JL-001.S)

- **Population:** open opportunities where the customer has stated intent to change. Without stated intent, the band is Not assessable, because the stall is a different problem (see Challenger or qualification packs).
- **Bands:** Low (no current signals), Medium (one source with evidence), High (two or more sources, or one source repeated across conversations). These thresholds are NeoCRM's own starting rule, not the book's; the book asks sellers to judge the level of indecision but this pack does not claim to reproduce how the authors measured it.
- **Explanation:** every band lists the signals behind it. A band with no cited signals is invalid.
- **Prohibited use:** the band describes the opportunity's current state. It never describes a person as "indecisive", never travels to another opportunity, and never feeds forecasts, seller ratings or compensation (SAFE-SCORE-001, SAFE-SURVEIL-001).
- **Calibration:** none yet. The band is a qualitative aid until EXP-018 compares it with outcomes.

Expiry: 30 days, or sooner on a stage change or a material new conversation.

## JOLT play (JL-001.P)

Four steps used inside a Plan (WF-SAL-010) or as call preparation (WF-SAL-001):

1. **Judge the level of indecision.** Read the band and its signals. Ask whether the issue is the decision to change or the choice of how.
2. **Offer your recommendation.** When valuation is the problem, draft a clear recommendation tied to what the customer said they need, instead of more options.
3. **Limit the exploration.** When information is the problem, draft a short note on what the decision actually requires and what can wait. Never refuse or slow down information the customer needs for security, legal, compliance or their own governance.
4. **Take risk off the table.** When outcome uncertainty is the problem, draft options that reduce the customer's risk: phased start, pilot, success criteria, onboarding support.

Guardrails:

- Step 4 options that touch price, discounts, refunds, opt-outs or contract terms are drafts for a human. They are not offers, and NeoCRM makes no commercial commitment (D06).
- No invented scarcity, deadlines or fear. A deadline enters the plan only if the customer stated it (see the critical event rule in [SPICED](spiced.md)).
- Drafts go through WF-SAL-008 before anything is sent.

## Permitted and prohibited use

- **Permitted:** deal planning, call preparation, account plans, coaching conversations the seller has opted into.
- **Prohibited:** labelling people; seller ranking, performance or compensation use; manufactured urgency; commercial commitments.

## Source and credit

*The JOLT Effect: How High Performers Overcome Customer Indecision* (Matthew Dixon and Ted McKenna, Portfolio, 2022). The publisher describes it as based on a study of more than 2.5 million recorded sales conversations; that figure is the authors' claim and NeoCRM has not checked it. Challenger (challengerinc.com) publishes practitioner material on it. This pack describes the ideas in NeoCRM's own words and copies no text. JOLT and related names belong to their owners. NeoCRM is not affiliated with or endorsed by the authors, the publisher or Challenger.

## Traceability

FR-QUALIFY-001 · FR-METHOD-001 · D06 · D22 · SAFE-SCORE-001 · SAFE-SURVEIL-001 · EXP-018 · EXP-019
