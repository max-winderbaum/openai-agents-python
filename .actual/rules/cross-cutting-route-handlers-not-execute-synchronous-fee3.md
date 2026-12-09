---
version: 2
name: cross-cutting-route-handlers-not-execute-synchronous-fee3
description: "FastAPI Service Boundary and Route Definition: Route Handlers Not Execute Synchronous Blocking"
metadata:
  actual:
    adr_id: fee315ba-1597-41a0-8e59-5f8a46887f26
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

# FastAPI Service Boundary and Route Definition: Route Handlers Not Execute Synchronous Blocking

Scope: applies to `examples/live/app/**`, `examples/mcp/manager_example/**`, `examples/realtime/**`.

These rules are ALWAYS ACTIVE for:
- All server entry modules defining external HTTP endpoints, webhooks, health checks, or WebSocket connection boundaries.
- Service boundary layers handling incoming network requests and dispatching them to internal domain logic.

### Rules

- **R-FEE315BA-001** MUST_NOT: Route handlers MUST NOT execute synchronous blocking operations directly on the asynchronous event loop without delegating to an asynchronous worker or thread pool.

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
