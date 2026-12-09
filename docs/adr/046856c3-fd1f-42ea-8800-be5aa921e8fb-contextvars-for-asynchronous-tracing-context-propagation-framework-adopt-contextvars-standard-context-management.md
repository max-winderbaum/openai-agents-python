---
version: 2
name: 046856c3-fd1f-42ea-8800-be5aa921e8fb-contextvars-for-asynchronous-tracing-context-propagation-framework-adopt-contextvars-standard-context-management
description: "contextvars for Asynchronous Tracing Context Propagation: Framework Adopt Contextvars Standard Context Management"
metadata:
  actual:
    adr_id: 046856c3-fd1f-42ea-8800-be5aa921e8fb
    status: accepted
    candidate_group_id: f7b19247-a827-48f2-a1c7-83d480fc7177
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# contextvars for Asynchronous Tracing Context Propagation: Framework Adopt Contextvars Standard Context Management

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `src/agents/tracing`

Applies to:
- `**` (whole root)

## Context

- Traceable agent operations and nested spans require reliable context propagation across asynchronous and concurrent execution boundaries.
- Manual propagation of active trace and span identifiers through method arguments creates tight coupling and bloats API signatures.
- Thread-local storage fails to maintain execution context correctly when asynchronous task switching occurs.

## Problem Statement

Concurrent and asynchronous agent workflows require tracking hierarchical traces and spans without threading-related context leakage or invasive parameter drilling through core domain logic.

## Decision

- **R-046856C3-001** MUST: The framework MUST adopt contextvars as the standard context management mechanism for propagating active trace and span state across asynchronous execution boundaries.

## Policy Block

In scope:

- All tracing context tracking, span lifecycles, and asynchronous workflow execution management within the framework.

Out of scope:

- Stateless utility functions and operations that do not participate in workflow tracing or telemetry export.

## Rationale

- Adopting contextvars allows seamless propagation of execution state across concurrent asynchronous tasks where thread-local storage fails.
- Encapsulating context variable tokens within abstract span and trace interfaces ensures that cleanup is handled deterministically via context managers.
- Centralizing context access in a dedicated scope manager decouples domain logic from underlying context storage mechanisms.

## Consequences

Positive:

- Provides reliable trace and span context propagation across asynchronous agent execution boundaries.
- Eliminates parameter drilling of trace metadata through internal agent workflow functions.
- Enables safe fallback mechanisms through no-op implementations when tracing is disabled.

Negative:

- Tokens generated during scope entry must be preserved carefully until scope exit to prevent scope leakage.
- Improper manual scope manipulation outside established context manager protocols can lead to orphaned spans.

## Alternatives

- Threading local storage (threading.local) (rejected)
  Rejected because: Fails to propagate context across asynchronous task switches and coroutines in asynchronous runtimes.
  When valid: Only valid in purely synchronous multi-threaded applications without asynchronous execution models.
- Explicit parameter passing through call stacks (rejected)
  Rejected because: Pollutes every public and internal function signature across agent runtimes with tracing context metadata.
  When valid: Valid in minimal codebases where call chains are shallow and framework boundaries do not exist.

## Risks

- Context tokens can become desynchronized if custom code modifies context variables directly without resetting them upon completion.
  Mitigation: Enforce the use of context managers that guarantee token restoration in cleanup blocks.
  Owner: engineering team
- Cross-context token resets can occur if an operation completes in an execution context different from its origin.
  Mitigation: Validate context ownership during token reset operations and log warnings when a token belongs to another context.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure context manager exit handlers safely release tokens even when runtime errors or generator cancellations occur.
- Provide no-op span implementations that adhere to the span interface to maintain scope compatibility when tracing is deactivated.

## Continuation Context

Verify commands:

- Discover the repository test runner script and execute unit tests targeting the tracing and scope modules.
- Run the project static analysis and linting verification suite to check for unhandled context tokens or direct context variable access.

Accept when:

- All tracing scope management operations execute context token state updates without token mismatch warnings.
- Current trace and span scope lookups consistently resolve the active execution context across asynchronous boundaries.
- Automated test suites validating tracing lifecycle and context propagation pass without errors.

## Enforcement

- Verified by: Automated verification checks in continuous integration validating tracing scope and lifecycle.
- Verified by: Mandatory peer code reviews checking adherence to context manager protocols for trace and span management.
- Violation handling: Static analysis or test suite failures when direct context variable mutation is attempted outside approved scope interfaces.
- Violation handling: Pull requests failing to restore scope context tokens upon exit are blocked from merging.
- Exception process: Exceptions require formal architectural review and approval from the core framework team.
- Exception process: Any approved exception must document why standard context propagation cannot be utilized and provide equivalent isolation guarantees.
