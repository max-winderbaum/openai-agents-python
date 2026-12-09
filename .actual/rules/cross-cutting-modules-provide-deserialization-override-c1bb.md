---
version: 2
name: cross-cutting-modules-provide-deserialization-override-c1bb
description: "Standard Library JSON Serialization for Persistence, Messaging, and State Envelopes: Modules Provide Deserialization Override Hooks Session"
metadata:
  actual:
    adr_id: c1bb21aa-18cd-4180-ad54-117df9388781
    status: accepted
    candidate_group_id: 3916889a-783c-46e5-9122-16eb2a221d0b
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/**
      - .github/scripts/**
      - examples/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library JSON Serialization for Persistence, Messaging, and State Envelopes: Modules Provide Deserialization Override Hooks Session

Scope: applies to `.agents/skills/**`, `.github/scripts/**`, `examples/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Session storage backends, message filters, and persistence adapters serializing history data.
- Protocol adapters, inter-process communication channels, and websocket handlers exchanging structured envelopes.
- Diagnostic probes, configuration handlers, and runtime metadata export routines.

### Rules

- **R-C1BB21AA-001** MAY: Modules MAY provide deserialization override hooks in session storage abstractions to support custom decoding schemas while maintaining backward compatibility with standard JSON-encoded payloads.

### Verify

- Discover and run the project test suite covering serialization, session persistence, and message encoding.
- Discover and execute static analysis checks to verify correct exception handling around serialization calls.

**Accept when:**

- All test suites covering session persistence, protocol encoding, and data transformation pass without unhandled decoding errors.
- Static analysis checks confirm that parsing operations include appropriate exception handling around deserialization routines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites verifying session persistence, message formatting, and protocol serialization.
- Verified by: Peer code review ensuring proper error handling and normalization around serialization boundaries.
- Violation handling: Code submissions that introduce unapproved third-party serialization libraries or omit error handling around decoding operations must be rejected during review.
- Violation handling: Continuous integration pipelines fail when serialization tests encounter unhandled decoding exceptions.
- Exception process: Teams requiring non-standard serialization libraries or binary formats must submit an architectural exception proposal supported by throughput benchmarks and schema management strategies.
</enforcement>
