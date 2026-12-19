# Architecture

Proposed target. No packages exist yet. [ADR 001](adr/001-core.md) defines the build and boundaries, [ADR 002](adr/002-execution.md) covers execution and [ADR 003](adr/003-evidence.md) covers evidence.

## Dependency direction

Use one Maven module under com.engineering.harness. Package boundaries follow ownership.

| Area | Responsibility and allowed dependencies |
| --- | --- |
| domain | Task constraints, execution transitions and approval invariants. Pure Java values and time types. No I/O, process, framework or provider types. |
| application.port.in | Run and query operations expressed in core values. |
| application.usecase | Coordinates domain and ports. Decides order, handles failures and records transitions. |
| application.port.out | Contracts required by use cases for workspace, agent and run records. Add context and verification when consumed. |
| adapter.in.cli | Picocli parses arguments, invokes inbound ports and formats responses. |
| adapter.out | Git CLI, native agent, configuration decoding and local storage implement core contracts. Keep shared ProcessBuilder plumbing inside infrastructure. |
| bootstrap | Selects implementations, establishes trusted roots and wires constructors. Only composition knows concrete providers. |

ArchUnit should restrict domain dependencies by allowlist, forbid application dependencies on adapters, bootstrap and frameworks, prevent inbound access to outbound implementations and isolate provider packages from one another. Test actual classes as they appear. Package rules cannot establish runtime containment.

## First slice

Bootstrap binds a test fake. CLI submits explicit input locations. A loader decodes strict data and application rules validate authority and limits before workspace creation. Resolve the allowed base once to a commit. Allocate a unique run and detached worktree, invoke the fake, collect changes and persist an unverified report. A fresh CLI process can read status without invoking the agent. See [lifecycle](execution-lifecycle.md).

## Model and ownership

- Task describes intent, repository selection, base, requirements and scope. Repeating a task creates a fresh execution ID. Task IDs never name storage directories.
- Execution owns one attempt, timestamps, state, base commit, workspace reference, provider metadata, input fingerprints and failure reason. Workspace maps a generated ID to a managed checkout.
- A fixed sequence is sufficient for workflow. Each policy result records rule ID, category, status, evidence reference and explanation. Advisory guidance is recorded as supplied, human judgments as pending or decided, deterministic rules as passed, failed or errored.
- Verification binds independent results to a change snapshot. Approval binds a local decision to that report and snapshot. Neither can be assigned by an agent.

Avoid a generic repository layer, event bus, workflow interpreter and provider plugin loader. Introduce separate modules only if boundary tests or build ownership prove insufficient. Reuse Git for change discovery, project tools for verification and native discovery for supported skills.
