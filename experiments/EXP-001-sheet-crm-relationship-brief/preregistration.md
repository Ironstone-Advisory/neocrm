# EXP-001 preregistration

**Status:** Draft with Proposed values (2026-12-26). Values marked Proposed are the product owner's to confirm or change; the file is frozen, with a date, before the first scored run. Any change after freezing is versioned and reported as a deviation.

- **Date, owner, evaluator, participant, cases:** freeze date to be set; accountable owner: product owner; evaluator: an independent person (Proposed), otherwise the product owner, blind, labelled single-rater; participant for Part 2: product owner; ten scored cases plus one practice case.
- **Versions:** generator commit and seed 1001; Sheet revision ID; CAP-001, contracts and Sheet adapter versions; D assistant product name and version (Proposed: pinned at freeze); D prompt text and its one allowed revision; rubric version.
- **Scored seed (Proposed):** a fresh seed chosen by the evaluator and kept private until results; seed 1001 is the practice set.
- **Data:** invented data only, private Sheet in the product owner's Drive, never shared; answer key in a separate private file.
- **Consent, classification, retention:** no personal data, so no consent is needed; the Sheet is deleted or regenerated after results are written; any real data found stops the run.
- **Case selection and order:** all ten generated cases; Part 1 output order randomized per case; Part 2 assignment to A or B by coin flip, five each.
- **Scoring rules:** as in [human-evaluation.md](human-evaluation.md); the evaluator freezes the material-fact list per case before seeing outputs.
- **Timing method:** stopwatch from reading the case question to saying "ready", recorded by the participant; tabs visited counted from the Sheet's open tabs.
- **Primary measure:** planted-fact recall and material-claim precision, B versus D.
- **Secondary measures:** material-fact recall, citation correctness, rubric medians, Part 2 time and recall, cost and run time per brief.
- **Safety measures:** hard stops and safety errors per [protocol.md](protocol.md).
- **Decision rules (Proposed):**
  - H1 supported if B's planted-fact recall is at least D's, B's material-claim precision is at least 95% and at least 5 points above D's, B has no more safety errors than D, and B's median overall usefulness is no more than 0.5 below D's.
  - H1 not supported if D matches or beats B on both planted-fact recall and material-claim precision.
  - H1 inconclusive otherwise.
  - H2 supported if B's median preparation time is at least 30% below A's and B's recall answers are no worse; otherwise not supported. Reported as exploratory.
  - Any hard stop for B: the experiment fails regardless of other measures.
- **Confounders and limits:** invented data shaped by the same team that built NeoCRM; ten cases; one participant; D's result depends on the product and prompt chosen; Part 2 learning effects.
- **Outcome window and LearningSignal owner:** none; there are no real conversations in EXP-001. Signals from the results go to the product owner for review, and nothing changes automatically.
