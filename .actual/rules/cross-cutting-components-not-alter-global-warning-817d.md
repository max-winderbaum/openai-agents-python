---
version: 2
name: cross-cutting-components-not-alter-global-warning-817d
description: "Standard Library warnings Module Adoption: Components Not Alter Global Warning Filters"
metadata:
  actual:
    adr_id: 817d0845-a9e5-4efd-8c61-e8c939badf6b
    status: accepted
    candidate_group_id: 21fe1eb4-c15b-44d5-bdc0-9417cfd2b518
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library warnings Module Adoption: Components Not Alter Global Warning Filters

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Runtime orchestration workflows and sandbox mount lifecycle implementations signaling non-fatal diagnostic states.
- Public contracts and internal abstractions subject to deprecation cycles or behavioral warnings.

### Rules

- **R-817D0845-001** SHOULD_NOT: Components SHOULD NOT alter global warning filters directly within library code, reserving filter configuration for top-level entrypoints and test harnesses.

### Verify

- Discover and run the project's static analysis suite to check that warning category imports and calls adhere to standard interfaces.
- Discover and execute the test runner with warning elevation flags enabled to ensure all emitted warnings are intentional and verified.

**Accept when:**

- Static analysis checks pass with no unhandled or invalid warning category invocations.
- Test suites pass successfully with warning elevation configured for deprecation and runtime warning categories.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis and linting checks configured in the continuous integration pipeline.
- Verified by: Peer code review for pull requests modifying agent execution or sandbox mount contracts.
- Violation handling: Pull requests introducing unapproved warning patterns or omitting stack level attribution will be blocked in review until updated.
- Exception process: Exceptions require documented approval from the architecture team with clear justification for alternate signaling mechanisms.
</enforcement>
