---
title: "agentic-cli Project Specification & Topology"
date: "2026-12-20"
tags:
  - project
  - agentic-cli
  - golang
  - cli
  - workspace-management
aliases:
  - agentic-cli
  - agentic
---

# `agentic-cli` — Workspace Synchronization & Management Tool

## 1. Project Overview & Identification
`agentic-cli` is a high-performance, cross-platform workspace synchronization and multi-repository management command-line tool implemented in Go 1.27. It compiles to a standalone, dependency-free binary named `agentic`.

Designed as the core coordination utility for multi-repository Agentic ecosystems, `agentic-cli` replaces brittle shell-scripted Makefiles and ad-hoc Git loops with a robust, declarative two-tier state reconciliation engine.

- **Module Path**: `github.com/gpfister/agentic-cli`
- **Binary Name**: `agentic`
- **Primary Remote**: `git@github.com:gpfister/agentic-cli.git`
- **Default Branch**: `main`
- **Latest Release**: `v1.0.0` (Git Tag: `1.0.0`, commit `92f80dc`)
- **Runtime Toolchain**: Go 1.27
- **License**: MIT License (Copyright &copy; 2026 Greg PFISTER)

---

## 2. Architecture & Design Principles

```mermaid
flowchart TD
    subgraph DeclarativeState["Declarative Two-Tier State"]
        Manifest["manifest.json<br/>(Committed Desired State)"]
        Lockfile["manifest-lock.json<br/>(Local Synchronized State)"]
    end

    subgraph CLI["agentic CLI Binary (cmd/)"]
        RootCmd["agentic (root.go)"]
        SyncCmd["sync (sync.go)"]
        StatusCmd["status / st (status.go)"]
        PullCmd["pull (pull.go)"]
        PushCmd["push (push.go)"]
        DiffCmd["diff (diff.go)"]
        VersionCmd["version (version.go)"]
    end

    subgraph CoreEngine["Core Engine Layers (internal/)"]
        Reconciler["internal/manifest<br/>(Reconciliation Planner & Atomic IO)"]
        GitOps["internal/git<br/>(Safe Git Execution & Diff Parser)"]
        TUI["internal/tui<br/>(Lip Gloss Badges, Cards & Bubble Tea Prompts)"]
    end

    subgraph Workspace["Multi-Repo Workspace"]
        Repo1["repo-1/ (.git)"]
        Repo2["repo-2/ (.git)"]
        RepoN["repo-n/ (.git)"]
    end

    RootCmd --> SyncCmd & StatusCmd & PullCmd & PushCmd & DiffCmd & VersionCmd
    SyncCmd --> Reconciler
    StatusCmd & PullCmd & PushCmd & DiffCmd --> GitOps
    Reconciler --> GitOps
    SyncCmd & StatusCmd --> TUI
    GitOps --> Workspace
    Manifest & Lockfile <--> Reconciler
```

### 2.1 Core Architectural Invariants
1. **Declarative State Model**:
   - Desired state is explicitly tracked in `manifest.json` (committed to source control).
   - Realized synchronized state is cached in `manifest-lock.json` (local, Git-ignored, updated atomically via temp file rename).
2. **Data Loss Prevention**:
   - Zero unintentional deletions: removing a repository from `manifest.json` marks it as deprecated.
   - Deletion of deprecated repositories is blocked if uncommitted changes or untracked files are present, unless `--force` is explicitly provided.
   - Interactive Bubble Tea confirmation prompts for TTY terminals; strict `--force` requirement in non-interactive CI environments.
3. **Fast-Forward Invariant**:
   - Synchronization pulls strictly enforce `git pull --ff-only` to guarantee local development branches never suffer accidental merge commits or detached conflicts.
4. **Sub-Second Execution**:
   - High-throughput parallel Git status queries using bounded worker goroutine pools (< 500ms execution across 20 repositories).

---

## 3. Repository File Layout

