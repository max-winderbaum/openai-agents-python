---
version: 2
name: cross-cutting-application-request-handlers-connection-0e9e
description: "Adopt Uvicorn as Standard ASGI Server Runtime: Application Request Handlers Connection Lifecycles Not"
metadata:
  actual:
    adr_id: 0e9ea6e2-ef70-4e7a-ab1e-307099c38463
    status: accepted
    candidate_group_id: 75840400-8507-40e7-bb84-b3944cea6f88
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/live/app/**
      - examples/mcp/manager_example/**
      - examples/realtime/twilio/**
---

# Adopt Uvicorn as Standard ASGI Server Runtime: Application Request Handlers Connection Lifecycles Not

Scope: applies to `examples/live/app/**`, `examples/mcp/manager_example/**`, `examples/realtime/twilio/**`.

These rules are ALWAYS ACTIVE for:
- All service modules exposing asynchronous HTTP, REST, or real-time WebSocket endpoints.
- Application initialization and entry point routines coordinating server process lifespans.

### Rules

- **R-0E9EA6E2-001** MUST_NOT: Application request handlers and connection lifecycles MUST NOT execute synchronous blocking I/O operations directly on the primary event loop.

### Verify

- Discover and run the project test runner to execute server integration and connection lifecycle test suites.
- Discover and run the project static analysis and linting tools to verify ASGI entry point configurations and async handler signatures.

**Accept when:**

- All server entry points and endpoints run asynchronously on the adopted ASGI runtime without unhandled blocking I/O warnings.
- Automated test suites covering HTTP and WebSocket lifecycle events pass under the discovered project test runner.
- Verification directives for static analysis and type checking pass with zero rule violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository test and lint suites.
- Verified by: Static analysis scanning server initialization patterns and coroutine definitions.
- Verified by: Peer code reviews verifying compliance with asynchronous execution and cancellation shielding standards.
- Violation handling: Continuous integration builds fail upon detection of non-compliant server runtimes or unshielded blocking calls in server entry points.
- Violation handling: Code reviews block merges until server entry points and endpoint handlers adhere to the specified ASGI conventions.
- Violation handling: Architectural audit alerts trigger remediation tasks for non-compliant service configurations.
- Exception process: Submit an architecture review request detailing the functional limitations preventing ASGI runtime adoption.
- Exception process: Obtain written approval from the backend engineering review board prior to deploying non-standard server runtimes.
- Exception process: Document approved exceptions in the repository architecture log alongside benchmark justifications.
</enforcement>
