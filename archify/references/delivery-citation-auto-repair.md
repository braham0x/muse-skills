# Citation auto-repair detail

Full contract for the one automatic repair `finalize` may make, summarized in
[Failed finalize and candidate repair](delivery-contract.md#failed-finalize-and-candidate-repair).
Open this when `autoRepair` appears in a receipt or a citation range is rejected.

When every diagnostic from the first embedded validation is
`repository-evidence/line-out-of-range`, `finalize` may narrow an existing
citation's `end_line` to the last line of its pinned file and retry the complete
gates once. The start line must already exist in that nonempty file; the source
path, revision, start, and all other authored content stay unchanged. Automatic
repair requires the original bytes to match `JSON.stringify(parsed, null, 2)`
plus one LF exactly. Other formatting, a BOM, CRLF, or number spellings that
would change on parsing and serialization require author repair, so reserialization
cannot change unrelated bytes or numeric precision. Missing files, invalid starts,
and mixed failures also require author repair. This only bounds
the cited range; it does not establish or correct the cited fact. `autoRepair`
records the changed ranges and original/repaired hashes in both receipts. A
passing retry keeps the repaired candidate. Any later failure or exception
attempts a byte-for-byte restore, guarded by the repaired candidate's identity
and bytes, and invalidates only that retry's current-delivery sidecar. External
edits are preserved and a returned receipt reports `restore-failed` if recovery
cannot safely complete. Failure diagnostics and `specification` describe the
checked retry; `autoRepair.outcome` states whether the original was restored.
Thrown exceptions remain command failures and may leave the last persisted
receipt at an earlier stage; only a completed passing command is a handoff.
