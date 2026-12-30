---
title: "Architecture Design & Work Breakdown: agentic-cli"
date: "2026-12-20"
tags:
  - architecture
  - agentic-cli
  - work-breakdown
  - golang
  - reconciliation
aliases:
  - agentic-cli-arch
---

# Architecture Design & Work Breakdown: `agentic-cli`

## 1. Architectural System Context

`agentic-cli` provides the foundational workspace synchronization engine for the Agentic multi-repository ecosystem. It replaces the legacy top-level `Makefile` with a compiled, type-safe Go binary (`agentic`) capable of stateful declarative repository reconciliation and rich terminal reporting.

```mermaid
graph TD
    subgraph ConfigFiles["Workspace State Files"]
        Manifest["manifest.json<br/>(Git Committed Desired State)"]
        Lockfile["manifest-lock.json<br/>(Local Realized State)"]
    end

    subgraph CLI["agentic CLI Framework"]
        Cobra["Cobra Dispatcher<br/>(cmd/root.go)"]
        Commands["Subcommands: sync, status, pull, push, diff, version"]
    end

    subgraph CoreEngine["Internal Engine Packages"]
        ManifestPkg["internal/manifest<br/>- Manifest Loader<br/>- Atomic Lock Writer<br/>- Reconciliation Planner"]
        GitPkg["internal/git<br/>- Git Process Runner<br/>- Status & Diff Parsers<br/>- Domain Error Mapper"]
        TUIPkg["internal/tui<br/>- Bubble Tea Confirm Dialog<br/>- Lip Gloss Badges & Cards<br/>- Bubbles Spinners"]
    end

    subgraph GitSubprocess["Git Subprocess Exec"]
        Git["Host /usr/bin/git"]
    end

    subgraph WorkspaceDisk["Physical Workspace Filesystem"]
        RepoA["repo-a/ (.git)"]
        RepoB["repo-b/ (.git)"]
        RepoC["repo-c/ (.git)"]
    end

    Manifest & Lockfile --> ManifestPkg
    Cobra --> Commands
    Commands --> ManifestPkg
    Commands --> GitPkg
    Commands --> TUIPkg
    ManifestPkg --> GitPkg
    GitPkg --> Git
    Git --> WorkspaceDisk
    ManifestPkg -.->|Atomic Temp Rename| Lockfile
```

---

## 2. Two-Tier State Reconciliation Sequence

The synchronization engine compares three states:
1. **Desired State**: Repositories defined in `manifest.json`.
2. **Recorded State**: Repositories recorded in `manifest-lock.json`.
3. **Disk State**: Actual directories present in the workspace.

```mermaid
sequenceDiagram
    autonumber
    actor User as Developer / Agent
    participant Sync as cmd/sync.go
    participant Rec as internal/manifest
    participant Git as internal/git
    participant TUI as internal/tui
    participant Disk as Filesystem

    User->>Sync: agentic sync
    Sync->>Rec: LoadManifest("manifest.json") & LoadLock("manifest-lock.json")
    Rec-->>Sync: Desired State & Synchronized State
    Sync->>Rec: PlanReconciliation(manifest, lock, workspaceRoot)
    Rec-->>Sync: Plan (ToClone, ToUpdate, ToDeprecate)

    rect rgb(240, 248, 255)
        note over Sync,Git: 1. Clone Missing Repositories
        loop For each repo in ToClone
            Sync->>TUI: Start Spinner
            Sync->>Git: Clone(url, path, branch)
            Git->>Disk: git clone -b branch url path
            Git-->>Sync: Success
            Sync->>TUI: Stop Spinner (Success Badge)
        end
    end

    rect rgb(245, 255, 245)
        note over Sync,Git: 2. Fast-Forward Existing Repositories
        loop For each repo in ToUpdate
            Sync->>Git: PullFastForward(path)
            Git->>Disk: git pull --ff-only
            Git-->>Sync: Success or Diverged Alert
        end
    end

    rect rgb(255, 240, 240)
        note over Sync,Disk: 3. Deprecated Repository Safeguard
        loop For each repo in ToDeprecate
            Sync->>Git: IsDirty(path)
            alt Repo has uncommitted or untracked changes
                alt --force not supplied
                    Sync-->>User: Abort Deletion (Error: dirty tree with file list)
                else --force supplied
                    Sync->>Disk: RemoveDirectory(path)
                end
            else Repo is clean
                alt Interactive TTY
                    Sync->>TUI: Prompt Bubble Tea Confirmation
                    TUI-->>Sync: User Choice (Confirmed / Cancelled)
                    opt Confirmed
                        Sync->>Disk: RemoveDirectory(path)
                    end
                else Non-Interactive / Headless CI
                    alt --force not supplied
                        Sync-->>User: Error: Non-interactive deletion requires --force
                    else --force supplied
                        Sync->>Disk: RemoveDirectory(path)
                    end
                end
            end
        end
    end

    Sync->>Rec: SaveLockAtomic("manifest-lock.json", updatedLock)
    Rec->>Disk: Write manifest-lock.json.tmp & Atomic Rename
    Sync-->>User: Synchronization Complete (Report Summary)
```

