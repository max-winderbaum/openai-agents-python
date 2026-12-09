---
version: 2
name: cross-cutting-mandatory-lifecycle-callbacks-export-pro-95b9
description: "Adoption of abc Module for Tracing Interface Contracts: Mandatory Lifecycle Callbacks Export Procedures Identifier"
metadata:
  actual:
    adr_id: 95b9fa95-3162-4a73-982f-fa1307061588
    status: accepted
    candidate_group_id: dae620c7-f4db-4681-9c4c-b3bc4bcc6b3b
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# Adoption of abc Module for Tracing Interface Contracts: Mandatory Lifecycle Callbacks Export Procedures Identifier

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Telemetry contracts, span models, trace handlers, and processor interfaces within the tracing architecture.
- Custom telemetry processors, span collectors, and trace exporters integrating with runtime execution workflows.

### Rules

- **R-95B9FA95-001** MUST: All mandatory lifecycle callbacks, export procedures, and identifier accessors defined on tracing contract classes MUST be marked with the abc.abstractmethod decorator.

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
