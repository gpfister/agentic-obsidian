---
adr_id: "018"
title: "UI Design Resource Lifecycle, Versioning & Local Sync Compliance"
status: "accepted"
date: "2026-11-27"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/475d9cd9-9ba8-40aa-bf3c-0b79c1d1cb56/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/5ad6c8bc-7024-4816-9d5f-81b572a35645/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/edaba368-6ae4-419c-b1c1-bd1d1ebfff29/review-design-workflow-integration.md"
tags:
  - architecture-decision
  - agentic-coding-plugin
  - agentic-design-plugin
  - coding-design
  - coding-review
  - design-sync
  - semantic-versioning
  - accepted
aliases:
  - ADR-018
  - adr-018-design-workflow-integration-and-local-resource-sync
---

# ADR-018: UI Design Resource Lifecycle, Versioning & Local Sync Compliance

## Context

Following [[architecture/adr-014-ui-design-stage-and-change-request-loop|ADR-014]], which established the UI Design Stage (`@coding-design`) between Phase 2 (`coding-specify`) and Phase 3 (`coding-plan`), several lifecycle gaps remained across `agentic-design-plugin` and `agentic-coding-plugin`:

1. **Late Design Discovery**: UI applications lacked an early `@coding-design` discovery/creation pass during `coding-clarify` and `coding-specify`, leaving `specification.md` without a standardized `## Design Resources` contract (`FR-1`).
2. **Destructive PenPot Edits**: `@coding-design` had no explicit non-destructive semantic versioning rule for PenPot pages and screens, risking accidental overwrites of prior design iterations (`FR-2`).
3. **Unscheduled Local Design Resource Sync**: While `@coding-design` is strictly read-only on workspace files, there was no formal handoff to declare local sync targets (`DESIGN.md`, `assets/`, `docs/design/<resource>.penpot`) in `design-spec.md`, schedule them in `plan.md`, and materialize them in `.worktrees/<slug>` via `@coding-develop` (`FR-3`).
4. **No Offline Design Compliance Gate**: `@coding-review` lacked an offline (no-MCP) audit verifying `git diff`, `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` against `design-spec.md` and `specification.md` (`FR-4`).
5. **Ad-Hoc Component Reuse & Fallback**: Component reuse was not systematically audited across design, planning, development, and review, nor was fallback behavior standardized when `agentic-design-plugin` is absent or external tools like Figma are used (`FR-5`).

---

## Decision

Standardize the end-to-end UI design resource lifecycle across `agentic-design-plugin` (commit `887dbb1`, `7/7` tests passing) and `agentic-coding-plugin` (commit `0b86676`, `31/31` tests passing) with five coordinated contracts (`FR-1` through `FR-5`):

1. **Early Discovery & `## Design Resources` (`FR-1`)**:
   - `coding-clarify` clarifies design resource availability for UI tasks (PenPot via `@coding-design` early discovery/creation, Figma/external tools, or fallback).
   - `coding-specify` mandates a `## Design Resources` section in `specification.md` recording PenPot file/page/versioned screen IDs, external design links, or `N/A — Non-UI task`.
2. **Non-Destructive Semantic Versioning on PenPot Pages & Screens (`FR-2`)**:
   - `@coding-design` never overwrites or deletes prior versioned PenPot pages/screens unless explicitly instructed; iterations increment semantic versioned page/screen names and duplicate prior screens before edits.
3. **Read-Only `design-spec.md` Sync Targets -> `@coding-plan` -> `@coding-develop` (`FR-3`)**:
   - `@coding-design` remains strictly read-only on workspace files and declares local sync targets (`DESIGN.md`, `assets/`, `docs/design/<resource>.penpot`) in `design-spec.md` under `## Local Repository Resource Sync`.
   - `@coding-plan` schedules concrete steps for those targets in `plan.md`, and `@coding-develop` writes and commits them inside `.worktrees/<slug>`.
4. **Offline `@coding-review` Design Compliance Gate (`FR-4`)**:
   - `@coding-review` operates strictly without MCP tools (`enable_mcp_tools` absent in frontmatter, `False` in `agents/agent.md`), auditing `git diff`, `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` against `design-spec.md` and `specification.md`.
   - `review-<slug>.md` includes a mandatory `Design Compliance & Local Resource Sync` section that **blocks merge** on UI drift or missing local resource updates.
5. **Component Reuse Enforcement & Graceful Fallback (`FR-5`)**:
   - `@coding-design` (`## Component Reuse Audit`), `@coding-plan`, `@coding-develop`, and `@coding-review` enforce inspecting and reusing existing PenPot/codebase components before creating new ones, with documented fallback when `agentic-design-plugin` is absent or external tools (e.g. Figma) are used.

---

## Consequences

### Positive
- Preserves exclusive `@coding-develop` write authority over repository files while keeping local `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` in sync with PenPot.
- Eliminates destructive PenPot page/screen overwrites via semantic versioning.
- Enforces deterministic, offline merge-blocking design compliance checks in `@coding-review` without coupling code review to live MCP connectivity.

### Negative / Trade-offs
- Adds required sections to `specification.md` (`## Design Resources`), `design-spec.md` (`## Component Reuse Audit`, `## Local Repository Resource Sync`), and `review-<slug>.md` (`Design Compliance & Local Resource Sync`), increasing contract surface covered by `tests/test_plugin.py` in both repositories.

---

## Related Documentation
- [[architecture/design-workflow-integration|Architecture Plan: Design Workflow Integration & Local Resource Sync]]
- [[features/design-workflow-integration|Feature: UI Design Resource Lifecycle, Versioning & Compliance]]
- [[architecture/adr-014-ui-design-stage-and-change-request-loop|ADR-014: UI Design Stage & Change-Request Loop]]
- [Approved Specification](file:///Users/gpfister/.gemini/antigravity/brain/475d9cd9-9ba8-40aa-bf3c-0b79c1d1cb56/specification.md)
- [Approved Implementation Plan](file:///Users/gpfister/.gemini/antigravity/brain/5ad6c8bc-7024-4816-9d5f-81b572a35645/plan.md)
- [QA Review](file:///Users/gpfister/.gemini/antigravity/brain/edaba368-6ae4-419c-b1c1-bd1d1ebfff29/review-design-workflow-integration.md)
