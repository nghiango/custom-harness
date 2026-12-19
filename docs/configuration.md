# Configuration contract

Proposed v1 MVP inputs. Phase 1 implements the subset needed for a fake run and rejects unsupported features. Later phases extend validation before enabling each field. The examples describe a Spring Boot target. Redis belongs to that target only.

## Maintainer-controlled project file

```yaml
version: 1
project: product-service
repository: /workspace/product-service
baseRefs: [main]
providers: [codex]
requiredCapabilities: [nonInteractive, sandboxControls]
allowedPaths: ["src/main/**", "src/test/**", pom.xml]
protectedPaths: [".github/workflows/**", "acceptance-tests/**", mvnw, ".mvn/**", pom.xml]
timeoutSeconds: 1200
documents: [architecture.md, coding-conventions.md]
verification:
  commands:
    - id: build-and-test
      executable: ./mvnw
      arguments: [clean, verify]
      timeoutSeconds: 600
```

## Untrusted task

```yaml
version: 1
id: TASK-001
title: Implement product caching
project: product-service
baseRef: main
provider: codex
requirements:
  - Cache product retrieval by ID for five minutes.
  - Invalidate cached products after updates.
acceptanceCriteria:
  - Integration tests demonstrate expiry and invalidation.
allowedPaths: ["src/main/**", "src/test/**"]
timeoutSeconds: 900
```

The project ID replaces task-supplied filesystem authority. Project documents resolve under the trusted profile directory. The task cannot pick a profile location. Approval is mandatory, attempts fixed at one and workflow fixed. Skills remain unavailable until native exposure is validated.

## Validation and resolution

Require all illustrated keys for these MVP inputs. Reject unknown or duplicate keys, aliases, custom tags, multiple documents, implicit type coercion, blank strings, empty required lists and repeated IDs. Allow empty document and protected lists. Require positive integer seconds within implementation bounds. Limit file size, nesting and list lengths before accepting data. IDs use ASCII letters, digits, hyphens and underscores, 1–64 characters. Require exact project match, listed provider and listed short branch name resolved under refs/heads. Reject ambiguous or invalid refs. Never evaluate arbitrary Git revision expressions.

Resolve harness defaults, trusted organization, trusted project, task and explicit runtime options in that order. Organization profiles arrive in Phase 4. Until then use one operator-selected trusted project file outside the checkout. Discovered repository files have no configuration authority.

| Category | Resolution |
| --- | --- |
| Roots, executables, environment, mandatory commands | Operator establishes trust roots. Trusted profiles add mandatory checks by unique ID. Reject conflicting definitions. Task and runtime cannot supply commands or replace roots. |
| Provider, base, access permissions and allowed paths | Intersect applicable allowlists. Require explicit project grants. Provider and base selections use the last permitted preference. Reject out-of-set selections and empty effective scope. |
| Protected paths, required capabilities, mandatory documents and gates | Union by stable identity. Deny wins over allow. Reject contradictory obligations and unavailable mandatory capabilities. |
| Time and context limits | Minimum of applicable ceilings. Project timeout caps agent wall time, task may shorten it. Each mandatory check has a separate trusted timeout. Require a finite trusted context byte ceiling before supplying documents. |
| Task content and presentation | Task owns intent and criteria. Runtime owns output format. Future optional preferences use last explicit permitted value. No null deletion. |

Start with case-sensitive repository-relative literal files and directory prefixes ending in /** only. Match path segments. Reject absolute paths, backslashes, traversal, empty segments, symlinks and unsupported wildcard forms. Require compatible filesystem semantics. Evaluate both sides of renames. In the example pom.xml remains protected even before task narrowing. The effective agent timeout is 900 seconds. A task setting approval to false fails as an unknown field.

Persist the resolved nonsecret input and source versions per run. Fingerprint deterministic UTF-8 JSON with sorted object keys, normalized unordered sets, ordered command arguments and explicit schema version. Exclude secrets from inputs. Record availability separately from null metrics. Parser limits, canonical encoding fixtures and the machine-readable schema require Phase 1 tests before freezing v1.
