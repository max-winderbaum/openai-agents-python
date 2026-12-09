---
version: 2
name: cross-cutting-trace-span-context-modifications-encapsu-a811
description: "contextvars for Asynchronous Tracing Context Propagation: Trace Span Context Modifications Encapsulated Within"
metadata:
  actual:
    adr_id: a811dd57-fa2a-4fda-bc78-8851ab77ad60
    status: accepted
    candidate_group_id: f7b19247-a827-48f2-a1c7-83d480fc7177
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# contextvars for Asynchronous Tracing Context Propagation: Trace Span Context Modifications Encapsulated Within

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All tracing context tracking, span lifecycles, and asynchronous workflow execution management within the framework.

### Rules

- **R-A811DD57-001** MUST: All trace and span context modifications MUST be encapsulated within dedicated scope management functions returning context tokens.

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
