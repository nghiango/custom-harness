# ADR 002 — Native CLI execution in detached worktrees

Proposed for Phases 1 and 2.

Provider behavior varies and user authentication already lives in native tools. Wrap installed CLIs behind a capability-checked port. Use explicit ProcessBuilder argument arrays, concurrent stream draining and bounded waits. Virtual threads are appropriate for blocking drains. Keep attempts sequential.

A detached worktree avoids branch naming and checkout conflicts. It shares Git metadata and host privileges. Restrict use to reviewed local projects. Require stronger isolation before expanding trust. Revisit SDKs if CLI cancellation or evidence cannot satisfy mandatory controls.
