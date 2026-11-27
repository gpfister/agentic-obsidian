---
title: "Architecture Plan: Design Workflow Integration & Local Resource Sync"
date: "2026-11-27"
status: "Implemented & Reviewed (Pre-Merge Hook)"
slug: "design-workflow-integration"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/475d9cd9-9ba8-40aa-bf3c-0b79c1d1cb56/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/5ad6c8bc-7024-4816-9d5f-81b572a35645/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/edaba368-6ae4-419c-b1c1-bd1d1ebfff29/review-design-workflow-integration.md"
adrs:
  - "[[architecture/adr-018-design-workflow-integration-and-local-resource-sync|ADR-018]]"
tags:
  - architecture
  - agentic-design-plugin
  - agentic-coding-plugin
  - design-workflow-integration
  - reviewed
---

# Architecture Plan: Design Workflow Integration & Local Resource Sync

> [!NOTE] Lifecycle Status: Pre-Merge Hook (`defer_pr=true`)
> - **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/475d9cd9-9ba8-40aa-bf3c-0b79c1d1cb56/specification.md)
> - **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/5ad6c8bc-7024-4816-9d5f-81b572a35645/plan.md)
> - **QA Review**: [review-design-workflow-integration.md](file:///Users/gpfister/.gemini/antigravity/brain/edaba368-6ae4-419c-b1c1-bd1d1ebfff29/review-design-workflow-integration.md) (**PASS** — `7/7` tests in `agentic-design-plugin`, `31/31` tests in `agentic-coding-plugin`, zero unplanned changes)
> - **Decision Record**: [[architecture/adr-018-design-workflow-integration-and-local-resource-sync|ADR-018]]
> - **Feature Note**: [[features/design-workflow-integration|Feature: UI Design Resource Lifecycle, Versioning & Compliance]]

---

## 1. End-to-End Lifecycle Flow

```mermaid
flowchart LR
    Clarify["@coding-clarify\n(Clarify UI design availability)"] -->|"Early discovery (FR-1)"| DesignEarly["@coding-design\n(Locate/init PenPot, semantic versioning FR-2)"]
    DesignEarly --> Specify["@coding-specify\n(specification.md ## Design Resources FR-1)"]
    Clarify -->|"Non-UI / External / Fallback (FR-5)"| Specify
    Specify --> DesignStage["@coding-design\n(design-spec.md: Component Reuse Audit FR-5 +\nLocal Repository Resource Sync FR-3)"]
    DesignStage --> Plan["@coding-plan\n(Schedule DESIGN.md, assets/, docs/design/*.penpot FR-3)"]
    Plan --> Develop["@coding-develop\n(Write & commit code + local design resources in .worktrees/slug)"]
    Develop --> Review["@coding-review (Offline, No MCP)\n(Audit git diff + local resources; block merge on drift FR-4)"]
```

---

## 2. Multi-Repository Implementation Summary

Both repositories were implemented by `@coding-develop` inside isolated `.worktrees/design-workflow-integration` worktrees on `feature/design-workflow-integration` with zero unplanned changes.

### Repository 1: `agentic-design-plugin`
- **Worktree**: `agentic-design-plugin/.worktrees/design-workflow-integration` (`feature/design-workflow-integration`, commit `887dbb1`)
- **Modified Files** (`4 files`, `+63 / -14`):
  1. [rules/AGENTS.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/rules/AGENTS.md) (`+8`) — Early discovery/creation (`FR-1`), non-destructive semantic versioning on PenPot pages/screens (`FR-2`), read-only `design-spec.md` local sync targets (`FR-3`), component reuse (`FR-5`).
  2. [agents/coding-design/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/agents/coding-design/agent.md) (`+19 / -8`) — Early discovery/creation support (`FR-1`), PenPot semantic versioning (`FR-2`), `## Component Reuse Audit` (`FR-5`) and `## Local Repository Resource Sync` (`FR-3`) in `design-spec.md`.
  3. [skills/coding-design/SKILL.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/skills/coding-design/SKILL.md) (`+9 / -6`) — Mirror `FR-1`, `FR-2`, `FR-3`, `FR-5`.
  4. [tests/test_plugin.py](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/tests/test_plugin.py) (`+27`) — Offline contract tests for `FR-1`, `FR-2`, `FR-3`, `FR-5`.
- **Verification**:
  - `uv --directory agentic-design-plugin/.worktrees/design-workflow-integration run pytest -v` -> **7 passed in 0.02s**.

### Repository 2: `agentic-coding-plugin`
- **Worktree**: `agentic-coding-plugin/.worktrees/design-workflow-integration` (`feature/design-workflow-integration`, commit `0b86676`)
- **Modified Files** (`10 files`, `+183 / -43`):
  1. [rules/AGENTS.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/rules/AGENTS.md) (`+20`) — Document `FR-1`, `FR-3`, `FR-4`, and `FR-5`.
  2. [agents/coding/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/agents/coding/agent.md) (`+38 / -19`), [skills/coding-orchestrator/SKILL.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/skills/coding-orchestrator/SKILL.md) (`+11 / -9`), [agents/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/agents/agent.md) (`+13 / -9`) — Phase 1/2 orchestration & Mermaid flowchart updates for early `@coding-design` discovery (`FR-1`), fallback (`FR-5`), and context propagation to `@coding-plan`, `@coding-develop`, `@coding-review`.
  3. [agents/coding-clarify/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/agents/coding-clarify/agent.md) (`+8 / -2`) & [agents/coding-specify/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/agents/coding-specify/agent.md) (`+3`) — Design resource clarification (`FR-1`, `FR-5`) and mandatory `## Design Resources` section in `specification.md`.
  4. [agents/coding-plan/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/agents/coding-plan/agent.md) (`+6 / -1`) — Schedule `DESIGN.md`, `assets/`, `docs/design/<resource>.penpot` (`FR-3`) and component reuse mapping (`FR-5`).
  5. [agents/coding-develop/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/agents/coding-develop/agent.md) (`+2`) — Write & commit `DESIGN.md`, `assets/`, `docs/design/<resource>.penpot` in `.worktrees/<slug>` (`FR-3`) and enforce component reuse (`FR-5`).
  6. [agents/coding-review/agent.md](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/agents/coding-review/agent.md) (`+14 / -3`) — Offline (no MCP) audit of `git diff` + local design resources, mandatory `Design Compliance & Local Resource Sync` section in `review-<slug>.md` blocking merge on drift/missing updates (`FR-4`), and component reuse/fallback checks (`FR-5`).
  7. [tests/test_plugin.py](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/tests/test_plugin.py) (`+68`) — Contract tests for `FR-1`, `FR-3`, `FR-4`, `FR-5`.
- **Verification**:
  - `uv --directory agentic-coding-plugin/.worktrees/design-workflow-integration run pytest -v` -> **31 passed in 0.03s**.
