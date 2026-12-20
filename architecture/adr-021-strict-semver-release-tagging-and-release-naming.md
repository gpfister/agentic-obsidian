---
adr_id: "021"
title: "Strict SemVer Release Tagging (X.Y.Z) and Release Naming (vX.Y.Z) for agentic-cli"
status: "accepted"
date: "2026-12-20"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/6d494748-726d-4c22-9e4d-6ade1ccc777b/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/ccc357fb-8177-4f11-9cf5-4a9bcc2aedb6/plan.md"
tags:
  - architecture-decision
  - agentic-cli
  - semantic-versioning
  - release-engineering
  - github-actions
  - install-script
  - accepted
aliases:
  - ADR-021
  - adr-021-strict-semver-release-tagging-and-release-naming
---

# ADR-021: Strict SemVer Release Tagging (`X.Y.Z`) and Release Naming (`vX.Y.Z`) for `agentic-cli`

## Context

Following the initial delivery of `agentic-cli` ([[architecture/adr-020-declarative-workspace-synchronization-agentic-cli|ADR-020]]), the automated release pipeline, CI configuration, and bootstrap installation script contained several versioning discrepancies:

1. **Tag Trigger Pattern Mismatch**: In `.github/workflows/release.yml`, the release workflow trigger was configured for `tags: ["v*"]`. However, project conventions mandate strict Semantic Versioning for Git tags (`X.Y.Z` without a `v` prefix, such as `1.0.0`). As a result, pushing strict SemVer tags failed to trigger the automated compilation and release workflow.
2. **GitHub Release Display Convention**: While the Git tag must adhere to strict SemVer (`1.0.0`), the user experience for GitHub Releases conventionally presents a version identifier with a leading `v` (e.g., `v1.0.0`). The existing workflow configuration used the raw Git reference name for both tag and release name, coupling the two representations.
3. **Bootstrap Installer HTTP 404 on Fallback**: `install.sh` defaulted its fallback version to `VERSION="v1.0.0"` when the GitHub Releases API rate limit or network resolution failed. Once release assets were published under tag `1.0.0` (asset URL: `https://github.com/gpfister/agentic-cli/releases/download/1.0.0/...`), attempting to download from `releases/download/v1.0.0/...` failed with HTTP 404. Furthermore, if a user invoked `AGENTIC_VERSION=v1.0.0 ./install.sh`, the script did not sanitize the leading `v`.
4. **CI Workflow Linter Version Breakage**: In `.github/workflows/ci.yml`, `golangci/golangci-lint-action@v6` specified `version: v2.16.0`. Because `golangci-lint` is in the `v1.x` release stream (currently `v1.64.6`), CI runs aborted with an unresolvable binary error during the linting job.

## Decision

We establish strict Semantic Versioning (`X.Y.Z`) for Git tags combined with explicit `v`-prefixed GitHub Release naming (`vX.Y.Z`) across the `agentic-cli` release engineering pipeline:

1. **Strict SemVer Git Tagging (`X.Y.Z`)**:
   - All Git release tags for `agentic-cli` MUST follow strict SemVer format (`X.Y.Z`, e.g., `1.0.0`, `1.0.1`), without a leading `v`.
   - Update `.github/workflows/release.yml` tag trigger to fnmatch pattern matching numeric SemVer:
     ```yaml
     on:
       push:
         tags:
           - "[0-9]+.[0-9]+.[0-9]+*"
     ```

2. **Differentiated GitHub Release Naming (`vX.Y.Z`)**:
   - Configure `softprops/action-gh-release@v2` in `.github/workflows/release.yml` to set the release name explicitly with a leading `v`:
     ```yaml
     name: v${{ steps.version.outputs.version }}
     ```
     where `steps.version.outputs.version` is normalized from the Git tag (e.g., `1.0.0`), yielding GitHub Release name `v1.0.0` while the Git tag remains strictly `1.0.0`.

3. **Robust Release Notes Extraction**:
   - In `.github/workflows/release.yml`, normalize `${TAG_NAME#v}` to extract the base version number, matching the corresponding section header `## [X.Y.Z]` in `RELEASE_NOTES.md` regardless of prefix.

4. **Bootstrap Installer (`install.sh`) Sanitization & Fallback**:
   - Update fallback version default from `v1.0.0` to `1.0.0`.
   - Add input sanitization: strip leading `v` from `AGENTIC_VERSION` (`VERSION="${VERSION#v}"`) when resolving download URLs, ensuring asset requests target `releases/download/${VERSION}/${ARCHIVE_NAME}` and `releases/download/${VERSION}/checksums.txt`.
   - Parse `"tag_name"` from `https://api.github.com/repos/gpfister/agentic-cli/releases/latest` and strip leading `v` if present, ensuring compatibility with both unprefixed and legacy prefixed releases.

5. **CI Linter Version Correction**:
   - Pin `golangci/golangci-lint-action@v6` to `version: v1.64.6` in `.github/workflows/ci.yml`.
   - Update contributor recommendations in `CONTRIBUTING.md` to reference `golangci-lint v1.64.6+`.

## Status

**Accepted**

## Consequences

### Positive
- **Standardized Versioning**: Pure SemVer Git tags (`1.0.0`) align with modern package and module ecosystems, preventing dual-tag confusion.
- **Clear Visual Distinction**: GitHub Releases prominently display `v1.0.0` for readability in release feeds, while Git tooling, Go module references, and build ldflags consume the pure `1.0.0` tag.
- **Resilient Installation**: `install.sh` functions reliably whether resolving the latest release via API, falling back to default, or receiving explicit `AGENTIC_VERSION=1.0.0` / `AGENTIC_VERSION=v1.0.0`.
- **Restored CI Pipeline**: Correcting `golangci-lint` to `v1.64.6` unblocks pull request linting and static analysis gates across all supported platforms.

### Negative & Neutral
- Prior releases or tags created with `v1.0.0` must be purged from remote GitHub releases and tags prior to pushing `1.0.0` to avoid release collisions.
- Release workflows must maintain normalization logic (`${TAG_NAME#v}`) to support both tag formats defensively.
