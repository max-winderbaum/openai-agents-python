---
version: 2
name: baae461a-1d8e-4bb5-aad8-e371114034a1-standard-library-io-module-stream-contract-adoption-workspace-payload-transfer-snapshot-persistence-archive
description: "Standard Library io Module Stream Contract Adoption: Workspace Payload Transfer Snapshot Persistence Archive"
metadata:
  actual:
    adr_id: baae461a-1d8e-4bb5-aad8-e371114034a1
    status: accepted
    candidate_group_id: afe114b0-e821-45bb-90aa-3425a660feb4
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - examples/sandbox/**
      - src/agents/**
      - "!src/agents/tracing/**"
---

# Standard Library io Module Stream Contract Adoption: Workspace Payload Transfer Snapshot Persistence Archive

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `examples/sandbox/**`
- `src/agents/**`

Excludes:
- `src/agents/tracing/**`

## Context

- Sandbox environments exchange heterogeneous binary payloads including full filesystem snapshots, compressed archives, and isolated workspace files across container and remote provider boundaries.
- Unbounded in-memory buffering of container layers or multi-gigabyte workspace archives creates severe out-of-memory risks across concurrent session management processes.
- The standard library io module provides foundational polymorphic stream contracts that unify file-like descriptors, network sockets, chunked generators, and memory buffers.
- Adopting io.IOBase contracts across session interfaces ensures consistent interoperability with standard archive extractors, cryptographic hashing utilities, and external provider transports.

## Problem Statement

Managing file operations, workspace snapshots, and archive transfers across disparate execution environments and sandbox provider backends requires a unified data exchange contract. Passing raw byte arrays exhausts system memory under large workloads, while relying directly on local filesystem paths breaks abstraction across remote container boundaries. A standardized, non-buffering stream abstraction is required to safely move data across execution boundaries while maintaining compatibility with standard stream consumers.

## Decision

- **R-BAAE461A-001** MUST: All workspace payload transfer, snapshot persistence, archive extraction, and file input/output boundaries MUST accept and return streaming interfaces adhering to standard library io.IOBase contracts rather than raw bytes or filesystem path references.

## Policy Block

In scope:

- Binary data transfer operations between host processes, sandbox sessions, provider extensions, snapshot stores, and archive processing pipelines.

Out of scope:

- In-memory string manipulation, structured metadata serialization, and fixed-size process execution commands where full payload buffering is negligible.

## Rationale

- Pervasive evidence across 36 files demonstrates that io and io.IOBase derived adapters consistently encapsulate file, workspace, and archive input/output.
- Enforces predictable and bounded memory footprints across concurrent sandbox sessions by processing arbitrary-sized payloads in chunks.
- Enables polymorphic integration where custom iterators, byte streams, and filesystem handles satisfy the same contract across different provider backends.

## Consequences

Positive:

- Memory utilization remains constant and bounded regardless of archive or snapshot volume size.
- Core sandbox contracts remain decoupled from specific transport mediums or local filesystem layouts.
- Custom stream adapters integrate transparently with standard library hashing, compression, and serialization utilities.

Negative:

- Implementers must manage stream lifecycles, state tracking, and explicit finalization to avoid resource leakage.
- Non-seekable stream sources require specialized buffering adapters when downstream consumers mandate rewind or repositioning semantics.

## Alternatives

- Contiguous In-Memory Byte Buffer Exchange (rejected)
  Rejected because: Materializing full archives and snapshots into contiguous memory buffers causes memory exhaustion and excessive garbage collection pressure under production workloads.
  When valid: Micro-payloads with strictly bounded sizes below several kilobytes where stream overhead exceeds allocation costs.
- Host Filesystem Path Staging (rejected)
  Rejected because: Staging all payload transfers through temporary host filesystem paths increases disk I/O contention, complicates cleanup lifecycles, and fails across distributed or serverless environments lacking shared local disk volumes.
  When valid: Monolithic single-node systems where shared local storage is guaranteed and native operating system descriptor passing is required.

## Risks

- Leaked stream resources and underlying file descriptors caused by unfinalized or prematurely interrupted stream consumption.
  Mitigation: Enforce explicit close delegation in custom io.IOBase implementations and wrap consumption in asynchronous and synchronous context managers.
  Owner: Sandbox Architecture Team
- Stream position errors or unsupported seek operations when downstream consumers expect random access on sequential stream adapters.
  Mitigation: Implement capability inspection via seekable and readable queries before invoking non-sequential operations.
  Owner: Core Infrastructure Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing custom io.IOBase adapters, always implement both read and readinto methods to optimize buffer copying semantics across varied callers.
- Ensure that adapter finalization hooks idempotently invoke close on the underlying iterator or source to prevent leaking file descriptors or network handles.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the unit and integration test suites validating stream adapters and archive handling.
- Discover the project type checker and execute static analysis across sandbox session interfaces to verify io.IOBase contract compliance.

Accept when:

- All stream adapter and session file transfer test suites complete with zero failures and confirm bounded memory consumption during large payload transfers.
- Static type analysis verifies that public read, write, persist, and hydrate signatures adhere strictly to io.IOBase interface types.

## Enforcement

- Verified by: Automated continuous integration pipeline executing test suites with memory and leak assertions.
- Verified by: Static type checking validating stream interface typing on all public session contracts.
- Verified by: Peer code review verifying stream closure, resource cleanup, and absence of unbounded memory buffering.
- Violation handling: Pull requests introducing unbounded payload buffering or violating io.IOBase contract compliance are blocked by automated continuous integration gates.
- Exception process: Exceptions for micro-payloads or synchronous diagnostic utilities must be reviewed and approved by the architecture review board with documented memory impact analysis.
