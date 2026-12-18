# Bullshit Compass gate: RFC-0001 negotiation capability (2026-12-18)

**Reviewer:** Claude (Anthropic), for Rob Tyrie, Ironstone Advisory · **Method:** [Bullshit Compass v2](https://github.com/Ironstone-Advisory/bullshit-compass-v2) master review prompt v1.2 (`prompts/bullshit-compass-master-prompt.txt`), twelve dimensions, Standard depth, external verification On for selected claims · **Status:** first Compass run on this RFC, per the product owner's rule that nothing goes public until the Compass has run at least once. The RFC was already public in pull request #8 when this ran; that order is recorded here rather than hidden.

**This is a self-review.** The same AI that drafted RFC-0001 ran this review. It catches less than an independent run would.

## A. Verdict

RFC-0001 v0.1 conveyed a clear, usable design: a negotiation capability, inside D06, with an open coach-or-proposer decision and a build gate on EXP-001. The most consequential weaknesses were two places where it described its sources more confidently than they support: a Johnston paraphrase that inverted one of the book's own points, and a concession-pacing rationale credited to Kahneman's research that the research does not make. Both are repaired in v0.2, with six smaller repairs. Overall concern after repairs: **Low**. Confidence: **Medium**, because the reviewer wrote the material.

This assesses language and argument; it does not establish truth or author intent.

## B. Scope and context

| ID | Source | Coverage |
| --- | --- | --- |
| D1 | `spec/rfcs/RFC-0001-negotiation-capability.md`, v0.1 as pushed in commit 9c1f83b | Full |
| D2 | `spec/rfcs/README.md` | Full |
| W1 | negotiatingwithgiants.com (book's own site, "12 Things This Book Will Teach You"), retrieved 2026-12-18 | Main copy only |

Read for internal consistency, not as review targets: decision register (D06 and the binding deletion rule), canonical specification section 5.3 (autonomy ladder), the methodology packs on the PR #7 branch (`challenger.md`, `meddpicc.md`, `spiced.md`, `lamp.md`, pack README), EXP-001 preregistration, and the experiment index (EXP-026 is unused on `main` and PR #7).

Genre (LGC): a Proposed design RFC in a public open-source specification repository. Readers are the product owner and contributors. MUST language states proposed rules, not claims about the world, and is not penalised as certainty inflation. An RFC is not expected to carry data; missing evidence is judged against what the RFC claims, not against a research paper.

External verification (selected claims): Johnston's strategy list against W1. Not re-verified in this run: Malhotra's three themes (checked against a Harvard Program on Negotiation article during drafting), and the bibliographic details of the Kahneman, Tversky, Thaler and Arkes and Blumer papers (checked during drafting). Original source books were not available for a fidelity check, so source fidelity is judged against the book's own published outline only.

## C. Compass profile (after repairs)

| Indicator | Concern | Confidence | Reason code | Explanation |
| --- | --- | --- | --- | --- |
| TCR | None observed | High | - | The capability-not-pack argument rests on a stated reason (every pack reaches the trading question), not on its conclusion |
| ISI | Low | Medium | - | The opening stated as general fact that most deals end in a trading room and that NeoCRM has "nothing" for it; narrowed (F6) |
| SDS | Low | Medium | - | "Called at the negotiation stage" drifted from plays that fire on signals and prep plays that must run before talks; entry now defined (F3) |
| AAR | Low | Medium | - | Threshold caveat sat after the sections that used the thresholds (F4); two bias signals were not observable as written (F7). "Binding deletion rule" now named |
| BLI | Low | High | - | "Micro strategies" is the product owner's term and is defined in section 1. "Seventh moving part" collided with "not a seventh pack"; rewritten |
| PRM | Low | Medium | - | Scientific research was cited for a claim it does not make; primary finding is EA (F2) |
| EPF | None observed | High | - | No fear, flattery or urgency used as argument; the RFC forbids those tactics in its plays |
| OOI | Low | High | - | One metaphor ("turns a design into a museum") hid the point; rewritten in plain words |
| DPO | None observed | High | - | No quantitative data presented; the only numbers are illustrative thresholds, now labelled before first use |
| EA | Low | Medium | - | Two source-fidelity overreaches repaired (F1, F2); a sunk-cost signal ignored an obvious confound (F7); Challenger overlap omitted (F5) |
| DC | Low | Medium | - | Options A and B listed their own costs but not the work they share, which matters for build order (F8) |
| RR | None observed | Medium | - | Reference: the product owner's ask for "a special part of neocrm for negotiation of deals. Micro strategies for success" and "Draft the RFC", plus the brief's requirements (his chosen sources, capability not pack, coach-or-proposer left open, build gate, credited sources). All addressed |

## D. Findings that mattered (all repaired in v0.2)

| ID | Location | Primary | Finding | Repair |
| --- | --- | --- | --- | --- |
| F1 | D1 5.1, Source | EA (secondary: SDS) | Paraphrase said the smaller side wins by "using the larger party's strengths while guarding its own weak points". W1 says to take advantage of "their strengths and your weaknesses": the book treats weakness as usable, the RFC treated it as something to hide. The paraphrase also read as the whole outline when it was a selection | Now says it is a selection of the twelve, restates the point as turning both sides' strengths and weaknesses to advantage, and names what the RFC leaves out |
| F2 | D1 5.4, Sources | EA (secondary: PRM) | "Kahneman's research on anchoring and loss aversion explains why the size and order of concessions carry information." The cited papers show anchoring and loss aversion; that concessions signal something to the other side is a negotiation-practice idea, not their finding | Credits anchoring research only for what it shows and labels the signalling idea as the RFC's working assumption, to be checked before plays are written |
| F3 | D1 1, 4.1, 5.1, 5.4 | SDS | The capability was "called at the negotiation stage", yet the backup-plan play runs "before the next meeting" and the concession plan "before negotiation". The reader could not tell when anything runs | Section 4.1 now defines activation (mapped stage or a trading signal) and allows exactly two preparation plays one stage earlier |
| F4 | D1 5.1 to 5.4 | AAR | "Large difference in size", "repeatedly" and "unusually high effort" appeared in 5.1 to 5.3; the note saying they were illustrative came in 5.4 | Note moved to the top of section 5 and names each qualifier |
| F5 | D1 4.2 | EA (secondary: DC) | The hand-off section omitted Challenger, whose own pack says "take control" includes holding firm in commercial negotiation, the one pack that touches negotiation directly | Overlap named, with the rule for which plays show when both are active |
| F6 | D1 1, first paragraph | ISI | "Most deals that get far enough end up in the same room" and "NeoCRM has nothing for that room" stated a contestable premise and an overreach as fact | Now "many B2B deals", "no guidance for that room", and notes that D06 keeps the trading outside NeoCRM |
| F7 | D1 5.3, Signals | AAR (secondary: EA) | Loss-aversion signal ("about to give a concession") was not observable by NeoCRM. Sunk-cost signal compared discounts with no control for deal size, though bigger deals often earn bigger discounts for good reasons | Loss-aversion signal now requires the rep to record the concession first; sunk-cost signal compares like deals and must show deal size as counter-evidence |
| F8 | D1 7 | DC | The coach-or-proposer choice listed each option's costs but not that both need the same signal and play work, which is what makes "A first, B later" possible | New "What both options share" paragraph |

Smaller wording repairs, not counted as findings: "turns a design into a museum" rewritten (OOI); "the binding deletion rule" now says what that rule requires (AAR).

## E. Substance worth keeping

The RFC proposes a capability, not a pack, and says why. It reuses existing objects (PlaybookDefinition, Signal, Insight, CommitmentCandidate) and proposes at most one new concept, a concession ledger, as an open question. Each play family names its signals, what it recommends and when it must stay silent. It stays inside D06 and the autonomy ladder, explains why Level 3 cannot apply to negotiation moves, and proposes testable MUST rules for walk-away confidentiality, no manipulation, evidence display and untrusted buyer content. Bias plays are aimed at the seller's own judgment, not the buyer's. The build is gated on EXP-001, and the planned experiment fixes its design before running and treats leaks and manipulation as hard stops. Sources are credited with authors and years, and no book text is copied.

## F. Repairs and questions

Rewrites applied are in D1 v0.2 (see the change history there). Questions that would most change this review:

1. Does the product owner read Johnston, Malhotra and Kahneman the way section 5 does (RFC open question 5)?
2. Does negotiation research support the working assumption that the size and order of concessions signal something to the other side?
3. Coach or proposer (RFC open question 1)? The answer changes how much of section 7 and section 8 carries weight.
4. Will an independent reviewer (the product owner running the Compass prompt himself, or another agent) reach the same profile?

## H. Limits and reconsideration

Qualitative, uncalibrated, and run by the RFC's drafter. No numeric score is given, per the Compass prompt's rule against unvalidated composites. External verification covered Johnston's outline only; the books themselves were not read. Evidence that would change this assessment: an independent Compass run, the source books contradicting section 5, or the packs on PR #7 changing what they say about negotiation. A rerun on a later RFC version should keep these finding IDs.
