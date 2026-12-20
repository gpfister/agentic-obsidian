---
title: "Feature Specification: agentic-cli"
date: "2026-12-20"
tags:
  - feature
  - agentic-cli
  - cobra
  - bubbletea
  - git-orchestration
aliases:
  - agentic-cli-feature
---

# Feature Specification: `agentic-cli`

## 1. Summary & User Need

In the multi-repository Agentic workspace, maintaining repository synchronization across multiple independent Git repositories (`agentic-coding-plugin`, `agentic-design-plugin`, `agentic-obsidian`, etc.) has historically depended on shell loops inside a root `Makefile`.

This approach presented critical usability and safety gaps:
- **No Declarative Desired State**: Developers and autonomous agents lacked a central manifest declaring repository topology and tracking synchronized states.
- **Accidental Loss or Directory Clutter**: Removing a repository entry left orphaned directories, or risking deletion of uncommitted developer edits.
- **Platform Incompatibilities**: Makefile shell loops depended on Bash, GNU Make, and Unix tools, failing on native Windows.
- **Lack of Structured Agent Introspection**: Autonomous subagents could not query workspace health, branch tracking, or commit statuses via structured JSON.

`agentic-cli` solves these challenges by introducing `agentic`, a compiled Go 1.27 CLI binary with Charmbracelet TUI visualizations and machine-readable JSON outputs.

---

## 2. Functional Requirements (FR)

### FR-1: Manifest & Lockfile Specification
- **`manifest.json` (Committed Desired State)**:
  - Stored at `./manifest.json` (or specified via `--manifest <path>`).
  - Declares schema version, protocol (`"ssh"` or `"https"`), organization, and repository list.
  - Each repository defines: `name`, `path`, `url`, and target `branch`.
- **`manifest-lock.json` (Local Realized State)**:
  - Stored at `./manifest-lock.json` alongside `manifest.json`.
  - Excluded from Git (`.gitignore`).
  - Written atomically via temporary file replacement (`manifest-lock.json.tmp` -> rename).
  - Tracks `last_synced` timestamp and active commit SHA per repository.
- **Reconciliation Engine**:
  - Automatically calculates disjoint sets:
    1. **To Clone**: Declared in manifest, missing on disk.
    2. **To Update**: Declared in manifest, present on disk.
    3. **To Deprecate**: Present in lockfile or disk, missing from current manifest.

### FR-2: CLI Command Hierarchy & User Experience

```text
agentic [command] [flags]

Available Commands:
  sync        Synchronize workspace state with manifest.json
  status      Display repository branches, ahead/behind, and worktree status (alias: st)
  pull        Execute fast-forward pull (--ff-only) across all repositories
  push        Push active commits with remote tracking validation
  diff        Show concise git diff stats for modified repositories
  version     Print semver version, commit SHA, build date, and runtime platform

Global Flags:
  -m, --manifest string   Path to manifest.json (default "./manifest.json")
      --json              Output structured machine-readable JSON
  -v, --verbose           Enable verbose debug output
  -h, --help              Help for agentic
```

#### Detailed Command Behaviors:
- **`agentic sync`**:
  - Flags: `--force` / `-f`, `--dry-run`.
  - Bounded concurrency cloning of missing repositories.
  - Fast-forward pulling of existing repositories.
  - Deprecation safety:
    - If a deprecated repository has uncommitted changes or untracked files, deletion is aborted immediately unless `--force` is set.
    - If clean (or `--force` enabled):
      - In interactive TTY: Displays interactive Charmbracelet Bubble Tea confirmation modal.
      - In non-interactive CI: Halts with error code 1 unless `--force` is set.
- **`agentic status` (alias: `agentic st`)**:
  - Visual output: Lip Gloss cards and styled tables with status badges (`[CLEAN]`, `[MODIFIED]`, `[AHEAD]`, `[BEHIND]`, `[DETACHED]`).
  - JSON output: When `--json` is supplied, outputs an array of repository status objects.
- **`agentic pull`**:
  - Executes `git pull --ff-only`.
  - Skips and alerts on dirty or diverged repositories.
- **`agentic push`**:
  - Detects ahead commits (`ahead > 0`), validates upstream tracking, and executes `git push`.
