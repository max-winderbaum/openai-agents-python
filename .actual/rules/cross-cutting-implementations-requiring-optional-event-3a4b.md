---
version: 2
name: cross-cutting-implementations-requiring-optional-event-3a4b
description: "Adoption of abc Module for Tracing Interface Contracts: Implementations Requiring Optional Event Observation Provide"
metadata:
  actual:
    adr_id: 3a4b6a96-f266-4bfa-928b-20db0f30753d
    status: accepted
    candidate_group_id: dae620c7-f4db-4681-9c4c-b3bc4bcc6b3b
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# Adoption of abc Module for Tracing Interface Contracts: Implementations Requiring Optional Event Observation Provide

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Telemetry contracts, span models, trace handlers, and processor interfaces within the tracing architecture.
- Custom telemetry processors, span collectors, and trace exporters integrating with runtime execution workflows.

### Rules

- **R-3A4B6A96-001** MAY: Implementations requiring optional event observation MAY provide default non-abstract hook methods on tracing processor base contracts to allow selective override by subclasses.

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
