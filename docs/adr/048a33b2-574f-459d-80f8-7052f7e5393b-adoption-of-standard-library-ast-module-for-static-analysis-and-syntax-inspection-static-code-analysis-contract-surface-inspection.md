---
version: 2
name: 048a33b2-574f-459d-80f8-7052f7e5393b-adoption-of-standard-library-ast-module-for-static-analysis-and-syntax-inspection-static-code-analysis-contract-surface-inspection
description: "Adoption of Standard Library ast Module for Static Analysis and Syntax Inspection: Static Code Analysis Contract Surface Inspection"
metadata:
  actual:
    adr_id: 048a33b2-574f-459d-80f8-7052f7e5393b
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

# Adoption of Standard Library ast Module for Static Analysis and Syntax Inspection: Static Code Analysis Contract Surface Inspection

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.agents/skills/sensitive-logging-audit/scripts/**`
- `.github/scripts/**`
- `integration_tests/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Static analysis, contract surface verification, and code auditing require inspecting Python source structure without executing module code at runtime.
- Multiple components across runtime tooling, integration test suites, and automation scripts independently need to parse source trees, traverse child nodes, and extract syntax identifiers.
- The codebase has adopted the Python standard library ast module to perform syntax tree inspection and structural validation safely and deterministically without external parser dependencies.

## Problem Statement

Static analysis, API surface contract verification, and source code auditing require inspecting syntax structures across the codebase without executing untrusted code or introducing heavy third-party parsing dependencies into the project dependency tree.

## Decision

- **R-048A33B2-001** MUST: Static code analysis, contract surface inspection, and source code auditing MUST use the standard library ast module rather than introducing external parsing dependencies or using dynamic module execution.

## Policy Block

In scope:

- Static analysis and source inspection scripts.
- Contract surface and public API export verification suites.
- Source auditing and logging inventory tools.

Out of scope:

- Runtime data serialization and payload validation handled by domain data models.
- Dynamic evaluation of runtime objects that require execution context.

## Rationale

- The standard library ast module provides built-in, zero-dependency abstract syntax tree parsing and traversal capabilities directly maintained alongside the language runtime.
- Inspecting code via abstract syntax trees avoids dynamic imports, preventing unintended side effects, environment pollution, and failure to import modules that have optional dependencies.
- Employing a consistent AST inspection approach across development tools, integration testing, and CI verification simplifies maintenance and unifies static analysis conventions.

## Consequences

Positive:

- Eliminates external parser dependencies by utilizing the built-in standard library module.
- Enables safe structural inspection and contract verification without executing arbitrary module code or triggering import side effects.
- Standardizes syntax tree traversal and source auditing patterns across runtime tooling, tests, and CI verification scripts.

Negative:

- Static abstract syntax tree structures can vary across minor Python interpreter versions, requiring defensive node handling.
- Abstract syntax tree inspection does not resolve dynamic types or runtime variable values without additional semantic analysis layers.

## Alternatives

- Dynamic runtime import and reflection inspection (rejected)
  Rejected because: Executing source code dynamically introduces side effects, requires heavy or missing optional runtime dependencies, and presents security risks when inspecting untrusted input.
  When valid: Valid only when runtime state, dynamic monkey-patching, or computed descriptors must be verified in an isolated execution sandbox.
- Third-party full-fidelity concrete syntax tree parser libraries (rejected)
  Rejected because: Introducing third-party parser dependencies adds supply chain complexity and maintenance overhead when standard syntax tree traversal meets all structural analysis requirements.
  When valid: Valid when source code must be modified, reformatted, and emitted back to disk while preserving exact comment placement and whitespace formatting.

## Risks

- Grammar and node attribute changes across minor Python interpreter releases can cause AST traversal logic to break.
  Mitigation: Implement defensive node attribute access and test AST visitor routines across all supported interpreter environments.
  Owner: engineering team
- Abstract syntax trees represent syntactic structure rather than runtime semantic types, potentially allowing subtle semantic discrepancies to go undetected.
  Mitigation: Combine AST inspection with type annotations or type checking tools when type semantics must be validated beyond syntactic presence.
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
- Use NodeVisitor or NodeTransformer subclasses when implementing recursive tree processing across complex grammatical hierarchies.
- Utilize iter_child_nodes for shallow structural scans and iterative stack-based traversals where recursion depth must be controlled.

## Continuation Context

Verify commands:

- Discover the repository test runner configuration and execute the test suites covering AST-based static verification and contract inspection.
- Discover the project validation scripts and execute repository contract surface checks to confirm syntax analysis routines complete without errors.

Accept when:

- All static analysis and contract inspection routines execute successfully without uncaught syntax tree traversal exceptions.
- Contract surface verification confirms that all inspected module interfaces conform to declared structural expectations.

## Enforcement

- Verified by: Automated CI test suites verifying that contract surface checks and static audit scripts pass.
- Verified by: Code review gates verifying that static inspection routines use the standard library ast module rather than introducing external parsing dependencies.
- Violation handling: Pull requests introducing third-party parser dependencies or unsafe dynamic evaluation for structural code checks will be blocked during review.
- Violation handling: Non-compliant inspection scripts must be refactored to use standard AST visitor and node inspection patterns before merging.
- Exception process: Submit an architectural exception request detailing why the standard library ast module cannot fulfill the required analysis or transformation task.
- Exception process: Obtain technical lead approval prior to introducing any alternative parser or code inspection mechanism.
