# Bullshit Compass review: NeoCRM as a whole (2026-12-24)

**Status:** Recorded. Run on 2026-12-24 at main @ 01d774e; committed on 2026-12-26 with the claim repairs listed in section I.
**Reviewer:** Claude (Anthropic), for Rob Tyrie, Ironstone Advisory · **Method:** Bullshit Compass v2 master review prompt v1.2 (`Ironstone-Advisory/bullshit-compass-v2`, `prompts/bullshit-compass-master-prompt.txt`), twelve dimensions, Standard depth, external verification On for selected claims.
**Independence:** this reviewer did not write the material under review, but the same model family (Claude) drafted much of it and ran the earlier gates on PRs #7 and #8. Treat this as independent of those sessions, not independent of the model.

**Numbering note (2026-12-26):** this review predates the proposed renumbering. Its EXP-001 is the Zoho and Obsidian experiment, now proposed as EXP-002.

## A. Verdict

NeoCRM conveys a clear, unusually honest design: the README, thesis, article and evidence ledger say plainly that the only evidence is a deterministic, synthetic, read-only slice. The most consequential weakness is not fog in the language; it is that the planning has run three months ahead of any product evidence, and that the one experiment meant to supply it (EXP-001) is not yet designed to separate NeoCRM's value from the value of any summary. A few claims also read stronger than their support ("preregisters", "validates", "already defines"). Overall concern: **Moderate**. Confidence: **Medium**.

This assesses language and argument; it does not establish truth or author intent.

## B. Scope and context

| ID | Source | Coverage |
| --- | --- | --- |
| D1 | `README.md`, `llms.txt`, `CITATION.cff` (main @ 01d774e) | Full |
| D2 | `spec/vision/thesis.md`, `spec/vision/origin.md` | Full |
| D3 | `spec/product/decision-register.md` (D01 to D48) | Full |
| D4 | `spec/canonical/NeoCRM-v0.1-Canonical-Specification.md` | Sampled: sections 1, 9, 14 and outline |
| D5 | `experiments/EXP-001-*/` spec, protocol, preregistration, human-evaluation, fixture-results, results template, runbook, source-boundary | Full |
| D6 | `evals/README.md`, `evals/rubric.json` (header) | Partial |
| D7 | `article/draft.md`, `article/evidence-ledger.md`, `article/linkedin-draft.md` | Full (ledger to finalization record) |
| D8 | `research/competitive-intelligence/ai-crm-feature-gap/2026-09-24-v1/` gap analysis (finding and ranking), decision outcome, source register (head) | Sampled |
| D9 | PR #7 head: methodology pack credits, `research/compass/2026-12-17-methodology-packs.md` | Credits and Compass record full |
| D10 | PR #8 head: RFC-0001 sections 1 to 4, `research/compass/2026-12-18-rfc-0001-negotiation.md` (head) | Sampled |

Not reviewed: the 57 workflow GUIDE/workflow.json files (structure only), EXP-002 to EXP-025 specs, ADR bodies, code beyond a read of the response and runtime modules. Not read: the Sept 23, 2026 launch press release (not located in the sources searched); the "State of the Art in CRM" report cited in D4 section 14 (not committed). `pnpm check` was not run (it needs a dependency install).

Genre (LGC): an open-source product specification and research programme for practitioners, plus a pre-publication article. Normative words ("must", "never") state rules and are not penalised as certainty.

## C. Compass profile

