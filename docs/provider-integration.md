# Provider integration strategy

No native CLI has been inspected or certified in Phase 0. No flags, event schemas, sandbox defaults or authentication behavior are assumed.

## Application contract

CodingAgentPort declares capabilities and executes a request. Bootstrap selects the implementation from an authorized provider ID. The application compares required capabilities and control values with the declaration before starting work. A boolean sandbox flag alone cannot prove that the requested write roots and network policy are enforceable.

| Input | Contents |
| --- | --- |
| Request | Task intent, workspace reference, prepared context, required controls, optional preferences, deadline and cancellation signal |
| Result | Process completion, exit code if available, agent-reported outcome, elapsed duration, artifacts, failure and optional usage with source |
| Capability evidence | Provider, installed version, execution mode, supported limits and evidence source |

Assess noninteractive execution, structured output, model selection, session resumption, sandbox and permission controls, native skills, usage reporting and cancellation separately. Mark each supported, unsupported or unknown for the tested version. Unknown mandatory controls fail closed. Record explicitly permitted optional degradation. A successful exit with unknown agent outcome is never verification evidence.

## Adapter admission

1. For Codex in Phase 2, then Claude Code and Gemini CLI in Phase 5, inspect installed version and relevant help. Compare current official documentation. Record URLs, date, version, tested modes, control interactions, output formats and unsupported capabilities in an adapter note.
2. Verify exact arguments, working directory, environment, prompt transport, cancellation and malformed output handling with captured, sanitized fixtures. Avoid sensitive arguments and shell expansion. Revalidate changed versions before relying on mandatory controls.
3. Exercise shared contract cases with deterministic fakes. Require explicit opt-in for live smoke tests in disposable reviewed repositories. Do not initiate login or consume quota in normal builds.

## Context delivery

Select explicit reviewed Markdown in declared order. Resolve each reference against its own trusted root, label provenance and trust, hash bytes and deduplicate identical payloads while retaining source references. Count actual encoded payload bytes including separators. Reject over-budget mandatory content. Log permitted optional omissions. Reject conflicting structured mandatory rules. Escalate ambiguous prose for review because automatic semantic conflict detection is unreliable.

Record source IDs, digests, sizes, ordering, selection decisions, delivery method and observable acknowledgments. Distinguish prepared, supplied and confirmed observations. Model consumption is unknown. Expose selected SKILL.md libraries only through validated native discovery with controlled scope. Refuse mandatory selection if ambient skills cannot be constrained. Never auto-run supporting scripts.
