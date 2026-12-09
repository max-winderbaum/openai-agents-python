---
version: 2
name: cross-cutting-model-interfaces-prompt-resolution-utili-fb9d
description: "Adoption of openai.types.responses.response_prompt_param for Model Prompt Contracts: Model Interfaces Prompt Resolution Utilities Turn"
metadata:
  actual:
    adr_id: fb9d14cb-0f97-4b2d-8e44-4ccd0fa03840
    status: accepted
    candidate_group_id: cc07f1d1-ba95-46e6-b4ec-f8ef1018cdca
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of openai.types.responses.response_prompt_param for Model Prompt Contracts: Model Interfaces Prompt Resolution Utilities Turn

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Model provider abstractions and interface contracts defining prompt arguments
- Prompt resolution, dynamic prompt generation, and serialization utilities
- Turn execution and input preparation pipelines mediating agent runs

### Rules

- **R-FB9D14CB-001** MUST: Model interfaces, prompt resolution utilities, and turn preparation pipelines MUST adopt the ResponsePromptParam schema from openai.types.responses.response_prompt_param as the canonical type contract for prompt configuration payloads.

### Verify

- Discover and execute the project static type checker to verify prompt parameter type compliance across all model interfaces.
- Discover and run the project test runner to validate prompt conversion and model interaction suites.

**Accept when:**

- The project static type checker reports zero errors regarding prompt parameter types.
- All unit and integration test suites validating prompt preparation and model execution pass completely.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static type checking executed during automated continuous integration workflows.
- Verified by: Peer code review verifying adherence to canonical prompt parameter contracts in model adapters.
- Violation handling: Pull requests introducing divergent prompt schemas or failing type checks are blocked from merging.
- Violation handling: Type checking failures trigger immediate build failure requiring correction.
- Exception process: Exceptions require formal architectural review and approval by the platform maintainers, documented with explicit technical justification.
</enforcement>
