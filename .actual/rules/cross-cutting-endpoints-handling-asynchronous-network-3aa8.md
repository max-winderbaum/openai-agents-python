---
version: 2
name: cross-cutting-endpoints-handling-asynchronous-network-3aa8
description: "FastAPI Service Boundary and Route Definition: Endpoints Handling Asynchronous Network Communication Realtime"
metadata:
  actual:
    adr_id: 3aa8fc47-abf0-47d1-ba25-2e8f3dfe17b2
    status: accepted
    candidate_group_id: aa2f81ff-3c6f-4a22-867d-89e7cc9c8f5d
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/live/app/**
      - examples/mcp/manager_example/**
      - examples/realtime/**
---

# FastAPI Service Boundary and Route Definition: Endpoints Handling Asynchronous Network Communication Realtime

Scope: applies to `examples/live/app/**`, `examples/mcp/manager_example/**`, `examples/realtime/**`.

These rules are ALWAYS ACTIVE for:
- All server entry modules defining external HTTP endpoints, webhooks, health checks, or WebSocket connection boundaries.
- Service boundary layers handling incoming network requests and dispatching them to internal domain logic.

### Rules

- **R-3AA8FC47-001** MUST: Endpoints handling asynchronous network communication or realtime streaming MUST be declared with asynchronous function signatures.

### Verify

- Discover and run the project static analysis and linting scripts to verify route declarations and type signatures.
- Discover and execute the project test runner to validate HTTP endpoint and WebSocket connection behavior across service suites.

**Accept when:**

- All HTTP and WebSocket ingress points are declared through framework route decorators on the application instance.
- Request validation and response models conform to standard framework schema contracts without bypassing ASGI request parsing.
- Project verification scripts execute successfully and validate routing structure and type contracts across all service boundaries.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and code review checks validating that all public network routes utilize framework route decorators.
- Verified by: Integration test suites asserting response contracts, status codes, and WebSocket connection lifecycles across service entry points.
- Violation handling: Pull requests introducing raw socket listeners or unrouted network endpoints without framework boundaries will be blocked by continuous integration.
- Violation handling: Non-compliant route handlers must be refactored to use standard framework application routing and schema validation prior to release.
- Exception process: Exceptions must be submitted via an architecture deviation request documenting why standard framework routing decorators cannot accommodate the transport protocol.
- Exception process: Architectural review and sign-off are required prior to merging any custom transport listener or non-standard protocol adapter.
</enforcement>
