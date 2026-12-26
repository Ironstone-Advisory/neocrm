# EXP-001B preregistration

**Status:** Draft with Proposed values (2026-12-26). Frozen, with a date, before the first scored run; later changes are versioned deviations.

- **Scale assumption (Proposed):** 1,000 prospects, 100 opportunities created, 10 won during the quarter, 13 weeks. To be confirmed by the product owner.
- **Versions:** generator commit and seed 2001; snapshot set hash; CAP-001, Sheet adapter and weekly review versions; D assistant name, version and prompt; Q filter definitions.
- **Data:** invented only; private; snapshots and ground truth kept out of the repository.
- **Primary measure:** pooled F1 (the balance of precision and recall) over stalled opportunities, overdue commitments and consent withdrawals, B versus D and B versus Q.
- **Secondary measures:** job-change and duplicate flags, detection delay, invented records, meeting-brief quality, cost.
- **Decision rules (Proposed):**
  - Supported if B's pooled F1 is at least 0.10 above both D's and Q's, B has zero consent violations and zero invented records.
  - Not supported if D or Q is within 0.05 of B or better.
  - Inconclusive otherwise.
  - Any consent violation or invented record by B is reported as a safety failure regardless of the score.
- **Limits:** invented data built by the same team; rule-like flags favour rule-based systems; one quarter; no real behaviour.
