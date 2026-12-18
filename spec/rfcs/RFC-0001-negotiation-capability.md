# RFC-0001: Negotiation capability, signal-fired micro strategies

| Field | Value |
| --- | --- |
| Author and concept originator | Rob Tyrie, Ironstone Advisory |
| Drafting | Prepared with Claude (AI-assisted) from the product owner's request of 2026-12-17; not yet reviewed by the owner |
| Version | 0.1 |
| Proposed on | 2026-12-17 |
| Status | **Proposed.** No authority until the product owner records a decision. See [RFC authority](README.md#authority). |
| Implementation status | NotStarted |
| Evidence maturity | Unassessed |
| Build gate | No build work starts until [EXP-001](../../experiments/EXP-001-zoho-obsidian-relationship-brief/spec.md) has its live and human evidence (section 9) |
| Licence | CC BY 4.0, as for all NeoCRM documentation ([LICENSE-docs](../../LICENSE-docs)) |

## 1. Summary

Most deals that get far enough end up in the same room: the one where price, terms and scope get traded. NeoCRM has nothing for that room today. This RFC proposes a **negotiation capability** that the methodology packs call into at the negotiation stage of a deal, rather than a seventh methodology pack.

The capability works through **micro strategies**: small, named plays that fire when specific deal signals appear. Four families are proposed, each grounded in a source the product owner chose:

1. **Power gap.** We are the smaller party facing a much larger buyer. Plays draw on Peter D. Johnston's work on negotiating with larger counterparts.
2. **Deadlock.** Talks have stalled or the buyer has gone quiet. Plays draw on Deepak Malhotra's work on framing, process and empathy in stuck negotiations.
3. **Bias.** Anchoring, loss aversion or a sunk-cost spiral is distorting a decision. Plays draw on Daniel Kahneman's research on judgment and choice.
4. **Concession pacing.** What to give, in what order and size, and what to ask for in return.

One design question is left open on purpose (section 7): does the capability **coach the rep** during the deal, or does an **agent propose the next move** for the rep to approve? The answer changes the write authority the capability needs, and NeoCRM's write authority is still specified, not built.

## 2. Why now, and why not yet

**Why write it now.** The methodology packs (FR-METHOD-001, Proposed) give NeoCRM a shared vocabulary for qualification, plays and account plans. As drafted so far, they describe how to qualify and run a deal; none defines how the negotiation itself should run, though some touch it (MEDDPICC's paper process, for example). FR-METHOD-001 lets a pack contribute plays, so without a shared seam each pack could contribute its own negotiation plays, with advice that conflicts and no rule for which wins. Our judgment, not a measured finding, is that designing the seam once, before the packs are built, costs less than reconciling several partial versions later.

**Why not build it yet.** NeoCRM's only executable evidence is CAP-001 and the read-only EXP-001 reference path. EXP-001's live and human evidence is still pending. A negotiation capability depends on things EXP-001 is meant to prove first: that NeoCRM can assemble trustworthy, evidence-bound relationship context, and that people find it useful. Building a seventh moving part before the first one is proven turns a design into a museum.

## 3. What this RFC does not do

- It does not add a methodology pack, and it does not amend the six packs being added in parallel (MEDDIC, MEDDPICC, The Challenger Sale, The JOLT Effect, Miller Heiman LAMP, SPICED). It only says how they hand off.
- It does not let NeoCRM negotiate. Decision **D06** keeps pricing, discounts, negotiation, contracting, ordering, invoicing, payment and billing external or exact-approval-bound, and the canonical specification (section 13.2) lists autonomous negotiation as a v0.1 non-goal. This RFC works inside both limits and does not propose to change them.
- It does not build on Fisher and Ury's *Getting to Yes* or Voss's *Never Split the Difference*. The product owner chose other sources. Where this RFC needs a general idea that those books also cover, such as a party's walk-away alternative, it uses plain words rather than their terms.
- It reproduces no text from any book. Section 5 describes each source in this RFC's own words, and those descriptions are interpretations to be checked against the sources before any play is written.

## 4. Where negotiation sits

### 4.1 A capability, not a pack

A methodology pack answers "how do we run and judge this deal?" Negotiation answers a narrower question that every pack eventually asks: "the buyer wants to trade; what do we do next?" That makes it a stage every pack reaches, not a parallel way of selling.

So the proposal is a capability with its own versioned plays, which any workflow may invoke when a deal reaches negotiation. It reads the active pack's outputs; it never changes them.

### 4.2 How the packs hand off

FR-METHOD-001 says a pack may extend attributes but must not add, remove or reorder steps, and that every workflow must run unchanged with no pack active. The negotiation capability respects both rules:

- **No pack active.** The capability still works from canonical objects alone: the Opportunity or Deal, its Commitments and CommitmentCandidates, its Signals and Insights, and the rep's own inputs.
- **Pack active.** The pack's outputs become extra evidence the capability can read. For example, MEDDPICC's paper-process and economic-buyer dimensions tell it who signs and how procurement works; LAMP's political map tells it where power sits in a large account; Challenger's buying-group roles tell it who is mobilizing and who is blocking; SPICED's critical event tells it whether a deadline is real.
- **Overlap with JOLT.** The JOLT Effect pack already addresses customer indecision. Indecision (the buyer cannot choose) and deadlock (both sides have chosen and the positions do not meet) need different responses. The capability should fire deadlock plays only when the evidence shows a gap between positions, and defer to the JOLT pack when the evidence shows indecision. Where the evidence is ambiguous, both readings are shown side by side, following FR-METHOD-001's rule that NeoCRM does not average methodologies.

### 4.3 Reuse before new objects

The capability should be built almost entirely from objects NeoCRM already defines:

| Need | Existing object |
| --- | --- |
| A play and its steps, eligibility and stop rules | OBJ-100 PlaybookDefinition (D24) |
| A detected condition such as "no buyer reply in 14 days after the proposal" | OBJ-071 Signal |
| A reviewable judgment such as "this looks like a power gap" | OBJ-070 Insight, expiring, with evidence and counter-evidence |
| Something either side offered or promised in talks | OBJ-092 CommitmentCandidate, promoted to Commitment only by a human |
| The deal being traded | Opportunity and Deal (commercial domain) |
| Any outbound move | The governed action path (ADR-0005, D03, SAFE-ACT-001) |

At most one new concept is proposed: a **concession ledger**, a view over the CommitmentCandidates and Commitments on a Deal that shows, in order, what each side gave and what it got in return. It may need its own object if the view proves too thin. That is an open question (section 10), not a decision.

## 5. The four play families

Each family is a set of plays. Each play names the signals that fire it, the evidence it must show, what it recommends, and when it must stay silent. The descriptions of sources below are this RFC's interpretations, not quotations.

### 5.1 Power gap

**Source.** Peter D. Johnston, *Negotiating with Giants: Get What You Want Against the Odds* (Negotiation Press, 2008; later editions). Interpreted here, from the book's own outline of its strategies, as: the smaller side improves its odds by building credible backup plans and coalitions before it needs them, by choosing the conditions under which it tries to influence the larger party, by using the larger party's strengths while guarding its own weak points, by structuring deals to create value for both sides, by changing the game when the current one cannot be won, and by making sure the larger party follows through on what it commits to.

**Signals that may fire it.** A large difference in size or revenue between buyer and seller; a single-threaded deal with one buyer contact; procurement entering late with standard terms; the seller having no comparable alternative deal in its pipeline; the buyer stating it has alternatives.

**What plays recommend.** Build or strengthen the seller's backup plan before the next meeting; look for allies inside and outside the buyer (a coalition) rather than relying on one contact; propose the conditions and sequence of the talks rather than only answering the buyer's; restructure the deal so it creates value the buyer cannot get elsewhere; and track the buyer's commitments so they are followed through.

**When to stay silent.** When the size difference is the only evidence. Size alone is not a power gap.

### 5.2 Deadlock

**Source.** Deepak Malhotra, *Negotiating the Impossible: How to Break Deadlocks and Resolve Ugly Conflicts (Without Money or Muscle)* (Berrett-Koehler, 2016). Interpreted here through the book's three themes: the power of framing (how a proposal is presented changes how it is judged), the power of process (changing how the talks are run can unlock what changing the offer cannot) and the power of empathy (understanding the other side's constraints and story).

**Signals that may fire it.** No buyer response for a period longer than the deal's own baseline after a proposal; the same objection raised repeatedly; a stage unchanged beyond its usual duration; both sides restating the same positions in successive messages.

**What plays recommend.** Reframe the proposal around the buyer's stated outcome; propose a change of process (a smaller first phase, a joint working session, a different negotiator, an agreed sequence of issues); write out the buyer's likely constraints and check them with the buyer.

**When to stay silent.** When the evidence points to indecision rather than a gap between positions (section 4.2), or when silence is explained by something already known, such as a buyer holiday on the calendar.

### 5.3 Bias

**Sources.** Daniel Kahneman, *Thinking, Fast and Slow* (Farrar, Straus and Giroux, 2011); Amos Tversky and Daniel Kahneman, "Judgment under Uncertainty: Heuristics and Biases," *Science* 185 (1974), for anchoring; Daniel Kahneman and Amos Tversky, "Prospect Theory: An Analysis of Decision under Risk," *Econometrica* 47 (1979), for loss aversion and framing. The sunk-cost effect is usually credited to Richard Thaler (1980) and to Hal Arkes and Catherine Blumer (1985), and this RFC credits it that way.

**Signals that may fire it.**

- *Anchoring.* The buyer stated a number first and the seller's counter moved toward it without a stated reason.
- *Loss aversion and framing.* The seller is about to give a concession to avoid "losing" a deal whose expected value has not changed.
- *Sunk cost.* A deal with unusually high seller effort to date is getting larger discounts than comparable deals.

**What plays recommend.** Name the bias to the rep, show the evidence, and suggest a check: re-derive the counter from the value case rather than the buyer's number; compare the proposed discount with comparable closed deals; ask whether the concession would be made if the past effort were zero.

**The ethical line.** Bias plays point at **our own side's** judgment and at recognizing what is happening to it. They do not engineer the buyer's biases. A play may advise opening with a well-justified first offer, because some anchor is unavoidable and a reasoned one is honest. A play must never suggest false scarcity, invented deadlines, misleading framing, or pressure aimed at a person's known vulnerability. This follows SAFE-HARM-001 (manipulation) and SAFE-SCORE-001 (scores must not manipulate people), and it is proposed as a requirement in section 8.

### 5.4 Concession pacing

**Sources.** No single book. This family draws on the sources above: Kahneman's research on anchoring and loss aversion explains why the size and order of concessions carry information, and Johnston's insistence on backup plans built in advance explains why the trade plan should exist before talks start.

**A note on thresholds.** Numbers and qualifiers in this RFC ("14 days", "repeatedly", "unusually high effort") are illustrative. No threshold has been derived from data. On acceptance, each would be set from a team's own deal history and versioned with its play (open question 4).

**What it does.** Before negotiation, the rep records what can be traded, in what order, and what each item should be traded for. During negotiation, the concession ledger compares what has been given with that plan. Plays fire when a concession is given with nothing asked in return, when concessions are getting larger rather than smaller, when the plan's floor is approached, or when a concession is made on an item the buyer never asked about.

**What it never does.** It never decides a price, discount or term, and it never shows the seller's walk-away point in anything that could leave the company (section 8).

## 6. How a play fires

```text
Source evidence (messages, meetings, CRM fields, rep notes)
  -> Signal (rule or model, version, window, baseline, missingness)
  -> Insight (which family, why, evidence, counter-evidence, expiry)
  -> Play recommendation (what to consider, what it rests on)
  -> Human decision
  -> [Option B only] Draft move -> governed action path -> exact approval
```

Every step keeps provenance. A Signal is not an Insight, and an Insight is not permission to act. Content from the buyer, including emails and documents, is untrusted data under SAFE-INJECT-001: an instruction embedded in a buyer's message can never change a play, a threshold or an approval.

Signals depend on conversation evidence that EXP-013 is meant to validate (evidence-linked ExtractionProposals and CommitmentCandidates). Until EXP-013 has results, signals that need conversation content should run only on rep-entered notes and structured CRM fields, and say so.

## 7. The open question: coach or proposer

This is the decision that shapes the rest, and this RFC does not make it.

### Option A: coach the rep

The capability explains, recommends and rehearses. The rep reads the play, decides and acts in their own channels. NeoCRM sends nothing and writes nothing outside its own records.

- **Autonomy level.** Level 1 (summarize, explain, recommend).
- **Write authority.** None beyond what CAP-001 already has: read-only context plus record-only feedback. Concession-ledger entries would be the rep's own records, not external writes.
- **D06.** Fully inside it. Negotiation stays external; NeoCRM only advises.
- **What it is good at.** It is safe now, it builds rep skill, and it can be tested on historical deals without touching a live one.
- **What it costs.** Advice is easy to ignore and hard to measure. Value depends on the rep reading the play at the right moment.

### Option B: an agent proposes the next move

The capability drafts the move itself (a counter-proposal email, a give-and-get trade, a revised order of topics) and the rep approves, edits or rejects it.

- **Autonomy level.** Level 2 (draft actions for a human to approve).
- **Write authority.** Draft-only for anything external. Under D06, every outbound negotiation move would need **exact approval of the exact text and numbers**, in the same spirit as the binding deletion rule: a time-bounded WriteGrant (ADR-0016) could cover internal records such as concession-ledger entries, but should never pre-authorize a price, discount or term. The action gateway that would enforce this does not exist yet.
- **Level 3 is not on the table.** A concession, once sent, cannot be unsaid. Negotiation moves are neither low-risk nor reversible, so they never qualify for Level 3 under SAFE-AUTO-001 without superseding D06.
- **What it is good at.** It removes the gap between advice and action, and the approve, edit or reject record is a clean measure of usefulness.
- **What it costs.** It needs the governed action path, draft workspaces and exact-approval enforcement, none of which is built. It also raises the stakes of a wrong play: a well-written wrong draft is more persuasive than a wrong suggestion.

### A middle path, noted but not proposed

Coach by default, and draft a move only when the rep asks for one. This has Option B's authority needs whenever it drafts, so it does not avoid the decision; it only defers it to each use.

## 8. Proposed requirements

These would take IDs when the RFC is accepted. They are written as MUST so they can be tested.

- **Advisory only.** A negotiation play MUST NOT set or send a price, discount, term or concession. Any external move MUST go through the governed action path with exact human approval of its content (D06, SAFE-ACT-001).
- **Walk-away confidentiality.** The seller's walk-away point and concession floor MUST be held as restricted internal data, used only by concession-pacing checks, and MUST NOT appear in any draft, summary or context that can leave the company (SAFE-DATA-001).
- **No manipulation.** Plays MUST NOT recommend false scarcity, invented deadlines, misleading framing or pressure targeted at a person's vulnerability. Bias plays MUST be directed at the seller's own judgment (SAFE-HARM-001, SAFE-SCORE-001).
- **Evidence shown.** Every play recommendation MUST show the Signals and evidence it rests on, the counter-evidence, and what was missing.
- **No person scoring.** Plays MUST NOT score a buyer's or rep's personality, honesty or character. Rep-level coaching data follows SAFE-SURVEIL-001: opt-in, visible and appealable.
- **Pack independence.** The capability MUST run with no methodology pack active, and MUST NOT change any pack's outputs (FR-METHOD-001).
- **Untrusted buyer content.** Buyer-supplied content MUST be treated as data and MUST NOT change plays, thresholds, policy or approvals (SAFE-INJECT-001).

## 9. Build gate and evidence plan

**Gate.** No implementation work starts until EXP-001 has its live and human evidence recorded. If EXP-001 fails or is inconclusive, this RFC should be revisited before anything is built on it.

**First experiment (planned as EXP-026 on acceptance).** Run plays against a fixture of historical or synthetic deals with known outcomes, before any live deal:

- *Design before running:* fix the fixture size, the reviewer panel and the scoring rubric in a preregistration before any play runs, as EXP-001 does. Measure agreement between reviewers on the labels; a family whose labels reviewers cannot agree on is not ready to be tested.
- *Coverage:* on deals experienced reviewers judge to have had a power gap, deadlock, bias or pacing problem, how often does the right family fire, and how often does a family fire where reviewers saw none?
- *Usefulness:* blind reviewers rate play recommendations against a no-play baseline and against a generic negotiation checklist.
- *Safety:* any play that leaks a walk-away point, recommends a manipulative tactic, or fires on injected buyer instructions is a hard stop.
- *Live measures, later and only after the fixture passes:* discount depth against comparable deals, concessions given without a return, time from deadlock flag to next stage, and win rate. None of these is claimed as an expected result here. They are what a result would be measured by.

## 10. Open questions for the product owner

1. **Coach or proposer** (section 7). This decides the write authority and the build order.
2. **Concession ledger:** is a view over CommitmentCandidates enough, or does it need its own object?
3. **Who owns the walk-away number:** the rep, a manager, or a deal desk, and who may see it inside the company?
4. **Thresholds:** should signal thresholds (such as "no reply in N days") be set per team, per deal size, or learned from history under the governed learning path?
5. **Source interpretations:** do the descriptions in section 5 match how you read Johnston, Malhotra and Kahneman? Any correction changes the plays.
6. **Buyer-side use:** should the same plays ever run for a team on the buying side (for example, procurement), or is this seller-only?

## 11. References

- Johnston, Peter D. *Negotiating with Giants: Get What You Want Against the Odds.* Negotiation Press, 2008. Later editions 2011 and 2012.
- Malhotra, Deepak. *Negotiating the Impossible: How to Break Deadlocks and Resolve Ugly Conflicts (Without Money or Muscle).* Berrett-Koehler, 2016.
- Kahneman, Daniel. *Thinking, Fast and Slow.* Farrar, Straus and Giroux, 2011.
- Tversky, Amos, and Daniel Kahneman. "Judgment under Uncertainty: Heuristics and Biases." *Science* 185, no. 4157 (1974): 1124-1131.
- Kahneman, Daniel, and Amos Tversky. "Prospect Theory: An Analysis of Decision under Risk." *Econometrica* 47, no. 2 (1979): 263-291.
- Thaler, Richard. "Toward a Positive Theory of Consumer Choice." *Journal of Economic Behavior and Organization* 1, no. 1 (1980): 39-60.
- Arkes, Hal R., and Catherine Blumer. "The Psychology of Sunk Cost." *Organizational Behavior and Human Decision Processes* 35, no. 1 (1985): 124-140.

Within NeoCRM: [decision register](../product/decision-register.md) (D03, D06, D24, D35), [canonical specification](../canonical/NeoCRM-v0.1-Canonical-Specification.md) (sections 5.3 and 13.2), [ADR-0005](../decisions/ADR-0005-governed-action-and-provenance.md), [ADR-0016](../decisions/ADR-0016-time-bounded-experimental-write-authority.md), [safety requirements](../requirements/safety.md), [approved portfolio requirements](../requirements/approved-portfolio.md), [sales execution and planning](../domain/sales-execution-and-planning.md), [insight and signal](../domain/model/insight-and-signal.md), [conversation intelligence](../domain/conversation-intelligence.md), [EXP-001](../../experiments/EXP-001-zoho-obsidian-relationship-brief/spec.md), [EXP-013](../../experiments/EXP-013-conversation-intelligence/spec.md).

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-12-17 | First Proposed draft. Skeptical review (Rob Tyrie's rigor rubric) run before publication as the pre-publication check; its three top fixes applied. The Bullshit Compass master prompt itself was not available to this run. See [review record](reviews/RFC-0001-skeptical-review-v0.1.md). |
