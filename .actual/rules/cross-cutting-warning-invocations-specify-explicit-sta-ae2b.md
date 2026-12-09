---
version: 2
name: cross-cutting-warning-invocations-specify-explicit-sta-ae2b
description: "Standard Library warnings Module Adoption: Warning Invocations Specify Explicit Stack Level"
metadata:
  actual:
    adr_id: ae2b53d6-3304-48c3-a034-570bff0f865a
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

# Standard Library warnings Module Adoption: Warning Invocations Specify Explicit Stack Level

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Runtime orchestration workflows and sandbox mount lifecycle implementations signaling non-fatal diagnostic states.
- Public contracts and internal abstractions subject to deprecation cycles or behavioral warnings.

### Rules

- **R-AE2B53D6-001** SHOULD: Warning invocations SHOULD specify an explicit stack level parameter to ensure diagnostic attribution points to the invoking call site rather than internal helper functions.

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