- **`agentic diff`**:
  - Runs `git diff --stat` (and `--cached --stat`) on dirty repositories; omits clean repositories.
- **`agentic version`**:
  - Outputs semantic version, Git commit SHA, build date (UTC), Go runtime version, and OS/Arch.

### FR-3: Safe Git Operations Layer (`internal/git`)
- Context-aware execution bounds on all Git subprocesses.
- Domain error mapping: `ErrNotGitRepo`, `ErrDirtyWorktree`, `ErrDivergedBranch`, `ErrDetachedHead`, `ErrAuthenticationFailed`.
- Pure Go path handling via `filepath.Clean` and `filepath.FromSlash`.

### FR-4: TUI & Formatting Layer (`internal/tui`)
- Lip Gloss color tokens: cyan (`#00D7D7`), magenta (`#FF5FAF`), success green (`#00AF5F`), warning yellow (`#FFD700`), danger red (`#FF005F`), muted gray (`#626262`).
- Bubble Tea interactive confirmation dialog for repo deletion with arrow, tab, y/n, and enter key navigation.
- Charmbracelet Bubbles spinner for concurrent network tasks.
- Non-TTY fallback when `term.IsTerminal` returns false.

### FR-5: Build System & Target Matrix
- Go 1.27 toolchain.
- Native binaries for exactly 5 architectures:
  - `darwin/arm64` (Apple Silicon)
  - `linux/amd64`
  - `linux/arm64`
  - `windows/amd64`
  - `windows/arm64`
- macOS Intel (`darwin/amd64`) is explicitly excluded.

### FR-6: CI/CD Automation
- `.github/workflows/ci.yml`: PR validation on Ubuntu, macOS (M-series), and Windows runners (`lint`, `test -race`, `dry-run-build`), pinned to `golangci-lint` `v1.64.6`.
- `.github/workflows/release.yml`: Git tag-driven release triggered on strict SemVer tags (`[0-9]+.[0-9]+.[0-9]+*`), extracting `RELEASE_NOTES.md`, cross-compiling all 5 platform archives, generating `checksums.txt`, and publishing GitHub Release with name `vX.Y.Z` (tag `X.Y.Z`).

### FR-7: Bootstrap Installer (`install.sh`)
- Automated platform detection (`uname -s`, `uname -m`).
- Explicit rejection of macOS Intel (`x86_64`) with actionable error.
- Default fallback version `1.0.0` with input sanitization (`VERSION="${VERSION#v}"`).
- GitHub Releases asset download, SHA-256 checksum verification, and installation to `/usr/local/bin` or `~/.local/bin`.

### FR-8: Licensing & Documentation
- MIT License with `Copyright (c) 2026 Greg PFISTER`.
- Comprehensive `README.md`, `CONTRIBUTING.md`, and `RELEASE_NOTES.md`.

---

## 3. Edge Cases & Resilience Strategy

| Edge Case | Failure Scenario | System Mitigation |
| :--- | :--- | :--- |
| **Deprecated Repo is Dirty** | Manifest removes repo `foo`, but `foo` has uncommitted local edits. | `agentic sync` inspects worktree status; aborts deletion with explicit list of dirty files unless `--force` is supplied. |
| **Headless CI / Non-TTY** | Deletion attempted in automated CI pipeline without terminal. | Checks `term.IsTerminal`. If non-interactive and `--force` is absent, exits immediately with code 1. |
| **Diverged Local Branch** | Local repo branch has diverged from remote tracking branch. | `git pull --ff-only` safely rejects merge. CLI alerts user and continues processing other independent repositories. |
| **Detached HEAD State** | Repository is detached on a commit SHA. | `agentic status` displays `[DETACHED]` badge. `agentic pull` skips repository with a warning. |
| **Missing Git Binary** | Host environment lacks `git` in `$PATH`. | Pre-flight validation in `cmd/root.go` verifies `exec.LookPath("git")` and exits with an actionable installation error. |

---

## 4. Verification & Acceptance Criteria

