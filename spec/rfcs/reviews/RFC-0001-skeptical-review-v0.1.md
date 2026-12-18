# Skeptical review: RFC-0001, Negotiation capability (v0.1 draft)

Document type: design proposal (RFC), scored as theoretical work. Published: not yet; reviewed as a draft on 2026-12-17, before its first push.

Method: Rob Tyrie's skeptical-review rubric (five dimensions, 0 to 20 each), run by Claude as the pre-publication check under Rob's rule that nothing goes public until a skeptical pass has run on it. The Bullshit Compass master prompt was not available to this run, so this record does not claim a Compass review in that narrower sense. The Compass master review prompt v1.2 was run later, on 2026-12-18; see the [Compass record](../../../research/compass/2026-12-18-rfc-0001-negotiation.md). This is an LLM review and can be wrong, especially where confidence is low.

**56/100 (both passes 56), Borderline.** Overall confidence 0.70. As a design proposal the RFC is coherent, honest about its limits and well tied to NeoCRM's existing decisions; it scores Borderline because it carries no evidence and its experiment plan is a sketch. For an RFC that is expected: the score means "not evidence yet," not "not useful." It does the job it was written for: it frames the design, keeps the build gated on EXP-001, and leaves the coach-or-proposer decision with the product owner.

| Dimension | Score /20 | Confidence | One-line reason |
|---|---|---|---|
| Methodology | 7 (pass 2: 8) | 0.65 | Internally consistent design; experiment sketched with no sample size or analysis plan |
| Evidence quality | 12 (pass 2: 11) | 0.65 | Sources cited and checked, alternatives considered; no data, by design |
| Logical coherence | 14 | 0.75 | Clear argument and limits; two universal claims overreached (fixed) |
| Reproducibility | 9 | 0.70 | Plays described but thresholds illustrative; protocol is a sketch |
| Transparency | 14 | 0.70 | Author, AI drafting and status disclosed; commercial interest not stated |

## Critical weaknesses

1. **Methodology under 10 (high impact).** Lowest sub-areas: sample size and power (the fixture in section 9 has no size), and statistical approach (no agreement measure or analysis plan).
2. **Reproducibility under 10 (high impact).** Lowest sub-areas: methods detail (signal thresholds were stated as if real, such as "three or more times"), and protocol completeness (EXP-026 is outlined, not specified).

## Notable strengths

- Limitations acknowledged: section 3 states what the RFC does not do, and section 2 gates all building on EXP-001's live and human evidence.
- Alternative explanations: it separates indecision (JOLT pack) from deadlock, says silence explained by a known buyer holiday should not fire a play, and says size alone is not a power gap.
- Fit with existing authority: it works inside D06, the autonomy ladder and SAFE-HARM-001 rather than around them, and states why Level 3 cannot apply.

## Consistency issues

- Methodology and evidence quality differ by 5 (under the 8-point threshold): no methods/evidence mismatch flag.
- Logical coherence exceeds evidence quality by 2 (under the 6-point threshold): no overall overreach flag. Claim-level overreach was found anyway (below).

## Load-bearing claims

1. "That makes it a stage every pack reaches, not a parallel way of selling." Backed by reasoning and FR-METHOD-001's extension rules. A design argument, not an empirical claim. Not overreach.
2. "Every one of them hands off to negotiation without saying how negotiation should work." Backed by nothing: the six packs were being written in parallel and were not all read, and MEDDPICC's paper process does touch negotiation. **Overreach, high severity. Fixed:** now says the packs as drafted describe qualifying and running a deal, none defines the negotiation itself, and some touch it.
3. "Designing the seam once ... is cheaper than reconciling six partial versions later." Backed by nothing; a judgment stated as fact. **Overreach. Fixed:** now labelled as judgment, and the real mechanism is named (FR-METHOD-001 lets packs contribute plays, so conflicting negotiation plays are possible).
4. "Negotiation moves are neither low-risk nor reversible." Backed by reasoning and SAFE-AUTO-001's definition of Level 3. Sound. Not overreach.
5. Signal thresholds ("three or more times", "14 days"). Backed by nothing. **Overreach as stated. Fixed:** marked illustrative, to be set from each team's own deal history.

## Who benefits

Rob Tyrie and Ironstone Advisory: NeoCRM is an Ironstone project and a showcase for its advisory work, and the RFC's conclusion (add a capability) enlarges the product. Against that, the RFC defers any build until EXP-001 has evidence, which cuts against simple self-interest. Flag only.

