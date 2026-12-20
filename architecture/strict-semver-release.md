---
title: "Architecture Design & Work Breakdown: Strict SemVer Release Tagging for agentic-cli"
date: "2026-12-20"
tags:
  - architecture
  - agentic-cli
  - semantic-versioning
  - release-engineering
  - work-breakdown
aliases:
  - strict-semver-release-arch
---

# Architecture Design & Work Breakdown: Strict SemVer Release Tagging (`1.0.0`) & Release Naming (`v1.0.0`) for `agentic-cli`

## 1. Architectural System Context

This document details the architectural configuration and phased work breakdown to establish strict Semantic Versioning (`X.Y.Z`) for `agentic-cli` Git release tags, configure differentiated GitHub Release naming (`vX.Y.Z`), resolve CI linter toolchain dependencies, and harden the bootstrap installer.

```mermaid
flowchart TD
    subgraph GitRepo["Local Repository: agentic-cli"]
        TaskBranch["task/strict-semver-release<br/>(.worktrees/strict-semver-release)"]
        MainBranch["main (primary worktree)"]
        GitTag["Annotated Git Tag: 1.0.0<br/>(Strict SemVer X.Y.Z)"]
    end

    subgraph CIWorkflows["GitHub Actions Automation (.github/workflows/)"]
        CIYml["ci.yml<br/>(golangci-lint: v1.64.6)"]
        ReleaseYml["release.yml<br/>- Trigger: [0-9]+.[0-9]+.[0-9]+*<br/>- Extract Notes: ## [1.0.0]<br/>- Build: make cross-compile (VERSION=1.0.0)<br/>- Action GH Release: name: v1.0.0"]
    end

    subgraph GHReleases["GitHub Remote (gpfister/agentic-cli)"]
        GHRel["GitHub Release: v1.0.0<br/>(Tag: 1.0.0)<br/>- 5 platform archives<br/>- checksums.txt"]
    end

    subgraph Distribution["Client Bootstrap Distribution"]
        InstallSh["install.sh<br/>- Fallback: VERSION=1.0.0<br/>- Sanitize: VERSION=${VERSION#v}<br/>- Verify: SHA-256 Checksum"]
        HostBin["Installed Binary: agentic<br/>(agentic version -> 1.0.0)"]
    end

    TaskBranch -->|Fast-Forward Merge| MainBranch
    MainBranch -->|git tag 1.0.0| GitTag
    GitTag -->|git push origin 1.0.0| ReleaseYml
    MainBranch -->|git push origin main| CIYml
    ReleaseYml -->|Publish Assets| GHRel
    InstallSh -->|Fetch Assets| GHRel
    InstallSh -->|Install| HostBin
```

---

## 2. Affected Repository & Branching Strategy

| Repository | Path | Base Branch | Working Branch | Worktree Path |
| :--- | :--- | :--- | :--- | :--- |
| `agentic-cli` | `/Users/gpfister/Development/Projects/gpfister/agentic/agentic-cli` | `main` | `task/strict-semver-release` | `.worktrees/strict-semver-release` |

### Isolation Invariants
- The primary working tree at `/Users/gpfister/Development/Projects/gpfister/agentic/agentic-cli` remains checked out on branch `main` at all times.
- Development, quality gate verification (`make test`, `make lint`, `make cross-compile`), and local dry runs are strictly contained inside `.worktrees/strict-semver-release`.
- `.worktrees/` is excluded via `.gitignore` to prevent untracked file pollution.

---

## 3. Work Breakdown & Phased Execution Plan

```mermaid
flowchart LR
    P1["Phase 1: Worktree Setup"] --> P2["Phase 2: Code & Workflow Updates"]
    P2 --> P3["Phase 3: Local Quality Gates"]
    P3 --> P4["Phase 4: Code Review & Merge"]
    P4 --> P5["Phase 5: Remote Tag 1.0.0 Cut"]
    P5 --> P6["Phase 6: GHA Release Surveillance"]
    P6 --> P7["Phase 7: Installer Verification"]
    P7 --> P8["Phase 8: Obsidian Documentation Sync"]
```

