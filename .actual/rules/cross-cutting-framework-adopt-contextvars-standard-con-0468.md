---
version: 2
name: cross-cutting-framework-adopt-contextvars-standard-con-0468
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

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All tracing context tracking, span lifecycles, and asynchronous workflow execution management within the framework.

### Rules

- **R-046856C3-001** MUST: The framework MUST adopt contextvars as the standard context management mechanism for propagating active trace and span state across asynchronous execution boundaries.

### Verify

- Discover the repository test runner script and execute unit tests targeting the tracing and scope modules.
- Run the project static analysis and linting verification suite to check for unhandled context tokens or direct context variable access.

**Accept when:**

- All tracing scope management operations execute context token state updates without token mismatch warnings.
- Current trace and span scope lookups consistently resolve the active execution context across asynchronous boundaries.
- Automated test suites validating tracing lifecycle and context propagation pass without errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated verification checks in continuous integration validating tracing scope and lifecycle.
- Verified by: Mandatory peer code reviews checking adherence to context manager protocols for trace and span management.
- Violation handling: Static analysis or test suite failures when direct context variable mutation is attempted outside approved scope interfaces.
- Violation handling: Pull requests failing to restore scope context tokens upon exit are blocked from merging.
- Exception process: Exceptions require formal architectural review and approval from the core framework team.
- Exception process: Any approved exception must document why standard context propagation cannot be utilized and provide equivalent isolation guarantees.
</enforcement>
