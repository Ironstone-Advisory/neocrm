# Invented CRM data generator

**Status:** Proposed (2026-12-26).

`generate-crm-sheet-data.mjs` writes one CSV per Sheet tab, following [schema.md](../schema.md), plus an `answer-key/` folder. It uses Node built-ins only and a seeded random number generator, so the same mode and seed always give the same files. Every company, person and event is invented from fixed word lists; any match with a real organization or person is coincidence.

```sh
node experiments/EXP-001-sheet-crm-relationship-brief/generator/generate-crm-sheet-data.mjs --mode static --out <dir>
node experiments/EXP-001-sheet-crm-relationship-brief/generator/generate-crm-sheet-data.mjs --mode quarter --out <dir>
```

Write output outside the repository. Do not commit generated CSVs or the answer key: the answer key must stay away from every system under test.

| Mode | Seed | Use | Approximate rows |
| --- | --- | --- | --- |
| `static` | 1001 | EXP-001 snapshot at 2026-12-15 | 41 companies, 120 people, 31 opportunities, 302 activities, 47 calendar events, 20 meetings, 77 commitments, 38 notes, 121 consent rows, 10 cases with planted facts |
| `quarter` | 2001 | EXP-001B, 4 Jan to 2 Apr 2027 | 410 companies, 1,000 prospects, 100 opportunities (10 won, 45 lost), 2,645 activities, 196 calendar events, 159 meetings, 288 weekly ground-truth items |

Quarter mode also writes `snapshots/week-00` to `week-13`: each folder is the Sheet as it stood at the end of that week, with later rows removed and stages, consent and employment rolled back to that time. Systems under test read one snapshot per simulated week.

To load a run into Google Sheets, put each tab's CSV in its own tab of a new private spreadsheet, plus a `README_Keys` tab with the key table from the schema.