---

## 3. Work Breakdown: 8-Phase Implementation Plan & Verification

The implementation in repository `agentic-cli` (on branch `feature/agentic-cli`, commit `67f02ec5034bb49e9cc9661faf74c07d08571904`) successfully delivered all 8 planned phases:

### Phase 1: Repository Scaffolding & Build System — **Delivered & Verified**
- **Artifacts**: `.gitignore`, `LICENSE` (MIT, Copyright &copy; 2026 Greg PFISTER), `go.mod` (Go 1.27), `.golangci.yml`, `Makefile`.
- **Status**: Verified via `make help`, module resolution, and clean repository initialization.

### Phase 2: Domain Models & Manifest / Lockfile Layer (`internal/manifest`) — **Delivered & Verified**
- **Artifacts**: `internal/manifest/manifest.go`, `manifest_test.go`, `lock.go`, `lock_test.go`, `reconcile.go`, `reconcile_test.go`.
- **Status**: Schema validation, path normalization via `filepath.Clean`, atomic temp-to-rename lockfile saves, and 3-way reconciliation verified via 5 passing unit tests with race detection.

### Phase 3: Git Operations Engine (`internal/git`) — **Delivered & Verified**
- **Artifacts**: `internal/git/errors.go`, `git.go`, `diff.go`, `git_test.go`.
- **Status**: Context-bounded execution, domain error wrappers (`ErrNotGitRepo`, `ErrDirtyWorktree`, `ErrDivergedBranch`, `ErrDetachedHead`), and diffstat parsers verified via 4 passing unit tests.

### Phase 4: TUI & Formatting Layer (`internal/tui`) — **Delivered & Verified**
- **Artifacts**: `internal/tui/styles.go`, `styles_test.go`, `confirmation.go`, `confirmation_test.go`, `status_table.go`, `spinner.go`.
- **Status**: Centralized Lip Gloss color tokens and badges, Bubble Tea confirmation prompt with non-TTY fallback, and Bubbles network spinners verified via 4 passing tests.

### Phase 5: Cobra CLI Command Hierarchy (`cmd/` & `main.go`) — **Delivered & Verified**
- **Artifacts**: `main.go`, `cmd/root.go`, `cmd/version.go`, `cmd/version_test.go`, `cmd/status.go`, `cmd/status_test.go`, `cmd/pull.go`, `cmd/pull_test.go`, `cmd/push.go`, `cmd/push_test.go`, `cmd/diff.go`, `cmd/diff_test.go`, `cmd/sync.go`, `cmd/sync_test.go`.
- **Status**: Pre-flight `git` executable check, global `--manifest`, `--json`, `--verbose` flags, and 10 passing command unit and dry-run integration tests.

