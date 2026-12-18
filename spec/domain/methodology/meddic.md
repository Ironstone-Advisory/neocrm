# MEDDIC methodology pack (QD-002)

**Status:** Proposed instance of OBJ-093 QualificationDefinition (2026-12-17). Planned implementation; no evidence yet.

**Version:** 0.1.0 · **Owner:** Rob Tyrie, Ironstone Advisory · **Effective interval:** from acceptance until superseded

The original six-letter qualification framework, kept as its own pack because many teams still run it as written and do not want Paper process or Competition scored. It is the same family as [MEDDPICC (QD-001)](meddpicc.md) and shares its dimension definitions, states and evidence rules, so a team can move from one to the other without relearning anything. Like every [methodology pack](README.md) it extends one point only, a versioned QualificationDefinition, and changes no workflow step.

## Purpose

Find the gaps in an opportunity's evidence and turn them into next actions, using the smallest dimension set that still separates a real deal from a hopeful one. It is a gap-finding tool, not a forecast, a rep score or a checkbox ritual.

## Dimensions

| Dimension | Question | Evidence that counts |
| --- | --- | --- |
| Metrics | What quantified outcome does the customer expect, and have they agreed to it? | Customer-stated numbers in a source span or document, not seller paraphrase |
| Economic buyer | Who controls the budget, and have they engaged? | Direct participation in a meeting or thread; a named person alone is Partial |
| Decision criteria | How will the customer evaluate options? | Customer-stated criteria, RFP text, evaluation documents |
| Decision process | What steps lead to a signed decision, in what order, with whom? | Customer-described steps and approvers with dates |
| Identify pain | What business problem is being solved, and who owns it? | Customer-stated pain with an owner, ideally with cost or impact |
| Champion | Who sells internally for us, with power, and has been tested? | Observable actions taken on the seller's behalf, not enthusiasm |

The questions and evidence rules match QD-001 word for word. The only change is the traditional MEDDIC label "Identify pain" where QD-001 says "Identified pain"; it is the same dimension. So a MEDDIC assessment and a MEDDPICC assessment of the same opportunity agree on the six shared dimensions. A disagreement there is a defect, not a difference of method.

## Variants

The family has grown letters over the years. NeoCRM treats each variant as a dimension set, not a new methodology.

| Variant | Dimensions | Pack |
| --- | --- | --- |
| MEDDIC | The six above | QD-002 (this pack) |
| MEDDICC | Adds Competition | QD-001 with Paper process switched off |
| MEDDPIC | Adds Paper process | QD-001 with Competition switched off; MEDDPICC is first-class (decision OD-METHOD-002 in the [pack README](README.md)) |
| MEDDPICC | Adds both | QD-001 |

Switching a dimension off removes it from the assessment. It never records the dimension as Missing.

## Assessment states

The same five states as QD-001: **Confirmed**, **Partial**, **Contradicted**, **Missing** and **Not assessable**. Missing is never zero, absence of evidence is never negative evidence, and Not assessable (a source was denied, failed or not connected) is always shown apart from Missing.

## Evidence rules

- Every state above Missing cites at least one source span or record, with source and date.
- Seller notes are seller assertions. A dimension supported only by seller notes is at most Partial.
- Model output can propose a state; it cannot confirm one.
- Counter-evidence sits beside supporting evidence and is never hidden by a rollup.

## Expiry

An assessment expires at the earliest of: 30 days after it was made, a stage change, a new economic buyer or champion, or a material new conversation. Expired assessments stay readable as history and are not used for current decisions.

## Disqualifiers

None by default. A tenant may add explicit disqualifiers, each with an accountable owner.

## Permitted and prohibited use

- **Permitted:** deal planning, next-step selection, account plans, services scoping handoffs, coaching conversations the seller has opted into.
- **Prohibited:** individual performance evaluation, compensation, ranking sellers, or any employment decision (SAFE-SURVEIL-001). Aggregate, de-identified gap patterns may inform enablement content.

## Source and credit

MEDDIC is generally credited to Dick Dunkel and Jack Napoli at PTC in the 1990s. No single owner publishes a canonical text, so this pack describes the framework in NeoCRM's own words. NeoCRM is not affiliated with or endorsed by anyone who teaches or certifies MEDDIC.

## Traceability

FR-QUALIFY-001 · FR-METHOD-001 · D22 · EXP-018 · EXP-019
