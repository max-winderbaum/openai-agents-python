---
version: 2
name: 9e01d872-7b53-4217-8edf-363f4242b306-adoption-of-sqlite3-for-agent-conversation-session-storage-database-schemas-enforce-relational-integrity-primary
description: "Adoption of sqlite3 for Agent Conversation Session Storage: Database Schemas Enforce Relational Integrity Primary"
metadata:
  actual:
    adr_id: 9e01d872-7b53-4217-8edf-363f4242b306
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

# Adoption of sqlite3 for Agent Conversation Session Storage: Database Schemas Enforce Relational Integrity Primary

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Agent memory subsystems require reliable persistence for conversation turns, message metadata, and execution analytics across interactive runs.
- Components require support for both zero-overhead transient storage during testing or ephemeral sessions and persistent file-backed storage across executions.
- Concurrent execution environments require transactional isolation, thread safety, and write-ahead logging to prevent database corruption and handle simultaneous operations.

## Problem Statement

Agent execution frameworks need a lightweight, self-contained persistence mechanism for conversation history and branching metadata that supports both ephemeral in-memory operation and durable file storage without mandating external infrastructure dependencies or compromising relational transactional integrity.

## Decision

- **R-9E01D872-001** MUST: Database schemas MUST enforce relational integrity using primary keys, indexed foreign keys with cascading deletions, and structured indexes over session identifiers and sequence counters.

## Policy Block

In scope:

- Implementation of agent conversation session storage and history tracking.
- Components requiring embedded local or in-memory persistence with relational querying.

Out of scope:

- External distributed database backends and remote storage engines.
- Stateless agent executions that do not persist conversation turns.

## Rationale

- Using the standard library sqlite3 module provides zero-dependency, self-contained persistence across deployment environments without external service orchestration.
- Configuring write-ahead logging and immediate transactions provides transactional safety and concurrency for agent turns while maintaining relational consistency across message structures.
- Relational indexing and cascade constraints allow efficient pagination, turn aggregation, and branching management directly through standard SQL queries.

## Consequences

Positive:

- Embedded relational persistence eliminates external operational dependencies for local and transient sessions.
- ACID transactional guarantees prevent partial conversation writes and orphaned message records.
- Standard relational schema structures facilitate efficient turn-based querying, branching, and usage tracking.

Negative:

- Database writes are bound by single-writer SQLite limitations, requiring transaction serialization under concurrent execution.
- File-backed multi-threaded or multi-process concurrency requires careful locking and busy-timeout configuration.
- Scaling horizontally across distributed nodes requires eventual migration to remote database storage services.

## Alternatives

- External Relational Database Engine (rejected)
  Rejected because: Introduces external infrastructure complexity, network latency, and operational overhead unsuitable for local agent runtimes and isolated test suites.
  When valid: Valid when horizontal multi-node scaling and centralized multi-tenant database clusters are strictly required.
- Flat File or Unstructured Document Storage (rejected)
  Rejected because: Lacks atomic multi-table transactions, indexing, foreign key constraints, and concurrent access protections needed for complex branching and usage analytics.
  When valid: Valid for simple single-turn append-only logs where relational queries and transaction rollback are unnecessary.

## Risks

- Database locked errors during high-frequency concurrent writes to file-backed stores.
  Mitigation: Configure write-ahead logging mode, set explicit busy timeouts with exponential backoff, and serialize write operations through internal locks.
  Owner: engineering team
- Resource leakage from unclosed or orphaned database connection handles in failed execution threads.
  Mitigation: Implement centralized connection tracking with automatic eviction of exited thread handles and quarantined closure of corrupted connections.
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
- Initialize database connections with write-ahead logging pragmas before executing any schema definitions or data queries.
- Maintain atomic transaction blocks when adding messages and corresponding structural metadata to guarantee that no orphaned records remain upon unexpected cancellation.

## Continuation Context

Verify commands:

- Discover and execute the project test suite targeting the session persistence and database integration components.
- Discover and execute concurrency and stress test commands to validate thread-safety and connection quarantine handling under contention.

Accept when:

- All unit and integration tests for session storage, message branching, and turn compaction pass without database lock or serialization errors.
- Database connections release cleanly upon session closure with zero quarantined connection leaks.

## Enforcement

- Verified by: Automated continuous integration test suites exercising concurrent session read and write workloads.
- Verified by: Peer code review verifying adherence to transactional boundary patterns and connection locking conventions.
- Violation handling: Code changes introducing unhandled SQLite connection concurrency or non-atomic multi-table writes will be blocked at pull request review.
- Violation handling: Test failures exhibiting connection leaks or lock timeouts will prevent deployment.
- Exception process: Proposals to introduce alternative storage backends must be submitted through an architectural decision record review approved by the technical lead.