```text
agentic-cli/
├── .github/
│   └── workflows/
│       ├── ci.yml               # PR validation, linting, cross-platform unit tests, build matrix (golangci-lint v1.64.6)
│       └── release.yml          # Tag-driven multi-arch compilation, release notes, asset upload (trigger: [0-9]+.[0-9]+.[0-9]+*, name: vX.Y.Z)
├── cmd/
│   ├── root.go                  # Root command definition, global flags (--manifest, --json, --verbose)
│   ├── sync.go                  # Reconciliation command with interactive Bubble Tea prompts
│   ├── status.go                # Status command (alias: st) with Lip Gloss cards and badges
│   ├── pull.go                  # Fast-forward pull command across all repositories
│   ├── push.go                  # Push active branches with upstream validation
│   ├── diff.go                  # Concise git diff stats across repositories
│   └── version.go               # Semantic version, commit SHA, build date, platform info
├── internal/
│   ├── git/                     # Safe Git abstraction layer
│   │   ├── git.go               # Command runner, branch detection, status inspection
│   │   ├── diff.go              # Diff and stat parsers
│   │   └── errors.go            # Custom Git domain error definitions
│   ├── manifest/                # Manifest and lockfile parsing, serialization, and diffing
│   │   ├── manifest.go          # manifest.json structures and schema validation
│   │   ├── lock.go              # manifest-lock.json management and atomic writes
│   │   └── reconcile.go         # Diff calculation (to clone, to update, to delete)
│   └── tui/                     # Charmbracelet Bubble Tea / Lip Gloss / Bubbles components
│       ├── confirmation.go      # Interactive confirmation model for repo deletions
│       ├── status_table.go      # Styled Lip Gloss repository card and status views
│       ├── spinner.go           # Progress and spinner wrappers
│       └── styles.go            # Color palette, Lip Gloss token definitions, badges
├── scripts/
│   └── build.sh                 # Local multi-arch compilation script
├── .gitignore                   # Go build artifacts, IDE files, manifest-lock.json
├── .golangci.yml                # Strict linting configuration
├── CONTRIBUTING.md              # Contributor guidelines
├── go.mod                       # Go 1.27 module definition
├── go.sum                       # Dependency checksums
├── install.sh                   # Multi-platform bootstrap installation script (fallback 1.0.0, input sanitization)
├── LICENSE                      # MIT License (Copyright 2026 Greg PFISTER)
├── Makefile                     # Developer targets (build, test, lint, cross-compile, install)
├── README.md                    # Comprehensive usage, architecture, and configuration guide
└── RELEASE_NOTES.md             # Release history and release notes source
```

---

## 4. Multi-Architecture Compilation Matrix

`agentic-cli` compiles to native binaries for exactly 5 target OS and architecture pairs:

| Platform OS | Target Arch | Binary File | Archive Format |
| :--- | :--- | :--- | :--- |
| **Darwin (macOS)** | `arm64` (Apple Silicon) | `agentic` | `agentic_darwin_arm64.tar.gz` |
| **Linux** | `amd64` | `agentic` | `agentic_linux_amd64.tar.gz` |
| **Linux** | `arm64` | `agentic` | `agentic_linux_arm64.tar.gz` |
| **Windows** | `amd64` | `agentic.exe` | `agentic_windows_amd64.zip` |
| **Windows** | `arm64` | `agentic.exe` | `agentic_windows_arm64.zip` |

> [!IMPORTANT]
> macOS `amd64` (Intel) is strictly unsupported. The bootstrap installer `install.sh` actively detects and rejects Intel macOS targets.

---

## 5. Development & Verification Guide

### 5.1 Build Targets
```bash
# Build native binary for host machine
make build

# Run comprehensive test suite with race detector
make test

# Execute strict static analysis and linting
make lint

# Cross-compile all 5 target platform archives and checksums
make cross-compile

# Install binary to $GOPATH/bin
make install
```

### 5.2 Verification Checklist
- [x] Approved Technical Specification: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/dcd3929e-c85a-4937-80b3-cb0bed1cc2eb/specification.md)
- [x] Approved Implementation Plan: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/eb25fdda-5335-4bda-9e90-46339fb0729b/plan.md)
- [x] Source implementation in `agentic-cli/` on branch `feature/agentic-cli` (commit `67f02ec5034bb49e9cc9661faf74c07d08571904`)
- [x] Verification across Unit Tests (`make test`), Linter (`make lint`), and Cross-Compile (`make cross-compile`)