## Held up since

Not applicable: the document is new. Source checks done during drafting: Malhotra's three levers (framing, process, empathy) confirmed against a Harvard Program on Negotiation summary of the book; Johnston's description was rewritten to follow the strategy outline on the book's own website after the first draft paraphrased it too loosely; first-edition date corrected to 2008.

## Needs a human look

- Methodology confidence 0.65 and evidence quality 0.65: near the 0.6 line.
- Section 5's interpretations of Johnston, Malhotra and Kahneman. Only the product owner can say whether they match how he reads the books (open question 5).
- The no-manipulation line in section 5.3 (a reasoned first offer is allowed; engineered scarcity is not). This is a values call, proposed, not settled.

## Top 3 fixes (all applied before the push)

1. Remove the two universal claims about the packs and about cost. Impact 4, feasibility 5, priority 20. Applied.
2. Mark every threshold as illustrative and say where real ones come from. Impact 4, feasibility 5, priority 20. Applied.
3. Add a design-before-running step to the experiment: fixed fixture size, reviewer panel, rubric and reviewer agreement, preregistered as EXP-001 is. Impact 4, feasibility 4, priority 16. Applied.

These fixes would likely lift methodology and reproducibility by one or two points each; the RFC was not re-scored after them.

## Evidence details

**Methodology** (rescaled: 3 applicable items, sum x 4/3)
- Design appropriateness: 3, confidence 0.7. Theoretical work judged on consistency, grounding and falsifiability. Grounded in D06, D24, SAFE-ACT-001 and FR-METHOD-001; falsifiable through the section 9 hard stops.
- Controls and randomization: N/A (theoretical), confidence 0.9.
- Sample size and power: 1, confidence 0.6. "Run plays against a fixture of historical or synthetic deals" with no size.
- Statistical approach: 1 (pass 2: 2), confidence 0.6. Measures named, no analysis or agreement plan.
- Total: 5 x 4/3 = 6.7, rounded to 7 (pass 2: 8).

**Evidence quality** (rescaled: 3 applicable items)
- Data completeness: 3, confidence 0.7. Seven references and repo decisions cited.
- Data quality and bias: 3 (pass 2: 2), confidence 0.6. Interpretations flagged as interpretations; secondary summaries used to check primary books.
- Effect size and significance: N/A, confidence 0.8. The RFC claims no effect: "None of these is claimed as an expected result here."
- Alternative explanations: 3, confidence 0.7. Section 4.2 JOLT overlap; "When to stay silent" in each family.
- Total: 9 x 4/3 = 12 (pass 2: 8 x 4/3 = 10.7, rounded to 11).

**Logical coherence**
- Argument clarity: 4, confidence 0.8. One question per section, open question isolated in section 7.
- Conclusion validity: 3, confidence 0.7. Capability-not-pack follows from FR-METHOD-001; claim 2 above overreached.
- Assumptions examined: 3, confidence 0.7. Dependence on EXP-013 stated in section 6; thresholds were not examined.
- Limitations acknowledged: 4, confidence 0.8. Section 3 and the build gate.
- Total: 14.

**Reproducibility**
- Methods detail: 2, confidence 0.7. Plays described in outline; thresholds invented.
- Materials and data availability: 3, confidence 0.8. Public repo, full references.
- Protocol completeness: 2, confidence 0.7. EXP-026 is a bullet list.
- Replication potential: 2, confidence 0.6. Another team could build the same plays only loosely from this text.
- Total: 9.

**Transparency** (rescaled: 2 applicable items)
- Conflict disclosure: 3, confidence 0.7. Author and AI-assisted drafting stated; Ironstone's commercial interest not stated.
- Funding transparency: N/A, confidence 0.6. No funding involved.
- Pre-registration: N/A, confidence 0.7. A design document; the experiment it proposes would be preregistered (now stated).
- Reporting completeness: 4, confidence 0.8. Statuses, open questions, change history.
- Total: 7 x 4/2 = 14.

## Provenance pass

No statistics are load-bearing in this RFC. Book citations were checked against the web during drafting (above). The journal citations for Tversky and Kahneman (1974), Kahneman and Tversky (1979), Thaler (1980) and Arkes and Blumer (1985) are standard references given from memory and were not traced page by page in this run.
