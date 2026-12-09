---
version: 2
name: 1e3c1bc4-860a-4464-a99f-781598bbbbf1-adoption-of-rich-for-interactive-terminal-live-display-and-console-management-before-incorporating-rich-production-code-consumer
description: "Adoption of rich for Interactive Terminal Live Display and Console Management: Before Incorporating Rich Production Code Consumer"
metadata:
  actual:
    adr_id: 1e3c1bc4-860a-4464-a99f-781598bbbbf1
    status: accepted
    candidate_group_id: b50d6719-31ee-4a38-9fb2-fa6153897003
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/financial_research_agent/**
      - examples/research_bot/**
---

# Adoption of rich for Interactive Terminal Live Display and Console Management: Before Incorporating Rich Production Code Consumer

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/financial_research_agent/**`
- `examples/research_bot/**`

## Context

- Asynchronous agent workflows execute multi-step operations such as planning, distributed searches, and report generation that require real-time terminal feedback without screen flicker.
- Standard console output streams cannot natively manage concurrent multi-item status updates or animated in-flight indicators without complex terminal escape manipulation.
- Multiple bot and agent implementations require a consistent, reusable presentation mechanism to track active, pending, and completed tasks during execution.

## Problem Statement

Concurrent and asynchronous agent execution requires real-time progress indicators and dynamic status updates. Uncoordinated terminal printing causes log interleaving, visual artifacts, and inconsistent terminal rendering across different execution environments.

## Decision

- **R-1E3C1BC4-001** MUST: Before incorporating rich into production code, the consumer MUST inspect the repository lock artifact to determine the exact resolved version and verify that all invoked interfaces exist in that version reference.

## Policy Block

In scope:

- Terminal user interfaces, agent runner status displays, and interactive command-line components requiring dynamic progress updates.

Out of scope:

- Non-interactive headless execution environments, pure daemon background services, and automated CI pipelines relying on raw plain-text logs.

## Rationale

- Adopting rich provides battle-tested primitives for terminal control, live updates, and spinners without manual ANSI escape sequence management.
- Encapsulating rich Console and Live instances inside dedicated printer abstractions prevents presentation logic from leaking into core agent execution algorithms.
- Grouping renderables dynamically allows seamless transition from active spinner animations to completed checkmark logs.

## Consequences

Positive:

- Standardizes terminal presentation and progress reporting across asynchronous agent workflows.
- Prevents screen flicker and cursor desynchronization through structured Live display buffering and renderable grouping.
- Decouples domain orchestration logic from terminal styling and animation primitives.

Negative:

- Introduces an external dependency for console formatting and terminal state management that must be tracked and locked.
- Requires lifecycle management for live rendering contexts to prevent terminal cursor corruption or visual tearing on abnormal termination.
- Increases testing complexity by requiring virtual or headless console abstractions to assert on formatted terminal buffers.

## Alternatives

- Direct terminal escape codes and standard stream writes (rejected)
  Rejected because: Manual ANSI escape sequencing across diverse terminal emulators introduces platform inconsistencies, state corruption during asynchronous operations, and high maintenance overhead.
  When valid: Minimal single-file utilities with no external dependencies or dynamic multiline update requirements.
- Curses-based terminal user interface frameworks (rejected)
  Rejected because: Full-screen curses environments require complete screen takeover, complicating scrolling log retention and integration with standard console output streams.
  When valid: Full-screen multi-pane terminal applications requiring complex text input forms and window management.

## Risks

- Uncaught exceptions during an active live display session can leave the terminal in an altered or non-echoing state.
  Mitigation: Ensure live display instances implement robust finalization routines and exception guards to restore terminal settings on process termination.
  Owner: engineering team
- CI environments or redirected output streams may not support dynamic cursor movement or ANSI live updates.
  Mitigation: Configure the console abstraction to detect non-interactive terminals or environment flags and gracefully degrade to standard linear logging.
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
- Ensure all live rendering contexts are cleanly stopped or flushed upon task completion or unexpected error handling to preserve terminal sanity.
- Structure renderable collections using composable layout groups to allow clean separation between static log outputs and active spinners.

## Continuation Context

Verify commands:

- Discover and execute the project verification script to ensure all presentation modules conform to linting and style rules.
- Run the project test suite using headless console settings to verify that live update lifecycle contracts execute without error.

Accept when:

- All dynamic terminal status outputs and multi-step progress displays route through the centralized terminal presentation interface wrapping the adopted terminal display library.
- Interactive progress updates utilize Live context management and composable renderable groups rather than unmanaged terminal writes.
- Verification tests pass in headless or simulated console modes without unhandled terminal lifecycle exceptions.

## Enforcement

- Verified by: Automated static analysis verifying console imports and forbidding raw stream writes in presentation components.
- Verified by: Peer review of presentation abstractions and agent runner lifecycle management.
- Violation handling: Block merge requests introducing unencapsulated console writes or direct terminal escape sequences within agent orchestrators.
- Violation handling: Flag direct console instantiations outside dedicated presentation abstractions during automated checks.
- Exception process: Submit an architectural exception request detailing terminal constraints or headless deployment environments that preclude dynamic console rendering.
- Exception process: Obtain approval from the primary architecture maintainers and provide an alternate streaming log strategy.