### Phase 1: Worktree Setup (`@coding-develop`)
- Verify primary repository is clean on `main`.
- Create isolated Git worktree:
  ```bash
  git worktree add -b task/strict-semver-release .worktrees/strict-semver-release main
  ```
- Change directory into `.worktrees/strict-semver-release`.

---

### Phase 2: Code, Workflow & Script Updates (`@coding-develop`)

#### Step 2.1: Release Workflow Configuration (`.github/workflows/release.yml`)
1. **Tag Trigger Pattern**:
   Replace `tags: ["v*"]` with standard numeric SemVer pattern:
   ```yaml
   on:
     push:
       tags:
         - "[0-9]+.[0-9]+.[0-9]+*"
   ```
2. **Release Notes Extraction**:
   Normalize version identifier to match section `## [1.0.0]` in `RELEASE_NOTES.md`:
   ```bash
   TAG_NAME="${GITHUB_REF#refs/tags/}"
   VERSION_NUM="${TAG_NAME#v}"
   echo "version=${VERSION_NUM}" >> $GITHUB_OUTPUT
   ```
3. **Build Metadata Injection**:
   Pass `VERSION: ${{ github.ref_name }}` (`1.0.0`) to `make cross-compile`.
4. **GitHub Release Naming & Publication**:
   Configure `softprops/action-gh-release@v2`:
   ```yaml
   - name: Create GitHub Release
     uses: softprops/action-gh-release@v2
     with:
       name: v${{ steps.version.outputs.version }}
       body: ${{ steps.version.outputs.notes }}
       draft: false
       prerelease: false
       files: |
         dist/*.tar.gz
         dist/*.zip
         dist/checksums.txt
   ```
   > [!IMPORTANT]
   > The GitHub Release name is explicitly formatted as `v${{ steps.version.outputs.version }}` (e.g., `v1.0.0`), while the Git tag remains strictly `1.0.0`.

#### Step 2.2: CI Workflow Linter Fix (`.github/workflows/ci.yml`)
1. In job `lint`, update `golangci/golangci-lint-action@v6` version from `v2.16.0` to `v1.64.6`:
   ```yaml
   - name: Run golangci-lint
     uses: golangci/golangci-lint-action@v6
     with:
       version: v1.64.6
       args: --timeout=5m
   ```

#### Step 2.3: Bootstrap Installer Hardening (`install.sh`)
1. **Default Fallback**: Update default from `v1.0.0` to `1.0.0`.
2. **Input Sanitization**: Add `VERSION="${VERSION#v}"` to strip leading `v` from user-supplied `AGENTIC_VERSION` or API results.
3. **Asset URLs**: Ensure download paths target `${GITHUB_URL}/releases/download/${VERSION}/${ARCHIVE_NAME}`.
4. **Checksum Verification**: Validate downloaded archive against `checksums.txt` using `sha256sum` or `shasum -a 256`.

#### Step 2.4: Contributor Guidelines Alignment (`CONTRIBUTING.md`)
1. Update recommended `golangci-lint` version to `v1.64.6+`.

---

### Phase 3: Local Verification & Quality Gates (`@coding-develop`)
Inside `.worktrees/strict-semver-release`:
1. **Unit & Race Testing**:
   ```bash
   go test -race -v ./...
   ```
2. **Static Analysis & Linting**:
   ```bash
   golangci-lint run ./...
   ```
3. **Cross-Compilation Dry Run**:
   ```bash
   make cross-compile
   ```
   Verify 5 archives and `checksums.txt` in `dist/`.
4. **Clean Artifacts**:
   ```bash
   make clean
   ```

---

### Phase 4: Code Review, Merge & Branch Cleanup (`@coding-review` / `@coding-merge`)
1. **Code Review**: Audit `git diff main` in worktree against acceptance criteria.
2. **Commit & Merge**:
   - Commit changes on `task/strict-semver-release`.
   - In root repository, fast-forward merge into `main`:
     ```bash
     git merge --ff-only task/strict-semver-release
     git push origin main
     ```
3. **Worktree & Branch Cleanup**:
   ```bash
   git worktree remove .worktrees/strict-semver-release
   git worktree prune
   git branch -d task/strict-semver-release
   ```

---

