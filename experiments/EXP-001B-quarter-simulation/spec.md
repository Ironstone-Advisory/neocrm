# EXP-001B: One quarter of a small business, simulated on the CRM Sheet

**Status:** Planned

**Design status:** Proposed (2026-12-26). Merging this design adopts it. Order: [EXP-001](../EXP-001-sheet-crm-relationship-brief/spec.md) (static Sheet), then EXP-001B (quarter simulation), then [EXP-002](../EXP-002-zoho-obsidian-relationship-brief/spec.md) (Zoho and Obsidian).

**Authority boundary:** read-only. No system under test writes to any snapshot, contacts anyone or changes a record.

## Question

Across a simulated 13-week quarter at small-business scale, does NeoCRM keep a seller's picture of the pipeline accurate week by week (stalled deals, overdue commitments, consent withdrawals, job changes, duplicate records, wins) better than a general AI assistant, and better than plain spreadsheet filters, given the same weekly snapshot?

## Scale and assumptions (Proposed)

- One quarter: 13 weeks, Monday 4 January to Friday 2 April 2027.
- 1,000 prospects across about 400 invented companies.
- 100 opportunities created during the quarter.
- 10 customers won during the quarter, read as a 1,000 to 100 to 10 funnel; about 45 opportunities lost and 45 still open at quarter end.
- A seller team of three people: owner, account executive, development rep.

The funnel reading (10 customers won during the quarter, not 10 existing customers at the start) is an assumption for the product owner to confirm.

## What it tests, and what it does not

NeoCRM today has one read-only capability, the CAP-001 relationship brief. EXP-001B needs a second, a **weekly pipeline review**, which does not exist yet. The simulation can therefore run in two stages:

1. **Stage 1 (available once the Sheet adapter exists):** briefs for each week's scheduled meetings, using CAP-001 on the weekly snapshot.
2. **Stage 2 (needs a new capability, proposed through an RFC):** the weekly pipeline review. Stage 2 work starts only after EXP-001 reports, so the specification does not grow further ahead of evidence.

It does not test write actions, autonomous outreach, real customers, revenue impact or forecasting skill beyond the simulated data.

See [simulation design](simulation-design.md), [preregistration](preregistration.md) and the [results template](results.template.md).
