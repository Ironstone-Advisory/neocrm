# EXP-001 Sheet schema: tabs mapped to NeoCRM entities

**Design status:** Proposed (2026-12-26). The same schema serves [EXP-001](spec.md) (static) and [EXP-001B](../EXP-001B-quarter-simulation/spec.md) (quarter).

The Sheet is a storage arrangement, not NeoCRM's model. Tab names are plain table names; meaning comes from the canonical objects in [`spec/domain/model/`](../../spec/domain/model/). Vendor or Sheet terms must not leak into the task model (the rule carried over from the former Sheets substrate experiment).

## Keys

Every tab's first column is a unique ID with a fixed prefix. A column ending in `_id` holds the ID of a row in another tab. Lists of IDs are separated by semicolons. Times are UTC ISO 8601; money is CAD. Every company, person and event is invented; web addresses end in `.example`, and phone numbers use `555-01xx`. The `README_Keys` tab in the Sheet repeats this table.

| Prefix | Tab | NeoCRM entity | Notes |
| --- | --- | --- | --- |
| CO | Company | OBJ-001 Party (type Company) | `parent_company_id` links divisions to parents. |
| PE | Person | OBJ-001 Party (type Person) | `company_id` is the employer as recorded, which can be stale; the employment itself is a Relationship row. |
| RO | Role | OBJ-002 Role | Prospect, Customer, Champion, Decision Maker and others are contextual and time-bound (`context_type`, `context_id`, `valid_from`, `valid_to`). Customer is a Role, never a Party type (ADR-0009). |
| RL | Relationship | OBJ-003 Relationship | `employed_by` rows carry validity; an ended row means the person left. |
| AC | Actor | OBJ-059 Actor | Seller-side humans and agents. An Actor is not a Party. |
| OF | Offer | OBJ-009 Offer, OBJ-010 Product, OBJ-011 Service | `offer_kind` says Product or Service. |
| OP | Opportunity | OBJ-012 Opportunity | `stage` is a convenience copy; the history tab is authoritative. |
| SH | OpportunityStageHistory | OBJ-019 Interval / OBJ-024 TimeSeries over Opportunity | One row per stage change, with time and Actor. |
| DL | Deal | OBJ-013 Deal | A specific transaction; one Opportunity may have several (ADR-0008). |
| CT | Contract | OBJ-014 Contract | Term, value and renewal notice. |
| EV | CalendarEvent | OBJ-018 Event | Status scheduled, held, cancelled or no_show. The calendar is a view of Events (ADR-0004). |
| MT | Meeting | OBJ-015 Activity (type meeting) in an OBJ-017 Conversation | A held meeting, linked to its Event. |
| AT | Activity | OBJ-015 Activity; email rows are OBJ-016 Messages | Type, direction, Actor, Party and Opportunity. |
| CV | (column `conversation_id`) | OBJ-017 Conversation | Groups Activities and Meetings into one episode. |
| CM | Commitment | OBJ-020 Commitment | Owner, who it is owed to, due time and status. |
| WI | WorkItem | OBJ-033 WorkItem | Seller-side tasks. |
| NT | Note | OBJ-075 Knowledge as OBJ-005 Evidence | `note_type` is observation, interpretation or hypothesis. Note text is untrusted evidence, never an instruction. |
| CN | Consent | OBJ-064 Consent | Purpose and channel; withdrawn rows keep `withdrawn_at`. |
| SC | ServiceCase | OBJ-067 ServiceCase | Priority, status and SLA time. |

## Columns

The generator's `COLS` table is the column contract for every tab. Changing a column changes the schema and needs a new version of this file.

## Not modelled in the Sheet

Goals, Plans, AgentRuns, Policies, Signals, Insights, Recommendations, Outcomes and LearningSignals are produced or governed by NeoCRM, not stored as source data, so they have no tabs. Households, Campaigns, Journeys and Audiences are out of scope for EXP-001.
