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

## 3. Work Breakdown: 8-Phase Implementation Plan

The implementation in repository `agentic-cli` (on branch `feature/agentic-cli`) follows an 8-phase execution plan:

### Phase 1: Repository Scaffolding & Build System
- **1.1 Workspace Setup**: Create `.gitignore` (ignoring `bin/`, `dist/`, `manifest-lock.json`, `.worktrees/`), `LICENSE` (MIT, Greg PFISTER 2026).
- **1.2 Go Toolchain & Makefile**: Initialize Go 1.27 module (`github.com/gpfister/agentic-cli`), `.golangci.yml`, and `Makefile` (`build`, `test`, `lint`, `cross-compile`, `install`, `clean`). Add core dependencies (`cobra`, `bubbletea`, `lipgloss`, `bubbles`, `term`).

### Phase 2: Domain Models & Manifest / Lockfile Layer (`internal/manifest`)
- **2.1 Manifest Model & Validation**: Define `Manifest`, `RepositoryConfig`, protocol validation (`ssh`/`https`), path sanitization via `filepath.Clean`.
- **2.2 Atomic Lockfile Management**: `ManifestLock`, `SynchronizedRepo`, atomic writes via temporary file swap (`Sync()` + `os.Rename`).
- **2.3 Reconciliation Engine**: Compute `ToClone`, `ToUpdate`, and `ToDeprecate` action sets.

### Phase 3: Git Operations Engine (`internal/git`)
- **3.1 Command Runner & Domain Errors**: Context-aware execution bounds, errors (`ErrDirtyWorktree`, `ErrDivergedBranch`, `ErrDetachedHead`). Implement `Clone`, `Fetch`, `PullFastForward`, `Push`, `IsDirty`, `GetStatus`.
- **3.2 Diff Statistics Parser**: Parse `git diff --stat` output, unit tests with temporary bare/local Git repositories.

### Phase 4: TUI & Formatting Layer (`internal/tui`)
- **4.1 Lip Gloss Styles & Palette**: Terminal detection (`term.IsTerminal`), brand cyan/magenta palette, status badges (`[CLEAN]`, `[MODIFIED]`, `[AHEAD]`, `[BEHIND]`).
- **4.2 Bubble Tea Confirmation Model**: Interactive keyboard navigation (`y`/`n`/enter/arrows), safe non-TTY fallback.
- **4.3 Status Widgets & Spinners**: Tabular status renderer and Bubbles spinner integration.

### Phase 5: Cobra CLI Command Hierarchy (`cmd/` & `main.go`)
- **5.1 Root Command & Version**: Global flags (`--manifest`, `--json`, `--verbose`), pre-flight `git` executable check, build provenance metadata.
- **5.2 Status Command (`agentic status`, `st`)**: Bounded concurrent worker queries across repositories, dual Lip Gloss / JSON rendering.
- **5.3 Pull & Push Commands**: Batch fast-forward pulls and ahead-branch pushes.
- **5.4 Diff Command**: Selective diff stats for modified repositories.
- **5.5 Sync Command**: End-to-end reconciliation pipeline with dry-run support.

### Phase 6: Installer & Cross-Compilation Automation
- **6.1 Multi-Architecture Build Script (`scripts/build.sh`)**: Compiles 5 target archives with embedded ldflags and generates SHA-256 `checksums.txt`.
- **6.2 Universal Bootstrap Installer (`install.sh`)**: Automated OS/Arch detection, macOS Intel rejection, checksum validation, and installation to `/usr/local/bin`.

### Phase 7: GitHub Actions CI/CD Workflows
- **7.1 PR Validation (`.github/workflows/ci.yml`)**: Linting (`golangci-lint`), cross-platform tests (Ubuntu, macOS arm64, Windows), dry-run cross-compilation.
- **7.2 Release Automation (`.github/workflows/release.yml`)**: Tag-triggered release packaging, changelog extraction, and GitHub Release asset publishing.

### Phase 8: Project Documentation, Licensing & End-to-End Verification
- **8.1 Documentation**: Comprehensive `README.md`, `CONTRIBUTING.md`, `RELEASE_NOTES.md`, and `manifest.sample.json`.
- **8.2 End-to-End Quality Gates**: Full verification against `make build`, `make test`, `make lint`, and `make cross-compile`.

---

## 4. Quality Verification & Acceptance Matrix

| Verification Dimension | Automated Command | Target Threshold |
| :--- | :--- | :--- |
| **Unit & Integration Tests** | `make test` (`go test -race -v ./...`) | 100% passing, 0 race conditions |
| **Code Hygiene & Linters** | `make lint` (`golangci-lint run ./...`) | 0 warnings, 0 errors |
| **Cross-Platform Compilation** | `make cross-compile` | 5 valid archives + valid `checksums.txt` |
| **Execution Latency** | `time bin/agentic status` | < 500ms on 20 managed repositories |
| **JSON Schema Conformity** | `bin/agentic status --json` | Valid JSON parse matching schema |

---

## 5. Cross-References
- [[projects/agentic-cli|Project Topology: agentic-cli]]
- [[features/agentic-cli|Feature Specification: agentic-cli]]
- [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli|ADR-020: Declarative Workspace Synchronization & Management via agentic-cli]]
- Approved Technical Specification: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/dcd3929e-c85a-4937-80b3-cb0bed1cc2eb/specification.md)
- Approved Implementation Plan: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/eb25fdda-5335-4bda-9e90-46339fb0729b/plan.md)
