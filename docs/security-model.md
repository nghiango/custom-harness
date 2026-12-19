# Trust model

## Operating envelope

One operator on a reviewed local host controls installation, trusted profiles, executable paths, run storage and repository selection. Review the base, Git configuration, hooks, filters, provider extensions and build chain before admission. Treat task text, repository instructions, generated changes, external documents and process output as untrusted even on admitted projects. Decline hostile repositories and multi-tenant use.

| Boundary | Control and remaining exposure |
| --- | --- |
| Workspace | Detached worktree per run, separate from original checkout. Git objects, refs and configuration remain shared. A child can still reach the original checkout with host permissions. |
| Process | Direct argument lists, deadlines, cancellation and best-effort descendant termination. A detached child may survive. Block approval if termination is uncertain. |
| Filesystem | Private operator-owned roots outside repositories for configuration and evidence. Reject links, escapes, unexpected file types and root overlap. Same-user writes and check/use races remain possible. |
| Network | Preserve native restrictions. Never grant broader access automatically. Host verification may reach the network. Require external enforcement or refuse a mandatory offline run. |
| Credentials | Allowlist environment variables per executable. Omit inherited tokens and agent sockets by default. Native authentication stays with the provider. Home directory access may still expose credentials. |

## Controls before execution

- Validate canonical roots and ownership, use generated run IDs and create directories exclusively. Recheck containment at access and cleanup. Never follow task-selected executable paths. Reject unsafe option-like values and use argument separators where supported.
- Use a trusted Git binary and controlled configuration. Disable unneeded hooks and external diff helpers. Account for filters and repository-local configuration before checkout. Refuse unsupported submodules, linked paths and ambiguous path encodings.
- Require native controls for the requested operation. Text guidance cannot enforce tool restrictions. Untrusted instructions may redirect a model. Only supply reviewed sources necessary for the task.
- Drain both streams with bounded retained output, mark truncation, sanitize terminal controls and redact known secrets before persistence. Avoid raw prompts and environment dumps. Restrict access to diffs and logs. Redaction is incomplete.

## Verification and retention

Scope checks detect changes after execution. They cannot prevent reads, transient edits or exfiltration. Protect acceptance tests, build definitions, wrappers and verification configuration. Validate trusted executable identity before running. A protected wrapper can still execute generated code. Run only reviewed local workloads under acceptable host privileges. If stronger isolation is mandatory, fail closed until an OS or container boundary exists.

Preserve failed and unreviewed worktrees. Cleanup requires explicit selection, proof of managed ownership and review of all remaining content including ignored files. Refuse dirty or ambiguous removal. Never force, prune unrelated worktrees or remove audit records as a side effect. Define retention and disk quotas before unattended use.
