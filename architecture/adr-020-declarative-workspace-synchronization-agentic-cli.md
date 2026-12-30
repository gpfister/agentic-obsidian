---
adr_id: "020"
title: "Declarative Multi-Repository Workspace Synchronization via agentic-cli"
status: "accepted"
date: "2026-12-20"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/dcd3929e-c85a-4937-80b3-cb0bed1cc2eb/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/eb25fdda-5335-4bda-9e90-46339fb0729b/plan.md"
tags:
  - architecture-decision
  - agentic-cli
  - declarative-sync
  - golang
  - cobra
  - bubbletea
  - accepted
aliases:
  - ADR-020
  - adr-020-declarative-workspace-synchronization-agentic-cli
---

# ADR-020: Declarative Multi-Repository Workspace Synchronization via `agentic-cli`

## Context
The Agentic ecosystem is composed of a federation of standalone Git repositories (companion plugins, web applications, and documentation vaults). Historically, workspace repository management has relied on a top-level `Makefile` executing sequential shell loops over subdirectories (`git clone`, `git pull`, `git status`).

While functional during early prototyping, this shell-driven architecture introduced significant friction:
1. **Lack of Declarative State Tracking**: There was no version-controlled manifest capturing the desired workspace repository topology, nor was there a local lockfile recording actual synchronized commit SHAs.
2. **Unsafe Repository Deletions**: When a repository was deprecated or removed from the workspace configuration, developers had to manually purge directories, risking accidental deletion of uncommitted work or leaving behind orphaned codebases.
3. **Cross-Platform Incompatibility**: Shell-based Makefiles depend heavily on Bash, GNU Make, and Unix utilities, causing operational failures on Windows workstations.
4. **Poor Observability & Terminal UX**: Sequential shell dumps provided poor visibility into ahead/behind commit statuses, uncommitted modifications, and branch alignment.
5. **No Structured Agent Introspection**: Autonomous subagents (such as `@coding-document`, `@coding-review`, and prompt triage hooks) could not query workspace health or Git topologies through machine-readable JSON formats.

## Decision
We establish **`agentic-cli`** as the official, standalone workspace management utility, compiling to a native Go binary named `agentic`.

Key architectural decisions formalized in this ADR:
1. **Language & Framework**: Implemented in **Go 1.27** using the **Cobra** CLI framework for command routing, **Lip Gloss** for terminal styling, **Bubble Tea** for interactive confirmation dialogs, and **Bubbles** for progress spinners.
2. **Two-Tier Declarative State**:
   - `manifest.json` (committed to Git): Declares the desired set of repositories, relative paths, remote URLs, and target branches.
   - `manifest-lock.json` (local, Git-ignored): Tracks the realized synchronized state, checked-out commit SHAs, and synchronization timestamps, written atomically via temporary file replacement.
3. **Reconciliation & Data Loss Protection**:
   - Categorizes repositories into three disjoint sets: `ToClone`, `ToUpdate`, and `ToDeprecate`.
   - Protects against accidental data loss: deprecated repositories containing uncommitted changes or untracked files cannot be removed without an explicit `--force` flag.
   - Enforces interactive confirmation in TTY environments, and strictly requires `--force` in headless CI pipelines (`term.IsTerminal` check).
   - Fast-forward only: Synchronization pulls strictly enforce `git pull --ff-only`.
4. **Multi-Architecture Target Matrix (5 Targets)**:
   - Darwin: `arm64` (Apple Silicon only; Intel macOS is explicitly excluded).
   - Linux: `amd64`, `arm64`.
   - Windows: `amd64`, `arm64`.
5. **Bootstrap Installation (`install.sh`)**:
   - Provides a universal curl-to-bash installation script with automated platform detection, Intel macOS rejection, and SHA-256 checksum verification against GitHub Releases assets.
6. **Machine-Readable Outputs**:
   - All status inspection commands support a global `--json` flag to emit standardized JSON arrays, enabling programmatic introspection by autonomous AI agents.

## Status
**Accepted**

## Consequences

### Positive
- **Deterministic Workspace Topologies**: Every developer and autonomous agent operates against a single source of truth (`manifest.json`).
- **Guaranteed Safety**: Zero accidental deletions of developer work; dirty worktree guards prevent silent data loss.
- **High Performance**: Parallelized Git status queries across repositories complete in under 500ms.
- **True Cross-Platform Support**: Native executables run consistently across macOS (Apple Silicon), Linux, and Windows without external shell dependencies.
- **Autonomous Agent Integration**: Subagents can inspect and verify workspace Git states using structured JSON.

### Negative & Neutral
- Introduces Go 1.27 toolchain requirements for contributors building `agentic-cli` from source (mitigated by pre-compiled binary distribution via `install.sh` and GitHub Releases).
- macOS Intel architecture is unsupported, requiring Apple Silicon for macOS users.