| Indicator | Concern | Confidence | Reason code | Explanation |
| --- | --- | --- | --- | --- |
| TCR | Low | Medium | - | EVAL-001's gold answers, fixtures and system come from the same hand, so "100/100" partly restates the design (F4) |
| ISI | Moderate | Medium | - | Unstated premise that a NeoCRM-owned semantic layer will beat vendor-embedded agents or a general assistant with connectors (F2) |
| SDS | Low | Medium | - | "Agent" is used for a deterministic template in CAP-001/EXP-001 and for model-driven specialists in the vision (F3) |
| AAR | Low | Medium | - | EXP-001 "paired comparisons" with no named test or interval |
| BLI | Low | Medium | - | Dense coined vocabulary (RIL, CTS, WorkItem, LearningSignal) is defined in the glossary; heavy for newcomers, not empty |
| PRM | None observed | Medium | - | No scientific authority claimed beyond what the experiments plan |
| EPF | None observed | High | - | Measured tone; the article asks for scrutiny, not applause |
| OOI | Low | Medium | - | Some padding ("structural demonstration evidence for part of EXP-006"), meaning recoverable |
| DPO | Low | High | - | "356 typed nodes / 475 typed links" is presented as evidence but measures document size, not quality (F4) |
| EA | Moderate | High | - | "Preregisters" (blank template), "validates" (uncommitted report), "already defines the primitives incumbents are assembling" (F5, F6) |
| DC | Moderate | Medium | - | 48 decisions, 25 experiments, 57 workflows, six packs and an RFC added with no stated cost of adding spec before EXP-001 runs (F1) |
| RR | Low | Medium | - | The thesis question (does agent-native beat database-first?) is not yet answerable by EXP-001 as designed (F2) |

## D. Findings that matter

