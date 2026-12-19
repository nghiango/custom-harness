# Execution lifecycle

The application controls transitions. The domain rejects every edge outside this table. Validate inputs before allocating a run. Invalid requests return diagnostics without launching a process.

| From | To | Required evidence |
| --- | --- | --- |
| CREATED | PREPARING | Valid effective configuration and compatible provider |
| PREPARING | EXECUTING | Resolved commit, unique managed worktree and prepared input manifest |
| EXECUTING | VERIFYING | Completed process, acceptable provider outcome and collected change set |
| VERIFYING | AWAITING_APPROVAL | All mandatory policies and independent checks pass on stable content |
| AWAITING_APPROVAL | APPROVED or REJECTED | Explicit human decision on the current report and snapshot |
| AWAITING_APPROVAL or APPROVED | VERIFYING | Observed drift or explicit recheck revokes prior evidence and approval |
| Any active pre-approval state | FAILED, CANCELLED or TIMED_OUT | Recorded error, cancellation or expired deadline as applicable |

Phase 1 and 2 stop at a separate terminal UNVERIFIED state from EXECUTING after successful inspection. No approval path exists from that state. Phase 3 removes this shortcut for new runs. Failure, timeout, cancellation and rejection require a new run. Never resume an interrupted execution implicitly.

## Snapshot and review protocol

1. Confirm expected detached HEAD, base and workspace identity. Inspect staged, unstaged, deleted and untracked files using NUL-delimited Git output. Reject unresolved indexes, unexpected commits, unsupported file types and empty changes. Include both rename endpoints in policy checks.
2. Hash a versioned, length-delimited manifest containing base, sorted relative paths, file modes, deletion markers and content digests including new binary files. Include index state separately. A display diff alone misses untracked content. Define the review surface as tracked and nonignored new files. Exclude ignored build products from integration. Reject ignored inputs in protected or governed locations and require a clean controlled build.
3. Before verification enforce scope and protected paths. Run mandatory commands in order. Record command ID, exit, duration, bounded logs and failure reason. Recompute the snapshot after each command. Drift or unreadable evidence fails the run.
4. Bind the report to the execution ID, snapshot, effective configuration and context fingerprints. Show the reviewer the complete change inventory and evidence. Require an explicit decision referencing the reviewed report digest. Record timestamp and optional self-declared reviewer label.
5. Under a run lock, recheck content and report before approval and every eligibility query. Invalidate on mismatch, preserve history and require fresh verification and approval. Missing or unreadable evidence blocks eligibility. Local comparisons cannot detect edits reverted between observations. Integration must independently match the reviewed snapshot. No automatic integration.

## Persistence

Use private runs/<generated-id>/ directories. Store sanitized task, effective-config.json, context-manifest.json and execution.json with schema version, attempt, timestamps, base, workspace, provider, version, model availability, state history and failures. Add bounded agent logs, changed-files.json, changes.diff, policy-results.json, verification.json, approval.json and report.json when available. Distinguish absent, truncated and complete evidence.

Write evidence first, then atomically replace the authoritative execution record from a sibling temporary file under a single-writer lock. Reject unsupported atomic publication. On restart surface incomplete records as interrupted and ineligible. Preserve artifacts for investigation. A failed write cannot authorize a transition.