### Phase 5: Legacy Release Purge & Tag `1.0.0` Cut
1. Purge legacy `v1.0.0` release and tag if present on remote:
   ```bash
   gh release delete v1.0.0 --yes --cleanup-tag || true
   git push origin :refs/tags/v1.0.0 || true
   git tag -d v1.0.0 || true
   ```
2. Create and push annotated tag `1.0.0`:
   ```bash
   git tag -a 1.0.0 -m "Release 1.0.0"
   git push origin 1.0.0
   ```

---

### Phase 6: GitHub Actions Release Surveillance
1. Monitor workflow run:
   ```bash
   gh run list --workflow=release.yml --limit 1
   gh run watch <run-id>
   ```
2. Verify Release `v1.0.0` on tag `1.0.0`:
   ```bash
   gh release view 1.0.0
   ```
   Confirm all 5 target platform archives and `checksums.txt` are attached.

---

### Phase 7: End-to-End Bootstrap Installer Validation
1. **Default Installation**:
   In a clean directory, run `./install.sh`.
   Execute `agentic version` and verify output shows `Version: 1.0.0`.
2. **Sanitization Tests**:
   - Test `AGENTIC_VERSION=1.0.0 ./install.sh`.
   - Test `AGENTIC_VERSION=v1.0.0 ./install.sh`.

---

### Phase 8: Obsidian Documentation Sync (`@coding-document`)
- Document specifications, work breakdown, ADRs, and git tracking into `agentic-obsidian/`.

---

## 4. Acceptance Verification Matrix

| Acceptance Criterion | Verification Command | Expected Outcome | Status |
| :--- | :--- | :--- | :--- |
| **AC-1**: SemVer Tag Trigger | `grep -A 3 'tags:' .github/workflows/release.yml` | Pattern matches `[0-9]+.[0-9]+.[0-9]+*` | Verified (`[0-9]+.[0-9]+.[0-9]+*`) |
| **AC-2**: Release Name `vX.Y.Z` | `grep 'name: v' .github/workflows/release.yml` | Sets `name: v${{ steps.version.outputs.version }}` | Verified (`v1.0.0`) |
| **AC-3**: Linter Version `v1.64.6` | `grep 'version: v1.64.6' .github/workflows/ci.yml` | Linter action pinned to `v1.64.6` | Verified (`v1.64.6`, `make lint` PASS) |
| **AC-4**: Installer Sanitization | `grep 'VERSION="${VERSION#v}"' install.sh` | Strips leading `v` for asset downloads | Verified (`install.sh` PASS) |
| **AC-5**: Merge to `main` | `git -C agentic-cli log -1 --oneline` | Commit present on `origin/main` | Verified (`92f80dc`) |
| **AC-6**: Purge `v1.0.0` & Tag `1.0.0` | `git -C agentic-cli ls-remote --tags origin` | Tag `1.0.0` present, `v1.0.0` absent | Verified (Tag `1.0.0` on remote) |
| **AC-7**: GHA Release `v1.0.0` | `gh release view 1.0.0` | Name `v1.0.0`, 5 archives + `checksums.txt` | Verified (`v1.0.0` published) |
| **AC-8**: Live `install.sh` | `agentic version` | Prints `Version: 1.0.0` | Verified (`Version: 1.0.0`) |
| **AC-9**: Obsidian Docs Sync | `git -C agentic-obsidian status` | Worktree docs committed on `docs/strict-semver-release` | Verified (`docs/strict-semver-release`) |

---

## 5. Cross-References
- [[projects/agentic-cli|Project Topology: agentic-cli]]
- [[features/agentic-cli|Feature Specification: agentic-cli]]
- [[features/strict-semver-release|Feature Specification: Strict SemVer Release Tagging]]
- [[architecture/adr-021-strict-semver-release-tagging-and-release-naming|ADR-021: Strict SemVer Release Tagging & Release Naming for agentic-cli]]
- [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli|ADR-020: Declarative Workspace Synchronization via agentic-cli]]
- Approved Technical Specification: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/6d494748-726d-4c22-9e4d-6ade1ccc777b/specification.md)
- Approved Implementation Plan: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/ccc357fb-8177-4f11-9cf5-4a9bcc2aedb6/plan.md)
