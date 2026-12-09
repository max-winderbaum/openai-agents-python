---
version: 2
name: cross-cutting-plaintext-session-items-not-written-1074
description: "Adoption of cryptography.fernet for Agent Session Envelope Encryption: Plaintext Session Items Not Written Persistent"
metadata:
  actual:
    adr_id: 1074adb8-2dbb-457a-9178-965d8c79deb1
    status: accepted
    candidate_group_id: 352a3669-6953-45f1-98c3-52aff02f1766
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/extensions/memory/**
---

# Adoption of cryptography.fernet for Agent Session Envelope Encryption: Plaintext Session Items Not Written Persistent

Scope: applies to `src/agents/extensions/memory/**`.

These rules are ALWAYS ACTIVE for:
- All agent memory extension session persistence components handling sensitive conversational history.
- Session item serialization, deserialization, and compaction workflows within memory modules.

### Rules

- **R-1074ADB8-001** MUST_NOT: Plaintext session items MUST NOT be written to persistent session storage when encryption is active.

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
