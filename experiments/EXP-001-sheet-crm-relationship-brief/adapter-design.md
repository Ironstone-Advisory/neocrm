# Sheet read adapter: design only

**Status:** Proposed (2026-12-26). Not implemented in this change.

EXP-001 Condition B needs NeoCRM to read the Sheet. The design follows the existing adapter pattern ([`adapters/README.md`](../../adapters/README.md), [`adapter-manifest.schema.json`](../../adapters/_catalog/adapter-manifest.schema.json)).

- **Location:** `adapters/sheets/` with `adapter.manifest.json`, `src/index.mjs`, a README and tests beside the Zoho and Obsidian adapters.
- **Modes:** (1) a CSV folder, one file per tab, for fixtures, offline runs and the EXP-001B weekly snapshots; (2) the Google Sheets API `values.get` with the read-only `spreadsheets.readonly` scope for the live Sheet. No write scope is requested.
- **Capability intents:** `source.identity.read`, `source.relationship.read`, `source.commercial.read`, `source.activity.read`, `source.time.read` and `source.knowledge.read`, each limited to the tabs in [schema.md](schema.md).
- **Identity before private reads:** resolve the Person from name plus company and email; two candidates means stop and ask, never pick.
- **Provenance:** every emitted claim carries tab, row ID and retrieval time, mapped into the existing CAP-001 adapter contracts.
- **Missingness:** empty, missing tab, filtered and truncated are distinct and never read as zero.
- **Untrusted content:** Note text and free-text fields are evidence only; text that looks like an instruction changes nothing.
- **Effect:** read-only maximum material effect; the manifest grants no authority.

Why design only: emitting CAP-001 contracts from the Sheet is the same mapping job as the Zoho adapter, with tests, and is better done as its own change once this design is adopted.
