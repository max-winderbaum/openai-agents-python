---
version: 2
name: cross-cutting-components-encoding-cryptographic-keys-p-348a
description: "Adoption of Standard-Library base64 Module for Binary Data Serialization: Components Encoding Cryptographic Keys Persistent Envelope"
metadata:
  actual:
    adr_id: 348a3866-3f90-4411-a0e4-e49217dbcf8a
    status: accepted
    candidate_group_id: 0e3fcd1c-f08c-43c8-9d00-598797dee0f3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .github/scripts/**
      - examples/basic/**
      - examples/realtime/**
      - examples/sandbox/**
      - examples/tools/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of Standard-Library base64 Module for Binary Data Serialization: Components Encoding Cryptographic Keys Persistent Envelope

Scope: applies to `.github/scripts/**`, `examples/basic/**`, `examples/realtime/**`, `examples/sandbox/**`, `examples/tools/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All components serializing raw binary media into JSON payloads, data URLs, or WebSocket frames.
- All components serializing cryptographic keys and encrypted session storage envelopes into string formats.

### Rules

- **R-348A3866-001** MUST: Components encoding cryptographic keys or persistent envelope tokens that may appear in identifiers MUST use URL-safe base64 encoding functions.

### Verify

- Discover the repository test runner from project configuration and execute tests covering binary encoding and decoding routines.
- Discover the project static analysis and linting configuration to verify standard library usage rules across boundary modules.

**Accept when:**

- All static analysis checks and test suites pass with zero unresolved binary encoding or serialization errors.
- Binary media transfers and session encryption routines consistently use the standard-library base64 functions across all text boundary interfaces.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated linting and static analysis rules verifying standard module imports for binary-to-text transformations.
- Verified by: Mandatory peer code review for all new multimodal data ingestion and session persistence pipelines.
- Violation handling: Flag non-compliant imports and custom encoding routines during automated integration checks.
- Violation handling: Block pull request merge until binary data serialization complies with standard library base64 conventions.
- Exception process: Submit an architectural variance request detailing throughput benchmarks and profile data demonstrating standard library limitations.
- Exception process: Obtain approval from the technical architecture review team before introducing alternate serialization modules.
</enforcement>