- [x] `agentic sync` clones declared missing repositories, updates existing repos via `--ff-only`, and safely reconciles deprecated repos.
- [x] Attempting to delete a dirty deprecated repository halts with code 1 and preserves files unless `--force` is used.
- [x] `agentic status` accurately reflects clean, modified, ahead, behind, and detached states, with valid JSON output under `--json`.
- [x] Unit and integration tests pass with zero race conditions (`go test -race -v ./...`).
- [x] Strict `golangci-lint` check passes with zero warnings or errors (`v1.64.6`).
- [x] Cross-compilation produces verified archives for all 5 target platforms with valid `checksums.txt`.
- [x] Bootstrap `install.sh` successfully resolves platforms and verifies SHA-256 signatures.

---

## 5. Verified Implementation Deliverables & QA Audit Results

The implementation delivered on branch `feature/agentic-cli` (commit `67f02ec5034bb49e9cc9661faf74c07d08571904`) underwent a comprehensive Quality Assurance Audit by `@coding-review` ([review-agentic-cli.md](file:///Users/gpfister/.gemini/antigravity/brain/13a5ad8e-dd8e-4df1-8afb-78179e777452/review-agentic-cli.md)).

### 5.1 Codebase Footprint & Artifact Topology
- **Total Files**: 44 created files across 8 phases.
- **Total Lines of Code**: 3,712 lines of clean, strictly formatted Go code.
- **Package Distribution**:
  - `cmd/`: Command hierarchy (`root.go`, `sync.go`, `status.go`, `pull.go`, `push.go`, `diff.go`, `version.go`) and command-level test suites.
  - `internal/manifest/`: Manifest schema validation, atomic lockfile management, and 3-way reconciliation engine (`manifest.go`, `lock.go`, `reconcile.go`).
  - `internal/git/`: Git process execution, status/diff parsing, and custom domain errors (`git.go`, `diff.go`, `errors.go`).
  - `internal/tui/`: Lip Gloss styling, Bubble Tea interactive confirmation prompts, Bubbles spinners, and status card formatting (`styles.go`, `confirmation.go`, `status_table.go`, `spinner.go`).
  - `scripts/`: Multi-architecture cross-compilation builder (`build.sh`) and bootstrap installer (`install.sh`).
  - `.github/workflows/`: CI verification (`ci.yml`) and multi-architecture release automation (`release.yml`).

### 5.2 Quality Gate Summary

| Quality Gate Dimension | Target Metric | Verified Outcome | Gate Status |
| :--- | :--- | :--- | :--- |
| **Plan-vs-Actual Audit** | 0 unplanned files or scope creep | 44/44 files strictly mapped to plan | **PASSED** |
| **Unit & Integration Tests** | `make test` (`go test -race -v ./...`) | 23/23 tests passing, 0 race conditions | **PASSED** |
| **Static Code Analysis** | `make lint` (`golangci-lint run ./...`) | 0 linter issues, 0 warnings | **PASSED** |
| **Cross-Platform Compilation** | Multi-architecture matrix (5 targets) | 5 release archives + SHA-256 `checksums.txt` in `dist/` | **PASSED** |
| **Smoke & Binary Testing** | `bin/agentic version`, `bin/agentic status --json` | Valid version string, valid JSON status output | **PASSED** |
| **Design Compliance** | UI / TUI Tokens & Reuse | Lip Gloss tokens centralized in `styles.go` | **PASSED (Non-UI)** |

**QA Audit Recommendation**: **APPROVED FOR MERGE**.

---

## 6. Artifact Links & Cross-References
- Approved Specification: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/dcd3929e-c85a-4937-80b3-cb0bed1cc2eb/specification.md)
- Approved Plan: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/eb25fdda-5335-4bda-9e90-46339fb0729b/plan.md)
- Code Review & QA Audit: [review-agentic-cli.md](file:///Users/gpfister/.gemini/antigravity/brain/13a5ad8e-dd8e-4df1-8afb-78179e777452/review-agentic-cli.md)
- Related ADRs:
  - [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli|ADR-020: Declarative Workspace Synchronization & Management via agentic-cli]]
  - [[architecture/adr-021-strict-semver-release-tagging-and-release-naming|ADR-021: Strict SemVer Release Tagging (X.Y.Z) & Release Naming (vX.Y.Z) for agentic-cli]]
- Follow-on Release Enhancement:
  - [[features/strict-semver-release|Feature Specification: Strict SemVer Release Tagging & Release Naming]]
  - [[architecture/strict-semver-release|Architecture Plan: Strict SemVer Release Tagging & Release Naming]]
