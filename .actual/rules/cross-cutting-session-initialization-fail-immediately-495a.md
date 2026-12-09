---
version: 2
name: cross-cutting-session-initialization-fail-immediately-495a
description: "Adoption of cryptography.fernet for Agent Session Envelope Encryption: Session Initialization Fail Immediately Explicit Error"
metadata:
  actual:
    adr_id: 495a071e-2bcc-45d1-9e15-213837d3b7e6
    status: accepted
    candidate_group_id: 352a3669-6953-45f1-98c3-52aff02f1766
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/extensions/memory/**
---

# Adoption of cryptography.fernet for Agent Session Envelope Encryption: Session Initialization Fail Immediately Explicit Error

Scope: applies to `src/agents/extensions/memory/**`.

These rules are ALWAYS ACTIVE for:
- All agent memory extension session persistence components handling sensitive conversational history.
- Session item serialization, deserialization, and compaction workflows within memory modules.

### Rules

- **R-495A071E-001** MUST: Session initialization MUST fail immediately with an explicit error if the required encryption master key is absent or improperly formatted.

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
