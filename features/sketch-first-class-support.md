---
title: "First-Class Sketch Support in agentic-design-plugin & Ecosystem"
date: "2026-11-30"
status: "Merged / Released (Post-Merge Hook)"
phase: "Phase 7: Merge & Release Complete"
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
  - released
affected_plugins:
  - agentic-design-plugin
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - agentic
aliases:
  - sketch-first-class-support
---

# Feature: First-Class Sketch Support in `agentic-design-plugin` & Ecosystem

> [!NOTE] Lifecycle Status: Phase 7 Complete — Merged & Released (Post-Merge Hook, `defer_pr=false`)
> - **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md)
> - **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md)
> - **Code Review & QA Audit**: [review-sketch-first-class-support.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md)
> - **Architecture Plan**: [[architecture/sketch-first-class-support|Architecture Plan: First-Class Sketch Support]]
> - **Decision Record**: [[architecture/adr-019-sketch-first-class-support|ADR-019]]
> - **Merged PRs**: [`agentic-design-plugin` PR #2](https://github.com/gpfister/agentic-design-plugin/pull/2) (`2da82bd`), [`agentic-coding-plugin` PR #10](https://github.com/gpfister/agentic-coding-plugin/pull/10) (`b6398b5`), [`agentic-project-documenting-plugin` PR #4](https://github.com/gpfister/agentic-project-documenting-plugin/pull/4) (`4956d89`), [`agentic` PR #5](https://github.com/gpfister/agentic/pull/5) (`101efbc`).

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

## 4. Implementation, QA & Merge Verification Summary

All 4 polyrepo PRs have been merged into `main`, worktrees removed & pruned, and feature branches deleted:

- **`agentic-design-plugin`**: [PR #2](https://github.com/gpfister/agentic-design-plugin/pull/2) merged at `2da82bd` (`uv run pytest` — **7 passed in 0.02s**).
- **`agentic-coding-plugin`**: [PR #10](https://github.com/gpfister/agentic-coding-plugin/pull/10) merged at `b6398b5` (`uv run pytest` — **32 passed in 0.03s**).
- **`agentic-project-documenting-plugin`**: [PR #4](https://github.com/gpfister/agentic-project-documenting-plugin/pull/4) merged at `4956d89` (`uv run pytest` — **15 passed in 0.03s**).
- **`agentic` (root)**: [PR #5](https://github.com/gpfister/agentic/pull/5) merged at `101efbc` (`rg -n -i "penpot" AGENTS.md README.md` — **5/5 matches** pair PenPot with Sketch).
