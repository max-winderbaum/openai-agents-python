---
version: 2
name: cross-cutting-dynamic-import-lookups-cached-after-e6f4
description: "importlib Dynamic Module Loading and Optional Dependency Resolution: Dynamic Import Lookups Cached After Initial"
metadata:
  actual:
    adr_id: e6f4b3fb-9f28-4bcf-a670-ee7803a6c758
    status: accepted
    candidate_group_id: 20d312da-2957-491c-85e5-8caec489c901
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - integration_tests/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# importlib Dynamic Module Loading and Optional Dependency Resolution: Dynamic Import Lookups Cached After Initial

Scope: applies to `integration_tests/**`, `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Package initialization modules defining public export surfaces with deferred submodules
- Optional extension adapters, provider drivers, and sandbox utilities requiring third-party libraries
- Compatibility shims performing runtime package and version introspection
- Contract surface testing utilities inspecting installed distribution exports

### Rules

- **R-E6F4B3FB-001** SHOULD: Dynamic import lookups SHOULD be cached after initial resolution to avoid redundant module loading operations during repeated access.

### Verify

- Discover and run the project test suite across isolated minimal and full dependency environments to verify deferred imports resolve correctly.
- Discover and execute the package contract validation routines to verify dynamic export surface compliance.

**Accept when:**

- All optional provider extensions successfully load when optional dependencies are installed and raise descriptive import errors when absent
- Base package initialization succeeds in minimal environments without importing optional external dependencies
- Public module attribute resolution functions correctly delegate to deferred submodules and raise standard attribute errors for nonexistent names

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing in minimal environments to verify base importability without optional dependencies
- Verified by: Static analysis checks monitoring package initialization files for forbidden eager top-level imports of optional modules
- Verified by: Pull request review ensuring standard error formatting and dynamic delegation hooks are preserved
- Violation handling: Flag eager imports of optional dependencies as blocking build failures in automated continuous integration
- Violation handling: Require refactoring offending imports to use dynamic loading hooks and structured error catching prior to merging
- Exception process: Submit an architecture review request documenting why static import or alternative loading mechanisms are required for the specific integration
- Exception process: Obtain sign-off from the library architecture maintainers confirming that minimal install environments remain unaffected
</enforcement>
