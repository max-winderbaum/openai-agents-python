---
version: 2
name: cross-cutting-core-telemetry-interfaces-abstract-contr-17bc
description: "Adoption of abc Module for Tracing Interface Contracts: Core Telemetry Interfaces Abstract Contract Definitions"
metadata:
  actual:
    adr_id: 17bc389c-4e42-4ec6-ad27-bc49c2d7f97c
    status: accepted
    candidate_group_id: dae620c7-f4db-4681-9c4c-b3bc4bcc6b3b
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# Adoption of abc Module for Tracing Interface Contracts: Core Telemetry Interfaces Abstract Contract Definitions

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Telemetry contracts, span models, trace handlers, and processor interfaces within the tracing architecture.
- Custom telemetry processors, span collectors, and trace exporters integrating with runtime execution workflows.

### Rules

- **R-17BC389C-001** MUST: Core telemetry interfaces and abstract contract definitions within the tracing architecture MUST subclass abc.ABC from the standard library to establish explicit contract boundaries.

### Verify

- Discover and run the repository test suite for tracing processor and span contract validation.
- Discover and execute static type analysis and abstract class instantiation checks across telemetry modules.

**Accept when:**

- All concrete subclasses of abstract tracing contracts instantiate without raising errors for missing abstract methods.
- Static type analysis and test suites confirm adherence to abstract base class signatures across telemetry implementations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static type analysis ensuring subclasses implement all abstract members.
- Verified by: Automated unit tests validating processor lifecycle hook invocation and error resilience.
- Violation handling: Pull requests with uninstantiable or non-compliant abstract subclasses fail continuous integration verification.
- Violation handling: Architectural review rejections for tracing extensions that bypass abstract base contracts.
- Exception process: Exceptions for non-standard telemetry collectors require formal architectural review and documented fallback safety mechanisms.
</enforcement>
