---
version: 2
name: cross-cutting-implementations-not-use-warning-signals-f99e
description: "Standard Library warnings Module Adoption: Implementations Not Use Warning Signals Substitute"
metadata:
  actual:
    adr_id: f99e9aef-fa8a-4cf2-8228-9088b4837700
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

# Standard Library warnings Module Adoption: Implementations Not Use Warning Signals Substitute

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Runtime orchestration workflows and sandbox mount lifecycle implementations signaling non-fatal diagnostic states.
- Public contracts and internal abstractions subject to deprecation cycles or behavioral warnings.

### Rules

- **R-F99E9AEF-001** MUST_NOT: Implementations MUST NOT use warning signals as a substitute for exception handling when encountering fatal contract violations or unrecoverable state boundaries.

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
