---
version: 2
name: cross-cutting-components-setting-active-trace-span-9079
description: "contextvars for Asynchronous Tracing Context Propagation: Components Setting Active Trace Span Capture"
metadata:
  actual:
    adr_id: 9079c03f-bead-4681-8020-f4a04c0f55fc
    status: accepted
    candidate_group_id: f7b19247-a827-48f2-a1c7-83d480fc7177
    evidence:
      source: deep
  scope:
    root: src/agents/tracing
---

# contextvars for Asynchronous Tracing Context Propagation: Components Setting Active Trace Span Capture

Scope: applies to `src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- All tracing context tracking, span lifecycles, and asynchronous workflow execution management within the framework.

### Rules

- **R-9079C03F-001** MUST: Components setting an active trace or span MUST capture the associated context token and reset the scope upon operation completion.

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
