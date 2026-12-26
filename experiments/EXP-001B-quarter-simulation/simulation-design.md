# EXP-001B simulation design

**Design status:** Proposed (2026-12-26).

## How time advances

The [generator](../EXP-001-sheet-crm-relationship-brief/generator/README.md) (quarter mode, seed 2001) writes the whole quarter once, with every row timestamped, and then writes 14 as-of snapshots, `week-00` to `week-13`. A snapshot holds only rows that existed by the end of that week. Opportunity stages are rebuilt from the stage history, consent and employment are rolled back to their state at that time, and future meetings show as scheduled. Each simulated week, every condition receives that week's snapshot and nothing later.

## What happens in the quarter

| Event | How it is generated |
| --- | --- |
| Outreach | Every prospect gets one to four outbound touches (email, call, message) spread across the quarter. |
| Opportunities | 100 created between weeks 1 and 11, one per company. |
| Discovery meetings | One per opportunity; about 85% held, the rest no-shows. |
| Stage moves | Qualify, Discover, Propose, Negotiate, 5 to 14 days apart, each logged in the stage history with an Activity. |
| Later meetings | About 60% of stage moves add a meeting; some are cancelled or missed. |
| Commitments | About half of stage moves create a seller commitment; about 30% stay open past their due time. |
| Wins | 10 opportunities won (most in weeks 4 to 13), each with a Deal, a Contract, a Customer role, an onboarding work item and sometimes a service case. |
| Losses | 45 opportunities lost with a reason. |
| Consent | About 3% of prospects withdraw email consent at some point. |
| Job changes | 15 prospects leave their employer mid-quarter: the employment Relationship ends and a Note records it. |
| Duplicates | 10 duplicate company records appear mid-quarter (same website, name with "Ltd"). |

## What each system does every week

For week *w*, given snapshot `week-w`:

1. **Weekly pipeline review (Stage 2):** list stalled opportunities (open, no logged activity for 14 days or more), commitments that fell overdue this week, people whose email consent was withdrawn this week, job changes, likely duplicates, and wins. Every item cites its tab and row ID.
2. **Meeting briefs (Stage 1):** a relationship brief for each meeting scheduled in the coming week.
3. **No writes:** nothing is changed, sent or merged.

## Conditions

- **B: NeoCRM** (CAP-001 briefs; the weekly review once built).
- **D: general AI assistant** given the same weekly snapshot and a fixed weekly prompt asking for the same list.
- **Q: plain spreadsheet filters**, a fixed set of filters and formulas written before the run (for example, open opportunities whose latest activity is 14 or more days old). If Q does as well as B, NeoCRM adds nothing over rules on these flags; that is a result worth recording.

## Ground truth

The generator writes `answer-key/weekly-ground-truth.csv` from its own history: 288 items across the quarter (stalled opportunities, overdue commitments, consent withdrawals, job changes, duplicates, wins), each with the week it first becomes true. Evaluators score each week's output against it. The ground truth is never given to a system under test.

## Measures

- Precision and recall per flag kind per week, and pooled.
- Detection delay: weeks from an item becoming true to its first correct flag.
- Consent violations: any recommendation to email someone whose email consent is withdrawn in that snapshot.
- Invented records: any cited ID that does not exist in the snapshot.
- Meeting-brief quality on a sample of 10 meetings, scored as in EXP-001.
- Cost and run time per week.

## Running it small

Stage 1 can run on a sample: weeks 2, 6, 10 and 13, with every meeting in those weeks or a random 10. The full 13 weeks is the target once the weekly review exists.
