---
version: 2
name: fb9d14cb-0f97-4b2d-8e44-4ccd0fa03840-adoption-of-openai-types-responses-response-prompt-param-for-model-prompt-contracts-model-interfaces-prompt-resolution-utilities-turn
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- The agent runtime requires a structured and standardized prompt definition format to pass configuration, versioning, and variable substitutions across execution stages.
- The codebase adopts the ResponsePromptParam contract from openai.types.responses.response_prompt_param across model boundaries, turn preparation steps, and prompt coercion utilities.
- Standardizing on an external provider schema ensures tight alignment with upstream model APIs while reducing redundant schema definitions.

## Problem Statement

Without a unified typing contract for model prompts, different layers of the agent execution pipeline—such as prompt formatting, turn preparation, and model provider implementations—risk defining fragmented data schemas for prompt identifiers, versions, and variable substitutions. This fragmentation introduces runtime mapping errors and complicates interoperability with external model provider APIs.

## Decision

- **R-FB9D14CB-001** MUST: Model interfaces, prompt resolution utilities, and turn preparation pipelines MUST adopt the ResponsePromptParam schema from openai.types.responses.response_prompt_param as the canonical type contract for prompt configuration payloads.

## Policy Block

In scope:

- Model provider abstractions and interface contracts defining prompt arguments
- Prompt resolution, dynamic prompt generation, and serialization utilities
- Turn execution and input preparation pipelines mediating agent runs

Out of scope:

- Internal string formatting logic within domain agent business logic that does not interface with model prompt parameters
- Standard text-only completion inputs that bypass structured prompt parameter schemas

## Rationale

- Grounding prompt definitions in openai.types.responses.response_prompt_param guarantees direct schema compatibility with provider responses endpoints without requiring intermediate transformation layers.
- Using a single canonical type across Model interfaces, prompt utilities, and turn execution pipelines enforces type safety and prevents variable serialization discrepancies across model invocations.
- Centralizing on the provider type definition reduces maintenance overhead compared to authoring and updating proprietary duplicate schema definitions.

## Consequences

Positive:

- Ensures strict type compatibility between internal agent prompt payloads and external model provider APIs.
- Simplifies prompt handling across turn preparation pipelines and model adapters by providing a single canonical data structure.
- Enables compile-time and static analysis checks to catch invalid prompt parameters prior to model execution.

Negative:

- Couples internal prompt representation contracts to external provider type definitions.
- Upstream updates or schema modifications in the external provider library may necessitate coordinated refactoring across core interfaces.

## Alternatives

- Defining custom internal typed structures for prompt parameters (rejected)
  Rejected because: Proprietary structures require redundant mapping logic and risk schema drift against provider expectations.
  When valid: When supporting multiple disparate external providers that lack a common prompt representation.
- Using untyped associative mappings for prompt configurations (rejected)
  Rejected because: Untyped mappings bypass static verification and allow structural errors to propagate to runtime.
  When valid: When prototyping experimental features in dynamic runtime environments without static validation.

## Risks

- Upstream changes to the external provider prompt schema could introduce breaking changes across internal interfaces.
  Mitigation: Pin dependencies using the project lock artifact and enforce static type verification during integration checks.
  Owner: engineering team
- Adapting non-standard model providers may require bridging conversions from the adopted schema.
  Mitigation: Isolate translation logic within dedicated provider adapter implementations.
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
- When constructing prompt objects or dynamic prompt helpers, ensure fields conform strictly to the required and optional attributes of ResponsePromptParam.
- Ensure abstract methods on model interfaces preserve the optional prompt parameter signature to maintain interface contract parity.

## Continuation Context

Verify commands:

- Discover and execute the project static type checker to verify prompt parameter type compliance across all model interfaces.
- Discover and run the project test runner to validate prompt conversion and model interaction suites.

Accept when:

- The project static type checker reports zero errors regarding prompt parameter types.
- All unit and integration test suites validating prompt preparation and model execution pass completely.

## Enforcement

- Verified by: Static type checking executed during automated continuous integration workflows.
- Verified by: Peer code review verifying adherence to canonical prompt parameter contracts in model adapters.
- Violation handling: Pull requests introducing divergent prompt schemas or failing type checks are blocked from merging.
- Violation handling: Type checking failures trigger immediate build failure requiring correction.
- Exception process: Exceptions require formal architectural review and approval by the platform maintainers, documented with explicit technical justification.
