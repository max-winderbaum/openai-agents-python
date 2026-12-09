---
version: 2
name: cross-cutting-before-implementing-dependencies-cryptog-99ea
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

Scope: applies to `src/agents/extensions/memory/**`.

These rules are ALWAYS ACTIVE for:
- All agent memory extension session persistence components handling sensitive conversational history.
- Session item serialization, deserialization, and compaction workflows within memory modules.

### Rules

- **R-99EA4F13-001** MUST: Before implementing dependencies for cryptographic operations, the project dependency manifest and authoritative lock artifact MUST be inspected to resolve and verify the exact library version against official documentation.

### Verify

- Discover the project test runner and execute the test suites covering memory session encryption and envelope integrity.
- Discover and execute the repository static analysis and type checking tools to verify envelope contract adherence.

**Accept when:**

- Automated verification suites confirm all session read and write operations encrypt payloads using Fernet and conform to the EncryptedEnvelope schema.
- Cryptographic key initialization fails with appropriate errors when the encryption key is absent or malformed.
- Session compaction operations successfully process deferred encrypted items without payload corruption.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites validating payload encryption and envelope schema adherence.
- Verified by: Static analysis and code review enforcing encryption envelope boundaries and key derivation contracts.
- Violation handling: Automated test failures block integration of code that writes unencrypted session items.
- Violation handling: Code review rejection for any bypass of key derivation or envelope packaging rules.
- Exception process: Submit an architecture exception request detailing the operational necessity for unencrypted session handling.
- Exception process: Obtain explicit security architecture sign-off and document risk mitigations before deployment.
</enforcement>
