# SPICED methodology pack (QD-003)

**Status:** Proposed instance of OBJ-093 QualificationDefinition (2026-12-17). Planned implementation; no evidence yet.

**Version:** 0.1.0 · **Owner:** Rob Tyrie, Ironstone Advisory · **Effective interval:** from acceptance until superseded

SPICED is Winning by Design's diagnostic framework. Where MEDDIC asks "is this deal real?", SPICED asks "do we understand this customer's problem well enough to help?", and Winning by Design positions it for the whole customer journey, including the handoff from sales to customer success. That makes it a good fit for NeoCRM's view that a relationship outlives any one opportunity. Like every [methodology pack](README.md) it extends one point, a versioned QualificationDefinition, and changes no workflow step.

## Purpose

Build a shared, evidence-linked diagnosis of the customer's situation, pain, the impact they expect, the date that makes it urgent, and how they will decide. Surface what is not yet understood as the next questions to ask. It is a diagnosis aid, not a forecast or a rep score.

## Dimensions

| Dimension | Question | Evidence that counts |
| --- | --- | --- |
| Situation | What are the facts and background: business, systems, team, recent changes? | Customer-stated facts, records, documents; public facts with source and date |
| Pain | What problem brought the customer to the table, in their words, and who owns it? | Customer-stated problem with an owner |
| Impact | What change does the customer expect if the problem is solved? | **Rational:** customer-stated effect on revenue, cost or customer experience, quantified where they gave numbers. **Emotional:** only what a person said about their own stake, quoted, never inferred |
| Critical event | What dated event makes this matter by a certain time, and what happens if it is missed? | A customer-sourced date *and* a customer-stated consequence. Both are required for Confirmed |
| Decision | How will the customer decide: the process, the people involved and the criteria? | Customer-described steps, participants and criteria, with dates |

### Critical event is not a deadline the seller made up

A critical event belongs to the customer: a board meeting, a regulatory date, a contract expiry, a launch. It needs a consequence the customer named. A quarter-end, a discount expiry, or any date the seller proposed is not a critical event and can never be recorded as one. A customer's general reason for change with no date (Winning by Design's own worked example lists this "compelling event" separately from the critical event) is recorded under Pain or Impact, not here.

This rule exists because manufactured urgency is a manipulation pattern, and SAFE-SCORE-001 forbids using assessments to manipulate people.

## Assessment states

The same five states as [QD-001](meddpicc.md): **Confirmed**, **Partial**, **Contradicted**, **Missing** and **Not assessable**. Missing is never zero, absence of evidence is never negative evidence, and Not assessable is always shown apart from Missing.

## Evidence rules

- Every state above Missing cites at least one source span or record, with source and date.
- Seller notes are seller assertions. A dimension supported only by seller notes is at most Partial.
- Model output can propose a state; it cannot confirm one.
- Emotional impact is never inferred from tone, word choice or sentiment analysis. If nobody said it, it is Missing.
- Counter-evidence sits beside supporting evidence and is never hidden by a rollup.

## Use across the lifecycle

Winning by Design positions SPICED for the whole customer journey, including the sales-to-customer-success handoff. In NeoCRM that means:

- **Today:** WF-SAL-005 (qualification), WF-SAL-010 (account plan) and WF-SAL-015 (pre-proposal services scoping), which already accept a QualificationDefinition.
- **Candidate, not wired:** WF-SRV-010 (success plan) and WF-SRV-013 (renewal readiness). Those workflows do not yet declare a QualificationDefinition input, so this pack does not claim to run there. Wiring them is a separate proposal.

A SPICED assessment carried across the handoff keeps its original evidence and dates. The receiving team re-confirms; it does not inherit Confirmed states as its own.

## Expiry

An assessment expires at the earliest of: 30 days after it was made, a stage change, a change in decision participants, the critical event's date passing, or a material new conversation. Expired assessments stay readable as history.

## Disqualifiers

None by default. A tenant may add explicit disqualifiers, each with an accountable owner.

## Permitted and prohibited use

- **Permitted:** discovery planning, next-question selection, account plans, services scoping and customer success handoffs, coaching conversations the seller has opted into.
- **Prohibited:** individual performance evaluation, compensation, ranking sellers or employment decisions (SAFE-SURVEIL-001); creating or implying urgency the customer did not state (SAFE-SCORE-001); any score of a person's emotions or character.

## Source and credit

SPICED comes from Winning by Design, the firm founded by Jacco van der Kooij, and is described in its public SPICED materials at winningbydesign.com. This pack is NeoCRM's own description; it copies no Winning by Design text. SPICED and Winning by Design are their owner's names. NeoCRM is not affiliated with or endorsed by Winning by Design.

## Traceability

FR-QUALIFY-001 · FR-METHOD-001 · D22 · SAFE-SCORE-001 · EXP-018 · EXP-019
