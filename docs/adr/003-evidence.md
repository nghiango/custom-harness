# ADR 003 — Local records and snapshot-bound decisions

Proposed for Phases 1 through 3.

Exit status alone cannot establish correctness. Keep one writer per run, a versioned filesystem record with transition history and separate evidence files. Bind later verification and approval to content using SHA-256 fingerprints and recheck before relying on either.

This avoids a database for local use. Files cannot authenticate a reviewer or resist a malicious same-user writer. A snapshot comparison misses transient edits. Revisit immutable snapshots, authenticated storage and transactions before shared execution.
