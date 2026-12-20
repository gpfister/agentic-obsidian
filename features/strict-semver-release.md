---
title: "Feature Specification: Strict SemVer Release Tagging & Release Naming for agentic-cli"
date: "2026-12-20"
tags:
  - feature
  - agentic-cli
  - semantic-versioning
  - github-actions
  - release-engineering
  - installer
aliases:
  - strict-semver-release
  - strict-semver-release-feature
---

# Feature Specification: Strict SemVer Release Tagging (`X.Y.Z`) & Release Naming (`vX.Y.Z`) for `agentic-cli`

## 1. Summary & Problem Motivation

### 1.1 Summary
This feature establishes strict Semantic Versioning (`X.Y.Z` without a `v` prefix) for all Git release tags in `agentic-cli`, while cleanly differentiating the human-facing GitHub Release name with a standard `v` prefix (`vX.Y.Z`, e.g., `v1.0.0`). It resolves an active CI workflow blocker caused by an invalid `golangci-lint` version reference (`v2.16.0`), hardens the bootstrap installer script (`install.sh`) with default fallback and input sanitization, and defines the verification lifecycle for release `1.0.0`.

### 1.2 Problem Motivation
- **Tag Trigger Pattern Mismatch**: `.github/workflows/release.yml` triggered strictly on `tags: ["v*"]`. Since project standards mandate pure SemVer tags (`1.0.0`), tag pushes failed to launch the automated cross-compilation and publication pipeline.
- **Differentiated Release Presentation**: In GitHub's web interface and feed, users expect a leading `v` for release milestones (`v1.0.0`), while Git tooling, Go module resolvers, and `git describe` require pure SemVer (`1.0.0`).
- **Bootstrap Installer HTTP 404**: `install.sh` defaulted to `VERSION="v1.0.0"` when GitHub API rate limits or network issues occurred. Attempting to download from `https://github.com/gpfister/agentic-cli/releases/download/v1.0.0/...` failed with HTTP 404 once assets were published under tag `1.0.0`.
- **CI Linter Version Failure**: In `.github/workflows/ci.yml`, `golangci/golangci-lint-action@v6` referenced non-existent version `v2.16.0`. `golangci-lint` uses the `v1.x` series (current: `v1.64.6`), failing all CI lint jobs.

---

## 2. Affected Repositories & Files

| Repository | Path | Description |
| :--- | :--- | :--- |
| `agentic-cli` | `.github/workflows/release.yml` | Update tag trigger to semver without `v`; configure `action-gh-release` name to `v${{ steps.version.outputs.version }}` while keeping tag as `1.0.0`. |
| `agentic-cli` | `.github/workflows/ci.yml` | Fix `golangci-lint` version to `v1.64.6`. |
| `agentic-cli` | `install.sh` | Update fallback default to `1.0.0`; sanitize `AGENTIC_VERSION` input by stripping leading `v`. |
| `agentic-cli` | `CONTRIBUTING.md` | Update recommended `golangci-lint` version from `v2.16.0+` to `v1.64.6+`. |
| `agentic-cli` | `README.md` & `RELEASE_NOTES.md` | Align documentation and verify release notes header `## [1.0.0]`. |

---

## 3. Design Resources

`N/A — Non-UI task`

---

## 4. Functional Requirements

### FR-1: GitHub Actions Release Workflow (`.github/workflows/release.yml`)
- **FR-1.1: Strict SemVer Tag Trigger**:
  Trigger on numeric SemVer tags without a leading `v`:
  ```yaml
  on:
    push:
      tags:
        - "[0-9]+.[0-9]+.[0-9]+*"
  ```
- **FR-1.2: Release Notes & Version Normalization**:
  In step `Extract Release Notes`:
  - Extract tag name: `TAG_NAME="${GITHUB_REF#refs/tags/}"`.
  - Strip leading `v` if present: `VERSION_NUM="${TAG_NAME#v}"`.
  - Output normalized `version=${VERSION_NUM}` for subsequent steps.
  - Extract release notes section `## [${VERSION_NUM}]` from `RELEASE_NOTES.md`.