| ID | Locator | Primary | Finding | Consequence | Repair |
| --- | --- | --- | --- | --- | --- |
| F1 | D3 header; D1 "48 decisions", "57 definitions"; D8 "Finding" | DC (EA) | The research itself says the evidence "does not justify turning v0.1 into a complete ... suite", yet all 48 decisions were accepted on 2026-09-24 and scope kept growing (PRs #5, #7, #8). Since then no experiment has run. | Readers see a large programme and may infer progress; the one gating experiment is still Planned. | State a spec freeze until EXP-001 reports; mark new packs and RFCs as parked behind it. |
| F2 | D5 spec.md "Conditions"; human-evaluation.md targets | ISI (RR) | EXP-001 compares A (human in Zoho) with B (NeoCRM brief). It has no condition for a general assistant reading the same Zoho data, which is the real 2026 alternative. | A B-beats-A result would show that a summary helps, not that NeoCRM's architecture helps. | Add Condition D: a general assistant over the same snapshot, same question, same scoring. |
| F3 | D1 "no production LLM"; packages/relationship-intelligence | SDS | The brief is deterministic code, while EXP-001 asks whether "a governed context/insight Agent" helps. | Live EXP-001 tests a template on real data, not an agent. That may be the right first test, but it should be named as such. | Say which is under test; or add a model-backed variant behind the same contracts. |
| F4 | D7 "EVAL-001 scored 100/100"; "356 typed nodes" | TCR (DPO) | The evaluator, gold set, fixtures and system were written together. The ledger already says these are not product evidence; the article still leads its evidence section with them. | Scores look stronger than what they measure. | Lead with "no product evidence yet"; move the counts below it; have someone other than the builder write a held-out gold set. |
| F5 | D7 article: "The EXP-001 specification preregisters the comparison"; ledger "Preregistered design" | EA | `preregistration.md` is an unfilled template ("Complete and freeze before live runs"). Thresholds exist in `human-evaluation.md`; sample, analysis and decision rules are blank. | A reader would believe the analysis is locked when it is not. | "Defines the comparison and a preregistration template, to be frozen before live runs." Then fill and freeze it. |
| F6 | D4 14.4 "The report validates NeoCRM's basic direction"; D8 "NeoCRM already defines the ... primitives that incumbents are now assembling" | EA | The report is not committed (14.1 says so). The gap claim compares a specification with shipping products. | Overstates support and differentiation. | "Is consistent with"; "specifies primitives similar to those incumbents now ship". Commit the report or drop the claim. |
| F7 | D5 protocol "Initial persona: Rob"; human-evaluation "Prefer an independent evaluator" | EA | One participant who is also the designer; evaluator independence is a preference, not a rule. The protocol does not say where the 8 to 12 relationship scenarios come from or whether a populated source tenant exists. | Results risk confirming the builder's expectations; data realism unclear. | Name an independent evaluator; state where the 8 to 12 real relationships come from. |
| F8 | D9, D10 Compass records | EA | Both earlier gates were self-reviews scoped to the PR files. Neither asked whether the work should exist before EXP-001 (DC). | Low concern ratings on #7 and #8 say the text is clean, not that the timing is right. | Re-run DC at programme level (this record) before merging. |

## E. Substance worth keeping

- An explicit evidence boundary, repeated in README, thesis, article and ledger, with a list of what is not proven.
- Pre-stated rejection conditions and hard stops for EXP-001, and a rule that negative results stay in the repo.
- Mutation tests that show the evaluator catches six named regressions.
- A read-only, GET-only adapter design with identity-before-private-read and untrusted-note handling.
- Accurate, careful credits in the methodology packs, with what is NeoCRM's own reading labelled as such.
- RFC-0001 gates its own build behind EXP-001.

## F. Repairs and questions

Rewrite 1 (article, evidence section): "The EXP-001 specification defines the comparison, its hard stops and target thresholds. Its preregistration is a template that will be completed and frozen before any live run."

Rewrite 2 (canonical spec 14.4): "The report, which is not yet committed for review, is consistent with NeoCRM's basic direction while sharpening its burden of proof."

Rewrite 3 (gap analysis finding): "NeoCRM specifies relationship, context, evidence, policy, action and outcome primitives similar to those incumbents now ship inside proprietary platforms. Whether NeoCRM's open, vendor-independent version adds value is [untested: EXP-001]."

Questions that would most change this review:
1. Where will the 8 to 12 relationship scenarios for EXP-001 come from, and does a populated source exist yet?
2. Who evaluates, if not the product owner?
3. Is Obsidian a source the product owner actually uses for relationship notes, or a stand-in?
4. Will EXP-001 test the deterministic brief, a model-backed brief, or both?
5. Can the Sept 23, 2026 press release be located so its claims can be checked?

## G. Verification (selected claims)

| Claim | Result | Source | Uncertainty |
| --- | --- | --- | --- |
| Origin essay "The Great Reset: From Database-First to AI-First CRM", March 2025 | Verified against the author's private copy, dated March 2025 | Author's private document | Not public; origin.md does not give the date or location |
| Spec counts 356 nodes / 475 links | Verified | Own count of `spec/traceability.json` at 01d774e | Counts only |
| MEDDIC "generally credited to Dick Dunkel and Jack Napoli at PTC in the 1990s" | Partly corroborated | meddicc.com credits Dick Dunkel, 1996, at PTC under John McMahon | Napoli credit not checked against a primary source |
| LAMP book: Miller, Heiman, Tuleja, Henry Holt, 1991 | Verified | Texas A&M library catalogue record | - |
| JOLT "more than 2.5 million recorded sales conversations" | Labelled as the authors' claim in the pack | Not re-checked | Correctly labelled |
| Sept 23, 2026 launch press release | Not located | Sources searched did not contain it | Not assessed |
| Name "NeoCRM" | Existing use found | CB Insights lists a NeoCRM CRM company (Navi Mumbai, founded 2013); G2 and TrustRadius list a NeoCRM product | Not a legal opinion |

## H. Limits and reconsideration

Qualitative and uncalibrated; no numeric Compass score per the prompt's rule. Sampled sections are listed above. Evidence that would change this assessment: a frozen preregistration, a named independent evaluator, an added general-assistant condition, or any live EXP-001 result.

## I. Repairs applied (2026-12-26)

Finding IDs are kept. Changes made on branch `fix/claim-boundaries-2026-12-26`:

| Finding | Change | New judgment |
| --- | --- | --- |
| F5 | `article/draft.md` now says the EXP-001 specification "defines the comparison, its hard stops and its target thresholds" and that the preregistration "is still a template, to be completed and frozen before any live run". The evidence ledger row, the `success-measures.md` heading, `fixture-results.md` and the `experiments/README.md` rule say the same. | Repaired in wording. The preregistration itself is still blank; filling it is separate work. |
| F6 (validates) | Canonical specification 14.4 now says the report "is not yet committed to this repository for review" and "is consistent with" NeoCRM's direction. | Repaired. The report is still not committed. |
| F6 (already defines) | The gap analysis finding now says NeoCRM "specifies ... primitives similar to those incumbents now ship" and that the value of the open version "is untested; EXP-001 is the first planned test". | Repaired. |

Gate on the changed sentences (master prompt v1.2, Quick depth, self-review by the reviewer who wrote them): EA concern on these passages falls from Moderate to None observed; no new TCR, ISI, AAR or OOI issue found. Findings F1, F2, F3, F4, F7 and F8 are unchanged by this repair, and the overall concern for the project stays **Moderate** until EXP-001's design and evidence change.
