---
adr_id: "019"
title: "First-Class Sketch Support in agentic-design-plugin & Ecosystem"
status: "accepted"
date: "2026-11-30"
tags:
  - architecture-decision
  - agentic-design-plugin
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - sketch
  - penpot
  - accepted
  - released
aliases:
  - ADR-019
---

# ADR-019: First-Class Sketch Support in `agentic-design-plugin` & Ecosystem

> [!NOTE] Canonical Record
> Full ADR maintained at [[architecture/adr-019-sketch-first-class-support|architecture/adr-019-sketch-first-class-support]].

- **Status**: Accepted & Released (Post-Merge Hook, `slug=sketch-first-class-support`) — Merged into `main` across all 4 repositories (`agentic-design-plugin` PR #2 `2da82bd`, `agentic-coding-plugin` PR #10 `b6398b5`, `agentic-project-documenting-plugin` PR #4 `4956d89`, `agentic` PR #5 `101efbc`) with zero unplanned changes.
- **Decision**: Elevate **Sketch** (`${SKETCH_MCP_URL:-http://localhost:31126/mcp}`) to a first-class MCP-backed design backend alongside **PenPot** (`${PENPOT_MCP_URL:-http://localhost:4401/mcp}`) across `agentic-design-plugin`, `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and root `agentic` documentation, with auto-detection, one-question disambiguation, fail-fast MCP connectivity, Sketch `get_guide` pre-flight before `run_code`, non-destructive semantic versioning on pages/artboards, library/symbol reuse, `docs/design/<resource>.sketch` local sync (with user-assisted Sketch Cloud/unsaved fallback), and offline MCP-free `@coding-review` compliance auditing.
