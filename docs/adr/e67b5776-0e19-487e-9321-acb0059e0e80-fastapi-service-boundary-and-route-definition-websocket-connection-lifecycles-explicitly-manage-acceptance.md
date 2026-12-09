---
version: 2
name: e67b5776-0e19-487e-9321-acb0059e0e80-fastapi-service-boundary-and-route-definition-websocket-connection-lifecycles-explicitly-manage-acceptance
description: "FastAPI Service Boundary and Route Definition: Websocket Connection Lifecycles Explicitly Manage Acceptance"
metadata:
  actual:
    adr_id: e67b5776-0e19-487e-9321-acb0059e0e80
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

# FastAPI Service Boundary and Route Definition: Websocket Connection Lifecycles Explicitly Manage Acceptance

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/live/app/**`
- `examples/mcp/manager_example/**`
- `examples/realtime/**`

## Context

- Network services in the system provide both HTTP endpoints for webhooks, health checks, and asset delivery alongside full-duplex WebSocket connections for realtime streaming sessions.
- Inconsistent ingress implementations across multiple servers create maintenance friction and complicate signature verification and payload validation.
- Adopting a standardized asynchronous routing framework unifies request handling patterns and protocol dispatch across external client boundaries.

## Problem Statement

Services that handle heterogeneous network protocols such as HTTP webhooks, REST queries, and persistent WebSocket audio streams risk fragmented boundary implementations when network ingress points are defined ad hoc, leading to duplicated validation, inconsistent error semantics, and fragile connection lifecycles.

## Decision

- **R-E67B5776-001** MUST: WebSocket connection lifecycles MUST explicitly manage connection acceptance, disconnection exceptions, and teardown cleanup within structured try-finally blocks.

## Policy Block

In scope:

- All server entry modules defining external HTTP endpoints, webhooks, health checks, or WebSocket connection boundaries.
- Service boundary layers handling incoming network requests and dispatching them to internal domain logic.

Out of scope:

- Internal library routines, standalone algorithmic utilities, and domain calculation helpers that do not expose network interfaces.
- Client-side browser scripts and client UI components consuming server endpoints.

## Rationale

- FastAPI enables clean co-location of declarative HTTP route handlers and asynchronous WebSocket endpoints within a single ASGI application architecture.
- The framework integrates declarative schema validation and exception response formatting, mitigating input parsing vulnerabilities at the external perimeter.
- Observed patterns across server modules demonstrate successful unification of webhook processing, health monitoring, and realtime streaming sessions under consistent routing conventions.

## Consequences

Positive:

- Provides a uniform declarative interface for both request-response HTTP endpoints and bidirectional WebSocket streams within a single server runtime.
- Ensures automated type validation and schema enforcement at ingress boundaries, reducing malformed payload vulnerabilities.
- Standardizes error handling and response serialization across external webhooks and interactive client sessions.

Negative:

- Couples network ingress points and protocol handling to the lifecycle semantics of a specific ASGI framework.
- Requires disciplined error propagation to prevent unhandled asynchronous exceptions from crashing long-lived streaming connections.
- Demands careful management of blocking operations within async endpoint handlers to avoid starving the single-threaded event loop.

## Alternatives

- Low-level ASGI protocol handlers without an application routing framework (rejected)
  Rejected because: Requires custom manual routing, bespoke request deserialization, and hand-rolled HTTP and WebSocket connection lifecycle management, increasing boilerplate and defect surface.
  When valid: Appropriate when building specialized minimal proxies or custom transport gateways with strict zero-dependency micro-footprint constraints.
- Separate daemon architectures isolating HTTP webhooks from WebSocket streaming servers (rejected)
  Rejected because: Introduces distributed process coordination complexity, duplicated authentication layers, and operational overhead for co-located webhook and streaming sessions.
  When valid: Appropriate when HTTP and streaming workloads exhibit radically different horizontal scaling characteristics that require independent autoscaling groups.

## Risks

- Blocking operations inside async route handlers can stall event loop execution and degrade realtime WebSocket throughput.
  Mitigation: Run CPU-intensive or blocking tasks in background thread pools or delegated workers rather than the main async event loop.
  Owner: Engineering Team
- Improperly handled WebSocket disconnections or resource leaks can exhaust server memory under high connection concurrency.
  Mitigation: Implement strict payload size limits, connection timeouts, and shield cancellation scopes during socket teardown.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Register all route endpoints on the primary application instance or modular route collections mounted to that instance.
- Ensure all request handlers that perform asynchronous I/O or streaming operations are defined using asynchronous function signatures.
- Encapsulate payload structures in declarative schema models to guarantee deterministic deserialization and input validation at boundary entry.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting scripts to verify route declarations and type signatures.
- Discover and execute the project test runner to validate HTTP endpoint and WebSocket connection behavior across service suites.

Accept when:

- All HTTP and WebSocket ingress points are declared through framework route decorators on the application instance.
- Request validation and response models conform to standard framework schema contracts without bypassing ASGI request parsing.
- Project verification scripts execute successfully and validate routing structure and type contracts across all service boundaries.

## Enforcement

- Verified by: Automated static analysis and code review checks validating that all public network routes utilize framework route decorators.
- Verified by: Integration test suites asserting response contracts, status codes, and WebSocket connection lifecycles across service entry points.
- Violation handling: Pull requests introducing raw socket listeners or unrouted network endpoints without framework boundaries will be blocked by continuous integration.
- Violation handling: Non-compliant route handlers must be refactored to use standard framework application routing and schema validation prior to release.
- Exception process: Exceptions must be submitted via an architecture deviation request documenting why standard framework routing decorators cannot accommodate the transport protocol.
- Exception process: Architectural review and sign-off are required prior to merging any custom transport listener or non-standard protocol adapter.
