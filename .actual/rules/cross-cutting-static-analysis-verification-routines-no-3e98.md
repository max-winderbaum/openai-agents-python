---
version: 2
name: cross-cutting-static-analysis-verification-routines-no-3e98
description: "Adoption of Standard Library ast Module for Static Analysis and Syntax Inspection: Static Analysis Verification Routines Not Rely"
metadata:
  actual:
    adr_id: 3e9887c9-c911-45bb-bddb-2c3c799a2790
    status: accepted
    candidate_group_id: 4a24e77d-dd04-435b-b107-14ca7ca62fa3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - .agents/skills/sensitive-logging-audit/scripts/**
      - .github/scripts/**
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of Standard Library ast Module for Static Analysis and Syntax Inspection: Static Analysis Verification Routines Not Rely

Scope: applies to `.agents/skills/sensitive-logging-audit/scripts/**`, `.github/scripts/**`, `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Static analysis and source inspection scripts.
- Contract surface and public API export verification suites.
- Source auditing and logging inventory tools.

### Rules

- **R-3E9887C9-001** MUST_NOT: Static analysis and verification routines MUST NOT rely on dynamic execution or runtime import of incomplete or untrusted source modules when verifying structural compliance.

### Verify

- Discover the repository test runner configuration and execute the test suites covering AST-based static verification and contract inspection.
- Discover the project validation scripts and execute repository contract surface checks to confirm syntax analysis routines complete without errors.

**Accept when:**

- All static analysis and contract inspection routines execute successfully without uncaught syntax tree traversal exceptions.
- Contract surface verification confirms that all inspected module interfaces conform to declared structural expectations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated CI test suites verifying that contract surface checks and static audit scripts pass.
- Verified by: Code review gates verifying that static inspection routines use the standard library ast module rather than introducing external parsing dependencies.
- Violation handling: Pull requests introducing third-party parser dependencies or unsafe dynamic evaluation for structural code checks will be blocked during review.
- Violation handling: Non-compliant inspection scripts must be refactored to use standard AST visitor and node inspection patterns before merging.
- Exception process: Submit an architectural exception request detailing why the standard library ast module cannot fulfill the required analysis or transformation task.
- Exception process: Obtain technical lead approval prior to introducing any alternative parser or code inspection mechanism.
</enforcement>
