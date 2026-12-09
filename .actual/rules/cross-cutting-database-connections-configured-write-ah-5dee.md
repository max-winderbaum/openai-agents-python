---
version: 2
name: cross-cutting-database-connections-configured-write-ah-5dee
description: "Adoption of sqlite3 for Agent Conversation Session Storage: Database Connections Configured Write Ahead Logging"
metadata:
  actual:
    adr_id: 5dee95ff-8d51-4bcf-b3e0-78ca8fb01260
    status: accepted
    candidate_group_id: 0eceec74-1498-4b09-9273-2b96513a0100
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Adoption of sqlite3 for Agent Conversation Session Storage: Database Connections Configured Write Ahead Logging

Scope: applies to `src/agents/**`; excludes `!src/agents/tracing/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of agent conversation session storage and history tracking.
- Components requiring embedded local or in-memory persistence with relational querying.

### Rules

- **R-5DEE95FF-001** MUST: Database connections MUST be configured with write-ahead logging journal mode and a busy timeout to handle concurrent database access.

### Verify

- Discover and execute the project test suite targeting the session persistence and database integration components.
- Discover and execute concurrency and stress test commands to validate thread-safety and connection quarantine handling under contention.

**Accept when:**

- All unit and integration tests for session storage, message branching, and turn compaction pass without database lock or serialization errors.
- Database connections release cleanly upon session closure with zero quarantined connection leaks.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites exercising concurrent session read and write workloads.
- Verified by: Peer code review verifying adherence to transactional boundary patterns and connection locking conventions.
- Violation handling: Code changes introducing unhandled SQLite connection concurrency or non-atomic multi-table writes will be blocked at pull request review.
- Violation handling: Test failures exhibiting connection leaks or lock timeouts will prevent deployment.
- Exception process: Proposals to introduce alternative storage backends must be submitted through an architectural decision record review approved by the technical lead.
</enforcement>