- **FR-1.3: Differentiated GitHub Release Naming**:
  In `softprops/action-gh-release@v2`:
  - Configure `name: v${{ steps.version.outputs.version }}` (e.g., `v1.0.0`).
  - The Git tag remains strictly unprefixed SemVer (`${{ github.ref_name }}`, e.g., `1.0.0`).
  - Release body is populated with extracted notes from `RELEASE_NOTES.md`.
- **FR-1.4: Cross-Compiled Artifacts & Checksums**:
  Publish all 5 platform archives and `checksums.txt`:
  - `dist/agentic_darwin_arm64.tar.gz`
  - `dist/agentic_linux_amd64.tar.gz`
  - `dist/agentic_linux_arm64.tar.gz`
  - `dist/agentic_windows_amd64.zip`
  - `dist/agentic_windows_arm64.zip`
  - `dist/checksums.txt`

### FR-2: GitHub Actions CI Workflow (`.github/workflows/ci.yml`)
- **FR-2.1: Valid `golangci-lint` Version Pin**:
  Update `version: v2.16.0` to `version: v1.64.6` in the `lint` job step:
  ```yaml
  - name: Run golangci-lint
    uses: golangci/golangci-lint-action@v6
    with:
      version: v1.64.6
      args: --timeout=5m
  ```

### FR-3: Bootstrap Installer Script (`install.sh`)
- **FR-3.1: Fallback Version Update**:
  Update fallback default from `v1.0.0` to `1.0.0`:
  ```bash
  if [ -z "${VERSION}" ]; then
    VERSION="1.0.0"
    echo "  Warning: Could not determine latest release from API. Defaulting to ${VERSION}."
  fi
  ```
- **FR-3.2: Version Input Sanitization**:
  Strip any leading `v` from user-supplied `AGENTIC_VERSION` or API results:
  ```bash
  VERSION="${VERSION#v}"
  ```
  ensuring asset download URLs consistently resolve to `https://github.com/${REPO}/releases/download/${VERSION}/${ARCHIVE_NAME}`.
- **FR-3.3: GitHub API Parsing Robustness**:
  Parse `tag_name` from GitHub Releases API without assuming or appending a `v` prefix.
- **FR-3.4: SHA-256 Checksum Verification**:
  Download and verify `checksums.txt` against the downloaded archive before extraction and installation.

### FR-4: Contributor & Release Documentation
- **FR-4.1: Contributor Linter Guidance**:
  Update `CONTRIBUTING.md` to recommend `golangci-lint v1.64.6+`.
- **FR-4.2: Release Notes Verification**:
  Verify `RELEASE_NOTES.md` maintains the section header `## [1.0.0]` matching normalized version extraction.

---

## 5. Non-Functional Requirements

- **NFR-1: Backward & Forward Compatibility**: `install.sh` handles both raw SemVer inputs (`1.0.0`) and legacy prefixed inputs (`v1.0.0`) transparently.
- **NFR-2: CI/CD Reliability**: CI lint and matrix jobs execute cleanly without toolchain download failures.
- **NFR-3: Cryptographic Integrity**: Every published archive matches its SHA-256 digest in `checksums.txt`.
- **NFR-4: Platform Support**: Strict enforcement of the 5 supported platform targets, with explicit rejection of macOS Intel (`darwin/amd64`).

---

