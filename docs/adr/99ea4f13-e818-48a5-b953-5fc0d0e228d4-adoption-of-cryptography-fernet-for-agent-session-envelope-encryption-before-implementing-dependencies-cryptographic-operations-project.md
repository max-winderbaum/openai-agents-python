---
version: 2
name: 99ea4f13-e818-48a5-b953-5fc0d0e228d4-adoption-of-cryptography-fernet-for-agent-session-envelope-encryption-before-implementing-dependencies-cryptographic-operations-project
description: "Adoption of cryptography.fernet for Agent Session Envelope Encryption: Before Implementing Dependencies Cryptographic Operations Project"
metadata:
  actual:
    adr_id: 99ea4f13-e818-48a5-b953-5fc0d0e228d4
    status: accepted
    candidate_group_id: 352a3669-6953-45f1-98c3-52aff02f1766
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/extensions/memory/**
---

# Adoption of cryptography.fernet for Agent Session Envelope Encryption: Before Implementing Dependencies Cryptographic Operations Project

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/extensions/memory/**`

## Context

- Agent memory session stores persist sensitive conversational state and tool interactions that require protection against unauthorized access at rest.
- Session persistence layers interact with background maintenance routines including item compaction and expiration tracking.
- Cryptographic isolation must balance tamper-evident authenticated payload security with operational key identification and schema migration support.

## Problem Statement

Agent memory sessions persist conversational state that may contain sensitive data, risking data exposure at rest if persisted in plaintext or structured without cryptographic envelope versioning and compaction safety.

## Decision

- **R-99EA4F13-001** MUST: Before implementing dependencies for cryptographic operations, the project dependency manifest and authoritative lock artifact MUST be inspected to resolve and verify the exact library version against official documentation.

## Policy Block

In scope:

- All agent memory extension session persistence components handling sensitive conversational history.
- Session item serialization, deserialization, and compaction workflows within memory modules.

Out of scope:

- Ephemeral, in-memory mock session handlers designated strictly for isolated unit testing.
- Public API endpoints that do not interact with persistent session state.

## Rationale

- Adopting Fernet provides authenticated symmetric encryption out of the box, mitigating risks of ciphertext manipulation.
- Deriving the encryption key via SHA256 hashing standardizes key length and ensures deterministic initialization from configured master secret material.
- Encapsulating payloads within an explicit typed envelope ensures schema versioning and key identifier tracking to support future cryptographic rotation.

## Consequences

Positive:

- Confidentiality and integrity of agent memory session items are enforced at rest.
- Standardized envelope structures provide schema versioning and key identifier tracking for future key rotation.
- Compaction workflows coordinate safely around encrypted payloads without requiring persistent plaintext exposure.

Negative:

- Cryptographic operations introduce slight processing latency during session payload read and write cycles.
- Session recovery and migration require disciplined key identifier tracking and secure key distribution.
- Background compaction requires deferred workflows to handle opaque encrypted envelopes.

## Alternatives

- Plaintext session storage without envelope wrapping (rejected)
  Rejected because: Leaves sensitive agent conversation history unprotected at rest within persistent session stores.
  When valid: Acceptable only in ephemeral development environments with non-sensitive synthetic test data.
- Custom symmetric cipher construction without standard authenticated envelope packaging (rejected)
  Rejected because: Increases cryptographic vulnerability risk compared to vetted high-level authenticated encryption abstractions like Fernet.
  When valid: Only valid when hardware constraints preclude standard symmetric primitives.

## Risks

- Missing or invalid master encryption keys prevent session initialization and cause runtime failures.
  Mitigation: Require master key configuration validation during session startup and raise explicit configuration exceptions when absent.
  Owner: engineering team
- Inability to rotate encryption keys without invalidating existing persisted session history.
  Mitigation: Embed key identifiers and schema versions directly within the envelope structure to enable phased migration.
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
- Derive encryption keys using SHA256 over master key material and encode with URL-safe base64 prior to Fernet instantiation.
- Implement session compaction using snapshot isolation and deferred processing to prevent race conditions during encryption transformations.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the test suites covering memory session encryption and envelope integrity.
- Discover and execute the repository static analysis and type checking tools to verify envelope contract adherence.

Accept when:

- Automated verification suites confirm all session read and write operations encrypt payloads using Fernet and conform to the EncryptedEnvelope schema.
- Cryptographic key initialization fails with appropriate errors when the encryption key is absent or malformed.
- Session compaction operations successfully process deferred encrypted items without payload corruption.

## Enforcement

- Verified by: Automated test suites validating payload encryption and envelope schema adherence.
- Verified by: Static analysis and code review enforcing encryption envelope boundaries and key derivation contracts.
- Violation handling: Automated test failures block integration of code that writes unencrypted session items.
- Violation handling: Code review rejection for any bypass of key derivation or envelope packaging rules.
- Exception process: Submit an architecture exception request detailing the operational necessity for unencrypted session handling.
- Exception process: Obtain explicit security architecture sign-off and document risk mitigations before deployment.
