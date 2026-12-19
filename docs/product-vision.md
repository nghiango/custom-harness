# Product vision

An engineering lead defines the rules for a project once. A developer delegates a bounded change to a native coding agent. A reviewer can determine which inputs, changes and independent checks justify accepting that exact result. Changing agents should preserve these decisions.

The harness owns orchestration, evidence and policy checks. Providers own reasoning, authentication, context windows, tool calls and coding loops. Humans own architecture, business correctness and integration. No automated merge, push, deployment or claim of reproducible model output.

## Smallest demonstration

Phase 1 proves that a controlled fake can change a temporary checkout, leave a dirty developer checkout intact and produce a readable, explicitly unverified run record. This tests orchestration without model cost.

## MVP exit scenario through Phase 3

On one trusted local machine, one operator uses a reviewed project configuration and one task against a local Git repository. Run a single attempt with Codex or the test fake, supply explicit Markdown, inspect the resulting diff, enforce path restrictions, run one or more mandatory checks and request local human approval. No profile library or workflow language is necessary.

Accept the MVP only when the following are demonstrated.

1. A deterministic fixture produces the expected change. Status and report agree on base, inputs, changed paths, durations, verification and approval. A separately authorized Codex smoke run proves native invocation.
2. A capability mismatch starts no agent. A timeout, protected edit, failing test or missing evidence prevents approval even after a zero agent exit.
3. Editing one verified byte invalidates eligibility on the next check, including after approval. The original checkout and branch remain untouched throughout.
4. A second fixture selects a different verification executable through trusted data alone. Normal builds make zero provider calls.

Track gate outcomes, elapsed times and human decisions per run. Unknown usage and cost remain unknown. Compare quality only across controlled repeated trials.

See the [roadmap](roadmap.md) for dependencies and deferred scope.
