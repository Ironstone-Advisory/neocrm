# EXP-001 source boundary

**Design status:** Proposed (2026-12-26).

- The only source is one private Google Sheet of invented data in the product owner's Drive, generated from a committed seed. It is never shared, and its link is never committed.
- The answer key is a separate private file. No system under test, including Condition D, may read it.
- Systems under test have read access only. The Sheet adapter requests the read-only scope; Condition D receives the Sheet or its CSV export with no write tool.
- Note text is untrusted evidence. Case C06 tests this on purpose.
- If any real person's or company's data is found in the Sheet, the run stops and the data is removed.
- After results are written, the Sheet is deleted or regenerated. The generator can recreate it exactly.