## 6. End-to-End Release & Installation Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / Subagent
    participant Git as Git Repo (agentic-cli)
    participant GH as GitHub Remote
    participant GHA as GitHub Actions Runner
    participant Rel as GitHub Releases
    participant Client as Host Machine (install.sh)

    Note over Dev,Git: Phase 2-4: Development & Quality Gates
    Dev->>Git: Commit fixes to task/strict-semver-release
    Dev->>Git: Merge to main
    Dev->>GH: git push origin main

    Note over Dev,GH: Phase 5: Purge Legacy & Push Tag 1.0.0
    opt If legacy tag exists
        Dev->>GH: gh release delete v1.0.0 --yes --cleanup-tag
    end
    Dev->>Git: git tag -a 1.0.0 -m "Release 1.0.0"
    Dev->>GH: git push origin 1.0.0

    Note over GH,Rel: Phase 6: Automated GHA Pipeline
    GH->>GHA: Trigger release.yml on tag 1.0.0
    GHA->>GHA: Extract notes for 1.0.0 from RELEASE_NOTES.md
    GHA->>GHA: make cross-compile (inject VERSION=1.0.0)
    GHA->>Rel: action-gh-release: Tag=1.0.0, Name=v1.0.0, Assets=5 archives + checksums.txt

    Note over Client,Rel: Phase 7: Bootstrap Installer Validation
    Client->>Rel: GET api.github.com/.../releases/latest -> tag_name="1.0.0"
    Client->>Client: Sanitize VERSION="${VERSION#v}" -> "1.0.0"
    Client->>Rel: Download agentic_darwin_arm64.tar.gz & checksums.txt from releases/download/1.0.0/
    Client->>Client: Verify sha256sum and install binary
    Client->>Client: Run agentic version -> Version: 1.0.0
```

---

## 7. Edge Cases & Mitigations

| Edge Case | Potential Impact | Architectural Mitigation |
| :--- | :--- | :--- |
| Pre-existing `v1.0.0` release or tag on remote GitHub repository | GitHub API returns `v1.0.0` as latest release or causes tagging collision | Phase 5 explicitly executes `gh release delete v1.0.0 --yes --cleanup-tag` and purges remote tag before pushing `1.0.0`. |
| User executes `AGENTIC_VERSION=v1.0.0 install.sh` | Download URL points to HTTP 404 `releases/download/v1.0.0/` | In `install.sh`, normalize `VERSION="${VERSION#v}"` prior to constructing download URLs. |
| GitHub Actions tag glob interpretation | Workflow fails to trigger on `1.0.0` | Use pattern `'[0-9]+.[0-9]+.[0-9]+*'` which conforms to GitHub Actions fnmatch glob syntax. |
| `RELEASE_NOTES.md` header format | Mismatch during awk extraction | Awk script matches `## [1.0.0]` or `## 1.0.0` using normalized version string `${VERSION_NUM}`. |

---

## 8. Verifiable Acceptance Criteria

- [ ] **AC-1**: `.github/workflows/release.yml` triggers on `'[0-9]+.[0-9]+.[0-9]+*'`.
- [ ] **AC-2**: `.github/workflows/release.yml` sets `name: v${{ steps.version.outputs.version }}` while publishing under tag `1.0.0`.
- [ ] **AC-3**: `.github/workflows/ci.yml` uses `version: v1.64.6` for `golangci-lint` and `make lint` passes cleanly.
- [ ] **AC-4**: `install.sh` defaults fallback to `1.0.0` and strips leading `v` from `AGENTIC_VERSION`.
- [ ] **AC-5**: Code changes merged and pushed to `origin/main`.
- [ ] **AC-6**: Legacy `v1.0.0` release/tag purged from GitHub remote; tag `1.0.0` pushed to `origin`.
- [ ] **AC-7**: GitHub Actions release workflow publishes Release `v1.0.0` (tag `1.0.0`) with 5 platform archives and `checksums.txt`.
- [ ] **AC-8**: Bootstrap script `install.sh` successfully installs `agentic` version `1.0.0`.
- [ ] **AC-9**: Obsidian vault documentation is synchronized in `<vault_root>/.worktrees/<slug>` on `docs/<slug>`.

---

## 9. Cross-References
- [[projects/agentic-cli|Project Topology: agentic-cli]]
- [[features/agentic-cli|Feature Specification: agentic-cli]]
- [[architecture/strict-semver-release|Architecture Design & Work Breakdown: Strict SemVer Release]]
- [[architecture/adr-021-strict-semver-release-tagging-and-release-naming|ADR-021: Strict SemVer Release Tagging & Release Naming for agentic-cli]]
- [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli|ADR-020: Declarative Workspace Synchronization via agentic-cli]]
- Approved Technical Specification: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/6d494748-726d-4c22-9e4d-6ade1ccc777b/specification.md)
- Approved Implementation Plan: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/ccc357fb-8177-4f11-9cf5-4a9bcc2aedb6/plan.md)