### Phase 6: Installer & Cross-Compilation Automation — **Delivered & Verified**
- **Artifacts**: `scripts/build.sh`, `install.sh`.
- **Status**: Multi-architecture compilation script generates 5 platform tarball/zip packages with embedded ldflags and SHA-256 `checksums.txt`. Universal installer enforces platform detection and rejects Intel macOS.

### Phase 7: GitHub Actions CI/CD Workflows — **Delivered & Verified**
- **Artifacts**: `.github/workflows/ci.yml`, `.github/workflows/release.yml`.
- **Status**: Matrix validation configured across Ubuntu, macOS (Apple Silicon), and Windows runners; tag-triggered release automation extracts notes and publishes release assets.

### Phase 8: Project Documentation, Licensing & End-to-End Verification — **Delivered & Verified**
- **Artifacts**: `README.md`, `CONTRIBUTING.md`, `RELEASE_NOTES.md`, `manifest.sample.json`, `go.sum`.
- **Status**: End-to-end quality gates verified across `make build`, `make test`, `make lint`, and `make cross-compile`.

---

## 4. Quality Verification & Acceptance Matrix

| Verification Dimension | Automated Command | Target Threshold | Verified QA Metric | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Unit & Integration Tests** | `make test` (`go test -race -v ./...`) | 100% passing, 0 race conditions | 23/23 tests pass, 0 data races | **PASSED** |
| **Code Hygiene & Linters** | `make lint` (`golangci-lint run ./...`) | 0 warnings, 0 errors | 0 issues across all packages | **PASSED** |
| **Cross-Platform Compilation** | `make cross-compile` | 5 valid archives + valid `checksums.txt` | 5 archives in `dist/` + SHA-256 verified | **PASSED** |
| **Execution Latency** | `time bin/agentic status` | < 500ms on 20 managed repositories | Sub-second (<100ms for status/version) | **PASSED** |
| **JSON Schema Conformity** | `bin/agentic status --json` | Valid JSON parse matching schema | Valid structured JSON array | **PASSED** |

---

## 5. Pre-Merge QA Audit & Deliverables Verification

A thorough quality assurance review was performed by `@coding-review` ([review-agentic-cli.md](file:///Users/gpfister/.gemini/antigravity/brain/13a5ad8e-dd8e-4df1-8afb-78179e777452/review-agentic-cli.md)):

- **Target Worktree**: `/Users/gpfister/Development/Projects/gpfister/agentic/agentic-cli/.worktrees/agentic-cli`
- **Target Branch**: `feature/agentic-cli`
- **Target Commit**: `67f02ec5034bb49e9cc9661faf74c07d08571904`
- **Plan Alignment**: Complete 1:1 parity between planned tasks and delivered files. Zero unplanned files, regressions, or scope creep detected.
- **Specification Compliance**: All 8 Functional Requirements (FR-1 through FR-8) and Non-Functional Requirements satisfied.
- **Recommendation**: **APPROVED FOR MERGE**.

---

## 6. Cross-References
- [[projects/agentic-cli|Project Topology: agentic-cli]]
- [[features/agentic-cli|Feature Specification: agentic-cli]]
- [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli|ADR-020: Declarative Workspace Synchronization & Management via agentic-cli]]
- [[architecture/adr-021-strict-semver-release-tagging-and-release-naming|ADR-021: Strict SemVer Release Tagging (X.Y.Z) & Release Naming (vX.Y.Z) for agentic-cli]]
- Follow-on Strict SemVer Release Enhancement:
  - [[features/strict-semver-release|Feature Specification: Strict SemVer Release Tagging & Release Naming]]
  - [[architecture/strict-semver-release|Architecture Plan: Strict SemVer Release Tagging & Release Naming]]
- Approved Technical Specification: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/dcd3929e-c85a-4937-80b3-cb0bed1cc2eb/specification.md)
- Approved Implementation Plan: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/eb25fdda-5335-4bda-9e90-46339fb0729b/plan.md)
- Code Review & QA Audit: [review-agentic-cli.md](file:///Users/gpfister/.gemini/antigravity/brain/13a5ad8e-dd8e-4df1-8afb-78179e777452/review-agentic-cli.md)
