---
version: 2
name: cross-cutting-before-incorporating-rich-production-cod-1e3c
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

Scope: applies to `examples/financial_research_agent/**`, `examples/research_bot/**`.

These rules are ALWAYS ACTIVE for:
- Terminal user interfaces, agent runner status displays, and interactive command-line components requiring dynamic progress updates.

### Rules

- **R-1E3C1BC4-001** MUST: Before incorporating rich into production code, the consumer MUST inspect the repository lock artifact to determine the exact resolved version and verify that all invoked interfaces exist in that version reference.

### Verify

- Discover and execute the project verification script to ensure all presentation modules conform to linting and style rules.
- Run the project test suite using headless console settings to verify that live update lifecycle contracts execute without error.

**Accept when:**

- All dynamic terminal status outputs and multi-step progress displays route through the centralized terminal presentation interface wrapping the adopted terminal display library.
- Interactive progress updates utilize Live context management and composable renderable groups rather than unmanaged terminal writes.
- Verification tests pass in headless or simulated console modes without unhandled terminal lifecycle exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis verifying console imports and forbidding raw stream writes in presentation components.
- Verified by: Peer review of presentation abstractions and agent runner lifecycle management.
- Violation handling: Block merge requests introducing unencapsulated console writes or direct terminal escape sequences within agent orchestrators.
- Violation handling: Flag direct console instantiations outside dedicated presentation abstractions during automated checks.
- Exception process: Submit an architectural exception request detailing terminal constraints or headless deployment environments that preclude dynamic console rendering.
- Exception process: Obtain approval from the primary architecture maintainers and provide an alternate streaming log strategy.
</enforcement>
