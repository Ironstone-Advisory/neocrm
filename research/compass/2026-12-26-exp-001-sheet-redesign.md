# Bullshit Compass gate: EXP-001 Sheet redesign, EXP-001B and renumbering (2026-12-26)

**Reviewer:** Claude (Anthropic), for Rob Tyrie, Ironstone Advisory · **Method:** [Bullshit Compass v2](https://github.com/Ironstone-Advisory/bullshit-compass-v2) master review prompt v1.2, twelve dimensions, Standard depth, external verification Off · **Status:** gate run before the pull request opened. Self-review: the reviewer also wrote the material, so it catches less than an independent review would.

## A. Verdict

The redesign is clear about what it tests: a deterministic brief against hand preparation and a general AI assistant, on invented data, with the pass lines marked Proposed. The most consequential weakness found was that the same author wrote the generator, the planted facts and the decision rules, so NeoCRM could be tuned to the test; freezes and a private scored seed now address this in the design, but not in evidence. EXP-001B adds scope ahead of evidence; its new capability is now gated behind EXP-001's result. Overall concern after repairs: **Low to Moderate**. Confidence: **Medium**.

This assesses language and argument; it does not establish truth or author intent.

## B. Scope and context

| ID | Source | Coverage |
| --- | --- | --- |
| D1 | `experiments/EXP-001-sheet-crm-relationship-brief/` (spec, conditions, schema, protocol, human evaluation, preregistration, source boundary, adapter design, results template, generator README) | Full |
| D2 | `experiments/EXP-001B-quarter-simulation/` (spec, simulation design, preregistration, results template) | Full |
| D3 | Renumbering edits across README, canonical specification 9.2, roadmap phase 3, article, registry, traceability, workflows generator | Changed lines only |
| D4 | Generator code | Read for consistency with the docs (row counts, seeds, snapshot logic); not a code review |

Genre: experiment design for a public specification repository. Decision rules are proposals, not claims about results.

## C. Compass profile (after repairs)

| Indicator | Concern | Confidence | Reason code | Explanation |
| --- | --- | --- | --- | --- |
| TCR | Low | Medium | - | Same author for data, planted facts and rules (F1); repaired in design by freezes and a private scored seed |
| ISI | Low | Medium | - | Premise that rule-like flags need NeoCRM; repaired by adding a plain-filter baseline Q in EXP-001B (F3) |
| SDS | None observed | Medium | - | "Brief", "agent" and "Condition" used consistently; B is named as deterministic code |
| AAR | Low | Medium | - | "Rich" Sheet is backed by stated row counts |
| BLI | None observed | Medium | - | Canonical terms link to the schema mapping |
| PRM | None observed | High | - | No scientific authority claimed; ten cases are called exploratory |
| EPF | None observed | High | - | - |
| OOI | None observed | Medium | - | - |
| DPO | Low | Medium | - | Row counts describe generated data, labelled as such; pooled F1 is defined in words |
| EA | Low | Medium | - | Claim boundary limits a positive result to invented data of this shape |
| DC | Low | Medium | - | EXP-001B grows scope before EXP-001 runs (F2); Stage 2 now waits for EXP-001's result |
| RR | None observed | Medium | - | The product owner's request (one tab per table, unique keys, entities matching NeoCRM, Zoho moved to EXP-002, a 1,000 / 100 / 10 quarter) is answered; the 10-customer reading is flagged as an assumption |

## D. Findings that matter

| ID | Locator | Primary | Finding | Repair |
| --- | --- | --- | --- | --- |
| F1 | D1 protocol | TCR | Generator, planted facts and pass lines come from one author; NeoCRM could be tuned to them, and the public generator reveals the trap kinds. | Freeze NeoCRM and the D prompt before the evaluator opens scored cases; score on a private fresh seed (Proposed); keep seed 1001 as practice. Applied. |
| F2 | D2 spec, Stage 2 | DC | A weekly pipeline review capability is new scope added before any experiment has run (finding F1 of the Dec 24 review). | Stage 2 starts only after EXP-001 reports. Applied. |
| F3 | D2 simulation design | ISI | Stalled deals and overdue commitments are rule-defined, so a spreadsheet filter could match NeoCRM. | Condition Q (plain filters) added as a baseline. Applied. |
| F4 | D1 Part 2 | EA | One participant who knows the data set makes the time comparison weak. | Labelled exploratory in the protocol, preregistration and results template. Applied. |

## E. Substance worth keeping

A general-assistant baseline reading the same data; planted facts that test identity, staleness, conflicts, consent, untrusted notes, missed meetings, amount mismatches, renewal risk and duplicates; an answer key held apart from systems under test; weekly as-of snapshots that stop future data leaking into the simulation; a schema that maps every tab to a canonical object and says what is not modelled.

## F. Open questions for the product owner

1. Are the Proposed pass lines and the 10-customers-won reading right?
2. Who evaluates, if not the product owner?
3. Which general AI assistant and version is Condition D?

## H. Limits

Self-review of design text; no experiment has run. Evidence that would change this: an independent review, a frozen preregistration, or any EXP-001 result.
