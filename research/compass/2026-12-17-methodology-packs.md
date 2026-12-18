# Bullshit Compass gate: methodology packs (2026-12-17)

**Reviewer:** Claude (Anthropic), for Rob Tyrie, Ironstone Advisory · **Method:** [Bullshit Compass v2](https://github.com/Ironstone-Advisory/bullshit-compass-v2) master review prompt v1.2, twelve dimensions, Standard depth, external verification On for selected claims · **Status:** first gate run before publication, per the product owner's rule that nothing goes public until the Compass has run at least once

## A. Verdict

After repairs, the five new packs carry clear, testable rules and say where they are guesses. The most consequential weakness found was claims about the source methods that went further than what was checked (SPICED's post-sale reach, the JOLT band thresholds, LAMP's "field of play"); each is now repaired or labelled as NeoCRM's own reading. What remains useful: explicit evidence rules, explicit prohibited uses and honest crediting. Overall concern after repairs: **Low**. Confidence: **Medium**, because the reviewer also wrote the packs.

This assesses language and argument; it does not establish truth or author intent.

## B. Scope and context

| ID | Source | Coverage |
| --- | --- | --- |
| D1 | `spec/domain/methodology/meddic.md` | Full |
| D2 | `spec/domain/methodology/spiced.md` | Full |
| D3 | `spec/domain/methodology/challenger.md` | Full |
| D4 | `spec/domain/methodology/jolt.md` | Full |
| D5 | `spec/domain/methodology/lamp.md` | Full |
| D6 | Changed sections of `spec/domain/methodology/README.md` and `meddpicc.md` | Full for changed sections |

Genre (LGC): product specification for a public open-source repository. Readers are practitioners and contributors. Specification language ("never", "must not") is expected and is not penalised as certainty inflation where it states a rule rather than a claim about the world.

External verification, retrieved 2026-12-17: Korn Ferry's LAMP course page (Gold Sheet sections, marks), a CGI article (buy-sell hierarchy levels), Texas A&M library catalogue (1991 Holt edition), Winning by Design's SPICED page and SPICED blueprint PDF, Penguin Random House (JOLT publication details), Challenger's JOLT and Challenger Customer pages, a PulseRevOps summary (three JOLT indecision sources). Not verified: the six named Challenger pitch steps (Challenger confirms six steps but its page does not list them), the meaning of LAMP's "field of play".

Limit: the reviewer wrote the material. A self-review catches less than an independent one.

## C. Compass profile (after repairs)

| Indicator | Concern | Confidence | Reason code | Explanation |
| --- | --- | --- | --- | --- |
| TCR | None observed | High | - | Rules give reasons that do not restate themselves |
| ISI | Low | Medium | - | "Manufactured urgency is a manipulation pattern" (D2) is a value premise, but it is tied to the repo's accepted SAFE-SCORE-001. LAMP ranking was stated as fact; now attributed to the product owner (F4) |
| SDS | None observed | Medium | - | "Insight" is used both for the canonical object and Challenger's sense; D3 labels the difference |
| AAR | Low | Medium | - | Default expiries (30, 60, 90 days) are arbitrary; now labelled as NeoCRM defaults (F5) |
| BLI | Low | High | - | "Revenue-architecture firm" (D2) removed. Methodology terms are defined where used |
| PRM | None observed | High | - | No scientific claims |
| EPF | None observed | High | - | No urgency or fear used as argument; the packs forbid it |
| OOI | None observed | High | - | Plain language throughout |
| DPO | None observed | Medium | - | The one statistic (2.5 million conversations, D4) is attributed as the authors' unverified claim |
| EA | Low | Medium | - | Three overreaches found and repaired (F1 to F3); the Challenger step sequence is described by shape only |
| DC | Low | Medium | - | OD-METHOD-001 first listed options without consequences; now states what each option costs (F6) |
| RR | None observed | Medium | - | The request (add MEDDIC, MEDDPICC, Challenger, JOLT, LAMP, SPICED) is covered. "Other methodologies" is answered in the pull request, not in the repo |

## D. Findings that mattered (all repaired)

| ID | Location | Primary | Finding | Repair |
| --- | --- | --- | --- | --- |
| F1 | D2 intro; README roster | EA | Claimed SPICED is meant to keep working "through onboarding, adoption and renewal". The sources checked say "across the entire customer journey" and name the sales-to-customer-success handoff, nothing more specific | Now says only what the source says |
| F2 | D4, indecision band | EA | Low/Medium/High thresholds read as the book's method. They are NeoCRM's | Labelled as NeoCRM's starting rule, not the authors' measure |
| F3 | D5, field of play | EA | Defined "field of play" with a confidence the sources do not support | Marked as NeoCRM's reading, to confirm against course material |
| F4 | D5 intro | ISI | "For NeoCRM, LAMP matters more" stated a preference as a finding | Attributed to the product owner |
| F5 | D3, D5 expiries | AAR | 60 and 90 day defaults looked sourced | Labelled as NeoCRM defaults a tenant may change |
| F6 | README, OD-METHOD-001 | DC | Options without consequences | Each option now states what it gains and costs |
| F7 | D3, play | EA | "Follows Challenger's published teaching sequence" implied verified step names | Now says it follows the six-step shape; step names are NeoCRM's |

## E. Substance worth keeping

Each pack names exactly which extension points it touches; states evidence rules a test can check (customer evidence outranks seller notes, a critical event needs a customer date and consequence, a role needs observed actions); lists prohibited uses tied to accepted safety requirements; and leaves out source material that would breach them (Challenger's seven customer profiles and five seller profiles). Credits name authors, years and owners, and no published text is copied.

## F. Questions that would change this review

1. Does Korn Ferry's LAMP material define "field of play" the way D5 reads it?
2. Which MEDDIC variant should be first-class: MEDDPIC or MEDDPICC (OD-METHOD-002)? Answered 2026-12-18 by the product owner: MEDDPICC. No finding above changes.
3. Is LAMP the account layer or a peer pack (OD-METHOD-001)?
4. Will an independent reviewer (Dot, or Rob running the Compass prompt himself) reach the same profile?

## H. Limits

Qualitative, uncalibrated, and run by the packs' author. No numeric score is given, per the Compass prompt's rule against unvalidated composites. Evidence that would change this assessment: an independent Compass run, or source material contradicting the descriptions above.
