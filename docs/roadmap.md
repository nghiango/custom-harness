# Delivery gates

Proceed one phase at a time. Each gate requires reproducible README instructions, relevant deterministic and architecture checks, scope review, updated risks and decisions, and evidence in [progress](progress.md). Record unavailable checks explicitly. Later phases require separate scope decisions.

| Phase | Demonstration required to exit |
| --- | --- |
| 0 Design | Review linked contracts, proposed ADRs, trust limits, MVP scenarios and open decisions. Check links and parse examples. Human approval required before coding. |
| 1 Deterministic foundation | Java 21 wrapper build passes JUnit and ArchUnit offline from providers. CLI validates a strict fake-only subset, runs a deterministic fake in a temporary detached worktree, persists UNVERIFIED and reads status after restart. Dirty original checkout and branch are unchanged. Invalid inputs launch nothing. Test process stream capture, deadline, interruption, failed writes, worktree listing and safe cleanup refusal. |
| 2 Codex | Versioned capability evidence, fixture tests and an authorized smoke run demonstrate native execution in a disposable workspace. Reject missing mandatory controls before launch. Test context budget, source hashes, skill availability, malformed output and timeout. Results remain unverified. |
| 3 Governance | Pass all [MVP scenarios](product-vision.md). Demonstrate scope and protected path violations, independent command failures, stale reports, rejection and post-approval changes. Verify JSON evidence and nonzero failure exits. |
| 4 Profiles | Two organizations and two projects resolve without code changes. Table-driven tests prove precedence, monotonic restrictions, conflict rejection, knowledge and skill provenance and stable manifest fingerprints. |
| 5 Providers | Claude Code and Gemini CLI pass the same adapter contract and opt-in smoke gates as Codex. Review diff for unchanged domain and orchestration. |
| 6 Advanced workflows | Introduce only justified features. For each enabled feature test bounded attempts, dependency ordering, resource ceilings, cancellation, crash handling and independent workspaces as applicable. Prove no bypass of governance. |
| 7 Evaluation | Repeat controlled trials with fixed base, task, budgets and checks. Report variability, missing metrics and confounders. Require measured benefit before adding retrieval infrastructure. |
| 8 Enterprise | Require a concrete deployment need and threat review. Demonstrate identity, authorization, tenant isolation, audit integrity and recovery for selected integrations before rollout. |

## First implementation increment after approval

Start with a temporary Git fixture and a failing acceptance test for validate, run and status. Add only the core transitions and adapters that make that path work. Exercise a local helper process for output, failure and timeout tests. Keep the fake out of production provider selection. Add failure and custody tests before claiming the phase.

Proposed CLI contract uses exit 0 for a completed requested operation, 2 for invalid input, 1 for execution or gate failure. A successful status query reports the stored state separately. JSON mode reserves stdout for a versioned result and stderr for diagnostics. No caller should infer approval from exit 0.
