---
title: "Architecture Plan: First-Class Sketch Support in agentic-design-plugin & Ecosystem"
date: "2026-11-30"
status: "Ready to Merge (Pre-Merge Hook)"
slug: "sketch-first-class-support"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md"
adrs:
  - "[[architecture/adr-019-sketch-first-class-support|ADR-019]]"
tags:
  - architecture
  - agentic-design-plugin
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - sketch-first-class-support
  - ready-to-merge
---

# Architecture Plan: First-Class Sketch Support in `agentic-design-plugin` & Ecosystem

> [!NOTE] Lifecycle Status: Pre-Merge Hook (`defer_pr=true`)
> - **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/specification.md)
> - **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/plan.md)
> - **Code Review & QA Audit**: [review-sketch-first-class-support.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md)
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

## 2. Repository Topology, Implementation Commits & Verification

All changes are isolated in `<repo_root>/.worktrees/sketch-first-class-support` on branch `feature/sketch-first-class-support`, with primary working trees remaining on `main`/`master`. **Local Deployment**: Not Required for all 4 repositories. **Unplanned Changes**: None.

| Repository | Worktree & Commit | Implemented Scope | Verification Result |
| :--- | :--- | :--- | :--- |
| **`agentic-design-plugin`** | `.worktrees/sketch-first-class-support` (`9d119f9`) | `README.md`, `agents/coding-design/agent.md`, `plugin.json`, `pyproject.toml`, `rules/AGENTS.md`, `skills/coding-design/SKILL.md`, `tests/test_plugin.py` (7 files, `+144/-70`) | `uv run pytest`: **7 passed in 0.02s** |
| **`agentic-coding-plugin`** | `.worktrees/sketch-first-class-support` (`d41c467`) | `agents/agent.md`, `agents/coding-clarify/agent.md`, `agents/coding-develop/agent.md`, `agents/coding-plan/agent.md`, `agents/coding-review/agent.md`, `agents/coding-specify/agent.md`, `agents/coding/agent.md`, `rules/AGENTS.md`, `skills/coding-orchestrator/SKILL.md`, `tests/test_plugin.py` (10 files, `+79/-44`) | `uv run pytest`: **32 passed in 0.03s** |
| **`agentic-project-documenting-plugin`** | `.worktrees/sketch-first-class-support` (`223a01d`) | `README.md`, `agents/coding-document/agent.md`, `rules/AGENTS.md`, `skills/coding-document/SKILL.md`, `tests/test_plugin.py` (5 files, `+19/-5`) | `uv run pytest`: **15 passed in 0.03s** |
| **`agentic` (Root)** | `.worktrees/sketch-first-class-support` (`11d57c4`) | `AGENTS.md`, `README.md` (2 files, `+8/-7`) | `rg -n -i "penpot" AGENTS.md README.md`: **5/5 matches** pair PenPot with Sketch |
