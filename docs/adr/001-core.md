# ADR 001 — One Java module with tested boundaries

Proposed for Phase 1.

The first operator needs a local CLI. Use Java 21, Maven Wrapper with pinned distribution and checksum, Picocli, Jackson YAML and JSON, SLF4J with a simple stderr backend, JUnit 5 and ArchUnit. Prefer hand-written fakes. Use Mockito for interactions only when clearer.

Constructor wiring avoids a container. One artifact makes local installation simple but package boundaries rely on tests. Revisit multiple modules if dependency leakage persists. Keep stdout available for machine output.
