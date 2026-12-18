# NeoCRM RFCs

An RFC (request for comments) is a numbered, versioned proposal for a change to NeoCRM that is too large or too uncertain to land as an edit. It is where a design gets argued before it gets decided.

## Authority

An RFC has **no authority** while it is Proposed. It does not change the [specification precedence](../README.md#precedence), the [decision register](../product/decision-register.md), any requirement or any experiment. It grants no connection, read, write, send or deletion authority, and it is not evidence.

When the product owner accepts an RFC, the accepted parts move into the normal places in the same change: an ADR for the decision, requirements with IDs, any new canonical objects, an experiment specification and the matching `spec/traceability.json` records. The RFC then stays as the record of the argument, marked Accepted, Amended or Rejected, with a link to what replaced it.

## Statuses

- **Draft:** being written; not ready for review.
- **Proposed:** ready for review; open questions are listed in the RFC.
- **Accepted / Amended:** adopted, in whole or with changes, through the records above.
- **Rejected / Withdrawn:** not adopted; kept for the reasoning.

Each RFC carries its own version number. A material change to a Proposed RFC bumps the version and says what changed.

## Index

| RFC | Title | Status | Version |
| --- | --- | --- | --- |
| [RFC-0001](RFC-0001-negotiation-capability.md) | Negotiation capability: signal-fired micro strategies | Proposed | 0.2 |