### 5.3 Quality Assurance Audit & Deliverables Verification
- **Auditor**: `@coding-review` (Quality Assurance Lead)
- **Review Report**: [review-agentic-cli.md](file:///Users/gpfister/.gemini/antigravity/brain/13a5ad8e-dd8e-4df1-8afb-78179e777452/review-agentic-cli.md)
- **Delivered Deliverables**: 44 files, 3,712 lines of Go code.
- **Unit & Race Tests**: 100% pass (23 tests across `cmd`, `internal/git`, `internal/manifest`, `internal/tui`), 0 data races.
- **Static Analysis**: `golangci-lint` reports 0 issues.
- **Cross-Compilation**: 5 release archives generated in `dist/` with valid SHA-256 `checksums.txt`.
- **Smoke Tests**: `bin/agentic version` and `bin/agentic status --manifest manifest.sample.json --json` verified.
- **Merge Status**: **APPROVED FOR MERGE**.

### 5.4 Strict SemVer Release 1.0.0 & Release Naming Finalization
- **Feature Specification**: [[features/strict-semver-release|Strict SemVer Release Tagging (X.Y.Z) & Release Naming (vX.Y.Z)]]
- **Architecture Plan**: [[architecture/strict-semver-release|Architecture Plan: Strict SemVer Release Tagging]]
- **Architecture Decision**: [[architecture/adr-021-strict-semver-release-tagging-and-release-naming|ADR-021]]
- **Release Commit**: `92f80dc` on `main` (`fix(release): enforce strict semver tags, set release title with v prefix, fix ci lint version, and update install.sh`)
- **Git Tag**: `1.0.0` (Strict SemVer without `v` prefix)
- **GitHub Release**: `v1.0.0` (Latest release, published with 5 platform archives and `checksums.txt`)
- **CI / Linter Verification**: `golangci-lint` pinned to `v1.64.6`, `make lint` passing cleanly
- **Bootstrap Distribution**: `install.sh` verified with fallback `1.0.0` and `VERSION="${VERSION#v}"` input sanitization

### 5.5 Telemetry Surveillance & Release Verification
- **Telemetry Monitor**: `@coding-monitor` (Telemetry Surveillance Specialist)
- **Monitoring Report**: [[monitoring/agentic-cli-v1-0-0|Release 1.0.0 Monitoring & Telemetry Verification]]
- **Workflow Run**: GitHub Actions run [`50665564394`](https://github.com/gpfister/agentic-cli/actions/runs/50665564394) completed in 1m13s (`success`)
- **Anomalies Observed**: None (0 stream anomalies detected)
- **Cryptographic Integrity**: All 6 release assets verified against SHA-256 `checksums.txt`
- **Bootstrap Verification**: `install.sh` executed with `AGENTIC_VERSION=1.0.0`, installing `agentic` binary to `/Users/gpfister/.local/bin/agentic`
- **Installed Version Verification**:
  ```text
  agentic version 1.0.0 (commit: 92f80dcb756113c3cba09bde14c29f7caed42947, built: 2026-12-20T18:50:26Z, go1.27.5 darwin/arm64)
  ```

---

## 6. Cross-References
- [[features/agentic-cli|Feature Specification: agentic-cli]]
- [[architecture/agentic-cli|Architecture Design & Work Breakdown: agentic-cli]]
- [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli|ADR-020: Declarative Workspace Synchronization & Management via agentic-cli]]
- [[architecture/adr-021-strict-semver-release-tagging-and-release-naming|ADR-021: Strict SemVer Release Tagging (X.Y.Z) & Release Naming (vX.Y.Z) for agentic-cli]]
- [[features/strict-semver-release|Feature Specification: Strict SemVer Release Tagging & Release Naming]]
- [[architecture/strict-semver-release|Architecture Plan: Strict SemVer Release Tagging & Release Naming]]
- [[monitoring/agentic-cli-v1-0-0|Release 1.0.0 Monitoring & Telemetry Verification]]
- [[monitoring/index|Monitoring & Telemetry Index]]
- [[architecture/overview|Workspace Architecture Overview]]
- Code Review & QA Audit: [review-agentic-cli.md](file:///Users/gpfister/.gemini/antigravity/brain/13a5ad8e-dd8e-4df1-8afb-78179e777452/review-agentic-cli.md)
