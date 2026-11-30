---
title: "First-Class Sketch Support in agentic-design-plugin & Ecosystem"
date: "2026-11-30"
status: "Ready to Merge (Pre-Merge Hook)"
phase: "Phase 6: Review & Pre-Merge"
slug: "sketch-first-class-support"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md"
adrs:
  - "[[architecture/adr-019-sketch-first-class-support|ADR-019: First-Class Sketch Support in agentic-design-plugin & Ecosystem]]"
tags:
  - feature
  - agentic-design-plugin
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - sketch
  - penpot
  - ready-to-merge
affected_plugins:
  - agentic-design-plugin
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - agentic
aliases:
  - sketch-first-class-support
---

# Feature: First-Class Sketch Support in `agentic-design-plugin` & Ecosystem

> [!NOTE] Lifecycle Status: Phase 6 Complete — Ready to Merge (Pre-Merge Hook, `defer_pr=true`)
> - **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md)
> - **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md)
> - **Code Review & QA Audit**: [review-sketch-first-class-support.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md)
> - **Architecture Plan**: [[architecture/sketch-first-class-support|Architecture Plan: First-Class Sketch Support]]
> - **Decision Record**: [[architecture/adr-019-sketch-first-class-support|ADR-019]]

---

## 1. Summary

Elevates **Sketch** to a first-class MCP-backed UI/UX design backend alongside **PenPot** across `agentic-design-plugin`, `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and root `agentic` workspace documentation, while preserving external/local-only fallbacks (e.g., Figma, `DESIGN.md`, `assets/`), strict `@coding-design` read-only workspace guardrails, and offline MCP-free `@coding-review` compliance auditing.

---

## 2. Functional Requirements (`FR-1` – `FR-6`)

| Requirement | Scope | Key Agents |
| :--- | :--- | :--- |
| **`FR-1`: First-Class Design Apps** | Support both **PenPot** and **Sketch** as first-class MCP-backed backends; preserve external/local-only fallback. | `@coding-design`, `@coding`, `@coding-clarify`, `@coding-specify`, `@coding-plan`, `@coding-develop`, `@coding-review` |
| **`FR-2`: Multi-App Selection & Fallback** | Auto-detect from `docs/design/*.sketch`, `docs/design/*.penpot`, `DESIGN.md`, `## Design Resources`, and prompt context; ask strictly one question at a time via Dual-Mode Question Relay when both or neither are indicated. | `@coding-design`, `@coding-clarify` |
| **`FR-3`: Sketch MCP Config & Fail-Fast** | Document `sketch` (`${SKETCH_MCP_URL:-http://localhost:31126/mcp}`) alongside `penpot` (`${PENPOT_MCP_URL:-http://localhost:4401/mcp}`) in external `mcp_config.json`; halt immediately without fabricating design data on MCP errors. | `@coding-design` |
| **`FR-4`: Sketch Workflow, Versioning & Reuse** | Load `get_guide` (`mcp`, `use`, domain topics) before `run_code`; inspect/author via Sketch MCP tools; enforce non-destructive semantic versioning on pages/artboards and reuse Libraries/Symbols/Swatches/Shared Styles. | `@coding-design` |
| **`FR-5`: Local Repository Resource Sync** | Mirror `.penpot` local sync for `DESIGN.md`, `assets/`, and `docs/design/<resource>.sketch` across `design-spec.md`, `specification.md`, `plan.md`, `@coding-develop` (with user-assisted Sketch Cloud/unsaved fallback), and offline `@coding-review`. | `@coding-design`, `@coding-specify`, `@coding-plan`, `@coding-develop`, `@coding-review` |
| **`FR-6`: Cross-Plugin Docs & Contract Tests** | Update PenPot-only wording across all 4 repositories and add offline `uv run pytest` contract tests preserving read-only `@coding-design` and MCP-free `@coding-review`. | All 4 repositories |

---

## 3. Edge Cases & Mitigations

- **Both `.penpot` and `.sketch` in `docs/design/`** or **neither present**: `@coding-design` asks strictly one question via Question Relay / `ask_question` before making MCP calls.
- **Sketch MCP unreachable (`localhost:31126/mcp`)**: Fail fast with exact endpoint/tool error and `SKETCH_MCP_URL` setup guidance; never fabricate design data.
- **Sketch document in Sketch Cloud or unsaved/locked**: `@coding-develop` triggers user-assisted save/export fallback instead of fabricating binary `.sketch` files.
- **Mutating Sketch via `run_code` without guide context**: Enforce `get_guide` pre-flight prior to `run_code`.
- **Missing companion plugins**: Preserve graceful degradation when `agentic-project-documenting-plugin` or `agentic-coding-plugin` is absent.

---

## 4. Implementation & QA Verification Summary

All 4 polyrepo worktrees on `feature/sketch-first-class-support` passed `@coding-review` ([review-sketch-first-class-support.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md)) with zero unplanned changes and Local Deployment Not Required:

- **`agentic-design-plugin`** (`9d119f9501c35695ae7d4f117589726d3145dc0a`, 7 files `+144/-70`): `uv run pytest` — **7 passed in 0.02s**.
- **`agentic-coding-plugin`** (`d41c467c016d38bc67bdfdd894c51a6020a6d8c1`, 10 files `+79/-44`): `uv run pytest` — **32 passed in 0.03s**.
- **`agentic-project-documenting-plugin`** (`223a01d832e15dbdab4bf34b07f3675edefea2d2`, 5 files `+19/-5`): `uv run pytest` — **15 passed in 0.03s**.
- **`agentic` (root)** (`11d57c4506afb8b2394a3a10483db5e407737fb9`, 2 files `+8/-7`): `rg -n -i "penpot" AGENTS.md README.md` — **5/5 matches** pair PenPot with Sketch.
