---
version: 2
name: cross-cutting-encrypted-payloads-written-underlying-se-0af7
description: "Adoption of cryptography.fernet for Agent Session Envelope Encryption: Encrypted Payloads Written Underlying Session Storage"
metadata:
  actual:
    adr_id: 0af710ac-1169-43ed-884d-cca940c27cdc
    status: accepted
    candidate_group_id: 352a3669-6953-45f1-98c3-52aff02f1766
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/extensions/memory/**
---

# Adoption of cryptography.fernet for Agent Session Envelope Encryption: Encrypted Payloads Written Underlying Session Storage

Scope: applies to `src/agents/extensions/memory/**`.

These rules are ALWAYS ACTIVE for:
- All agent memory extension session persistence components handling sensitive conversational history.
- Session item serialization, deserialization, and compaction workflows within memory modules.

### Rules

- **R-0AF710AC-001** MUST: Encrypted payloads written to underlying session storage MUST be packaged into an EncryptedEnvelope structure containing an encryption marker, schema version integer, key identifier string, and ciphertext payload.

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
