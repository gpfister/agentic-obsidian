---
title: "Architecture Plan: First-Class Sketch Support in agentic-design-plugin & Ecosystem"
date: "2026-11-30"
status: "Plan Approved (Post-Plan Hook)"
slug: "sketch-first-class-support"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md"
adrs:
  - "[[architecture/adr-019-sketch-first-class-support|ADR-019]]"
tags:
  - architecture
  - agentic-design-plugin
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - sketch-first-class-support
  - planned
---

# Architecture Plan: First-Class Sketch Support in `agentic-design-plugin` & Ecosystem

> [!NOTE] Lifecycle Status: Post-Plan Hook (`defer_pr=true`)
> - **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md)
> - **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md)
> - **Decision Record**: [[architecture/adr-019-sketch-first-class-support|ADR-019]]
> - **Feature Note**: [[features/sketch-first-class-support|Feature: First-Class Sketch Support in agentic-design-plugin & Ecosystem]]

---

## 1. Multi-Backend Design Architecture & Lifecycle Flow

```mermaid
flowchart TD
    Clarify["@coding-clarify\n(Inspect docs/design/*.sketch, *.penpot, DESIGN.md, assets/)"] --> Detect{"@coding-design\nAuto-detect backend (FR-2)"}
    Detect -->|"Only Sketch"| SketchGuide["Sketch Pre-Flight:\nget_guide (mcp, use, domain topics) (FR-4)"]
    Detect -->|"Only PenPot"| PenPotMCP["PenPot MCP\n(PENPOT_MCP_URL :4401/mcp)"]
    Detect -->|"Both or Neither"| AskOne["Ask 1 question at a time\n(Question Relay / ask_question)"]
    AskOne -->|"Sketch"| SketchGuide
    AskOne -->|"PenPot"| PenPotMCP
    AskOne -->|"External / Local-only"| Fallback["External / Local Fallback\n(Figma, DESIGN.md, assets/)"]
    SketchGuide -->|"Fail-fast if down (FR-3)"| SketchAuthor["Inspect & Author via Sketch MCP\n(Semantic versioning + Symbol/Library reuse FR-4)"]
    PenPotMCP -->|"Fail-fast if down (FR-3)"| DesignSpec
    SketchAuthor --> DesignSpec["design-spec.md\n(## Component Reuse Audit +\n## Local Repository Resource Sync FR-5)"]
    Fallback --> DesignSpec
    DesignSpec --> Plan["@coding-plan\n(Schedule DESIGN.md, assets/, docs/design/*.sketch|.penpot)"]
    Plan --> Develop["@coding-develop (.worktrees/slug)\n(Write & commit code + local design resources;\nuser-assisted fallback if Sketch Cloud/unsaved)"]
    Develop --> Review["@coding-review (Offline, No MCP)\n(Audit git diff + local resources; block merge on drift)"]
```

---

## 2. Repository Topology & Work Breakdown

All changes are isolated in `<repo_root>/.worktrees/sketch-first-class-support` on branch `feature/sketch-first-class-support`, with primary working trees remaining on `main`/`master`. **Local Deployment**: Not Required for all 4 repositories.

| Repository | Worktree & Branch | Planned Scope | Verification |
| :--- | :--- | :--- | :--- |
| **`agentic-design-plugin`** | `.worktrees/sketch-first-class-support` (`feature/sketch-first-class-support`) | `plugin.json`, `pyproject.toml`, `README.md` (`SKETCH_MCP_URL` / `PENPOT_MCP_URL`), `rules/AGENTS.md`, `agents/coding-design/agent.md`, `skills/coding-design/SKILL.md`, `tests/test_plugin.py` | `uv run pytest` |
| **`agentic-coding-plugin`** | `.worktrees/sketch-first-class-support` (`feature/sketch-first-class-support`) | `rules/AGENTS.md` (Sections 5 & 9), `skills/coding-orchestrator/SKILL.md`, `agents/agent.md`, `agents/coding/agent.md`, `coding-clarify`, `coding-specify`, `coding-plan`, `coding-develop` (incl. Sketch Cloud/unsaved fallback), `coding-review` (MCP-free offline audit), `tests/test_plugin.py` | `uv run pytest` |
| **`agentic-project-documenting-plugin`** | `.worktrees/sketch-first-class-support` (`feature/sketch-first-class-support`) | `README.md`, `rules/AGENTS.md`, `skills/coding-document/SKILL.md`, `agents/coding-document/agent.md`, `tests/test_plugin.py` (`test_coding_design_archival_documented`) | `uv run pytest` |
| **`agentic` (Root)** | `.worktrees/sketch-first-class-support` (`feature/sketch-first-class-support`) | `AGENTS.md` and `README.md` wherever PenPot-only wording exists for `agentic-design-plugin`, `@coding-design`, `docs/design/*.penpot`, and `agentic-obsidian/designs/` | `rg -n -i "penpot" AGENTS.md README.md` |
