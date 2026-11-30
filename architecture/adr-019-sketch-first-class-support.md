---
adr_id: "019"
title: "First-Class Sketch Support in agentic-design-plugin & Ecosystem"
status: "accepted"
date: "2026-11-30"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md"
tags:
  - architecture-decision
  - agentic-design-plugin
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - coding-design
  - sketch
  - penpot
  - mcp
  - accepted
  - released
aliases:
  - ADR-019
  - adr-019-sketch-first-class-support
---

# ADR-019: First-Class Sketch Support in `agentic-design-plugin` & Ecosystem

> [!NOTE] Status: Accepted & Released (Post-Merge Hook)
> Merged into `main` across all 4 repositories ([`agentic-design-plugin` PR #2](https://github.com/gpfister/agentic-design-plugin/pull/2) `2da82bd`, [`agentic-coding-plugin` PR #10](https://github.com/gpfister/agentic-coding-plugin/pull/10) `b6398b5`, [`agentic-project-documenting-plugin` PR #4](https://github.com/gpfister/agentic-project-documenting-plugin/pull/4) `4956d89`, [`agentic` PR #5](https://github.com/gpfister/agentic/pull/5) `101efbc`) after `@coding-review` approval ([review-sketch-first-class-support.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md)) with zero unplanned changes and all contract tests passing (`7/7`, `32/32`, `15/15`, and `5/5` root grep matches).

## Context

Following [[architecture/adr-013-coding-design-plugin-and-penpot-mcp|ADR-013]] and [[architecture/adr-018-design-workflow-integration-and-local-resource-sync|ADR-018]], `agentic-design-plugin` (`@coding-design`) and its companion ecosystem plugins (`agentic-coding-plugin`, `agentic-project-documenting-plugin`, and root `agentic` documentation) treated **PenPot** as the sole first-class MCP-backed UI/UX design backend, while Sketch and Figma were relegated to generic external/local-only fallbacks.

With the availability of the **Sketch MCP** server (`get_guide`, `run_code`, `get_document_info`, `get_layer_tree_summary`, `get_libraries`, `get_design_assets`, `get_symbol_overrides`, `get_screenshot`, comments, and notifications), teams using Sketch need first-class bidirectional design authoring, semantic versioned page/artboard management, symbol/library reuse enforcement, and automated local repository resource sync (`DESIGN.md`, `assets/`, `docs/design/<resource>.sketch`).

---

## Decision

Elevate **Sketch** to a first-class MCP-backed design backend alongside **PenPot** across `agentic-design-plugin`, `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and root `agentic` documentation (`FR-1` through `FR-6`):

1. **Dual First-Class Design Backends (`FR-1`)**:
   - Support both **PenPot** (`${PENPOT_MCP_URL:-http://localhost:4401/mcp}`) and **Sketch** (`${SKETCH_MCP_URL:-http://localhost:31126/mcp}`) in external Antigravity `mcp_config.json` configuration, preserving external/local-only fallback (e.g., Figma, `DESIGN.md`, `assets/`).
2. **Auto-Detection & One-Question Disambiguation (`FR-2`)**:
   - `@coding-design` and `@coding-clarify` auto-detect the target design backend from `docs/design/*.sketch`, `docs/design/*.penpot`, `DESIGN.md`, `specification.md` `## Design Resources`, and prompt/caller context.
   - When both or neither backend is indicated, `@coding-design` asks strictly **one question at a time** (via `[QUESTION_RELAY_REQUEST]` in Subagent Mode or `ask_question` in Standalone Mode).
3. **Fail-Fast MCP Connectivity (`FR-3`)**:
   - If the selected MCP server (`penpot` or `sketch`) is unreachable or returns transport/tool errors, `@coding-design` halts immediately with exact `SKETCH_MCP_URL` / `PENPOT_MCP_URL` setup guidance and never fabricates design data.
4. **Sketch MCP Workflow, Semantic Versioning & Symbol Reuse (`FR-4`)**:
   - Load Sketch `get_guide` topics (`mcp`, `use`, plus `layout`, `styling`, `symbols`, `assets`, `organization`) **before** any `run_code` call or document mutation.
   - Enforce non-destructive semantic versioning on Sketch pages and artboards (mirroring PenPot pages/screens) and inspect Libraries (`get_libraries`), Symbols (`get_design_assets`, `get_symbol_overrides`), Swatches, Shared Styles, and codebase components before authoring new ones.
5. **Local Repository Resource Sync & Offline Review (`FR-5`)**:
   - Mirror the `.penpot` local sync lifecycle for `docs/design/<resource>.sketch` across `@coding-design` (`design-spec.md`), `@coding-specify` (`## Design Resources`), `@coding-plan`, `@coding-develop` (inside `.worktrees/<slug>` with user-assisted save/export fallback for Sketch Cloud or unsaved/locked documents—never fabricating binary `.sketch` files), and offline MCP-free `@coding-review` (`Design Compliance & Local Resource Sync`).
6. **Cross-Plugin Documentation & Offline Contract Tests (`FR-6`)**:
   - Update all PenPot-only wording and add offline `uv run pytest` contract tests across `agentic-design-plugin`, `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and root `AGENTS.md` / `README.md`, while preserving strict `@coding-design` read-only workspace guardrails (no `edit_file`, no `run_command`) and MCP-free `@coding-review`.

---

## Consequences

### Positive
- Teams using Sketch gain full parity with PenPot across early discovery, bidirectional MCP authoring, semantic versioning, symbol/library reuse, local `.sketch` sync, and offline merge-blocking compliance review.
- Preserves [[architecture/adr-012-exclusive-code-change-authority|ADR-012]] read-only guardrails on `@coding-design`, offline MCP-free isolation on `@coding-review`, and Dual-Mode Relay timeout safety.

### Negative / Trade-offs
- Increases contract surface in `tests/test_plugin.py` across three plugin repositories and introduces a user-assisted save/export fallback path when Sketch documents reside in Sketch Cloud or are unsaved/locked.

---

## Related Documentation
- [[architecture/sketch-first-class-support|Architecture Plan: First-Class Sketch Support]]
- [[features/sketch-first-class-support|Feature: First-Class Sketch Support in agentic-design-plugin & Ecosystem]]
- [[architecture/adr-013-coding-design-plugin-and-penpot-mcp|ADR-013: Coding Design Plugin & PenPot MCP]]
- [[architecture/adr-018-design-workflow-integration-and-local-resource-sync|ADR-018: UI Design Resource Lifecycle, Versioning & Local Sync Compliance]]
- [Approved Specification](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md)
- [Approved Implementation Plan](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md)
- [Code Review & QA Audit](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md)
