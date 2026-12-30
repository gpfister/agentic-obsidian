---
title: "Architecture Plan: agentic-coding Consolidation & Workspace Scaffolding"
date: "2026-12-30"
status: "Merged / Released (Post-Merge Hook)"
slug: "agentic-coding-consolidation"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/review-agentic-coding-consolidation.md"
adrs:
  - "[[architecture/adr-020-agentic-coding-consolidation|ADR-020]]"
tags:
  - architecture
  - agentic-coding
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - agentic-project-grooming-plugin
  - consolidation
  - released
  - completed
---

# Architecture Plan: `agentic-coding` Consolidation & Workspace Scaffolding

> [!NOTE] Lifecycle Status: Merged / Completed (`Post-Merge Hook`)
> - **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/specification.md)
> - **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/plan.md)
> - **QA Review Report**: [review-agentic-coding-consolidation.md](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/review-agentic-coding-consolidation.md) (**PASS**)
> - **Release Status**: [`agentic` PR #6](https://github.com/gpfister/agentic/pull/6) squash-merged into `main` (`6bcbf07`); `agentic-coding` initialized locally on `main` (`e3e4aa3`, no remote configured).
> - **Feature Spec**: [[features/agentic-coding-consolidation|Feature: agentic-coding Consolidation]]
> - **Plugin Page**: [[plugins/agentic-coding|Plugin: agentic-coding]]
> - **Decision Record**: [[architecture/adr-020-agentic-coding-consolidation|ADR-020: Consolidate Coding, Documenting & Grooming Plugins into agentic-coding]]

---

## 1. Consolidation Architecture & Component Topology

`agentic-coding` unifies three previously separate Antigravity plugin repositories—`agentic-coding-plugin`, `agentic-project-documenting-plugin`, and `agentic-project-grooming-plugin`—into a single standalone repository at `/Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/` while keeping the three legacy directories untouched locally during this phase.

```mermaid
flowchart TD
    subgraph Sources["Legacy Source Plugins (Read-Only)"]
        ACP["agentic-coding-plugin\n8 agents, 3 skills, rules, tests"]
        APDP["agentic-project-documenting-plugin\n1 agent (coding-document), 1 skill, rules, tests"]
        APGP["agentic-project-grooming-plugin\n1 agent (coding-groom), 1 skill, rules, tests"]
    end

    subgraph Target["agentic-coding (New Standalone Repo - main)"]
        Manifest["plugin.json + pyproject.toml + LICENSE + .gitignore + scripts/post_install.sh"]
        Agents["agents/agent.md + 10 Subagents\n(coding, clarify, specify, plan, develop, deploy, review, merge, document, groom)"]
        Skills["skills/\n(coding-orchestrator, clean-code-reviewer, system, coding-document, project-grooming)"]
        Rules["rules/AGENTS.md\n(Coding + Obsidian + Grooming Standards)"]
        Docs["README.md + CONTRIBUTING.md"]
        Tests["tests/\n(Unified pytest suite with shared frontmatter helpers)"]
    end

    subgraph Root["agentic/ Root Workspace (main @ 6bcbf07)"]
        RootFiles["Makefile (REPOS) + .gitignore (/agentic-coding/)\nAGENTS.md + README.md"]
    end

    ACP --> Agents
    APDP --> Agents
    APGP --> Agents
    ACP --> Skills
    APDP --> Skills
    APGP --> Skills
    ACP --> Rules
    APDP --> Rules
    APGP --> Rules
    ACP --> Tests
    APDP --> Tests
    APGP --> Tests
    Target -.->|"Registered in"| Root
```

---

## 2. Repository Breakdown & Branching Strategy

| Repository | Path | Branch / Isolation | Remote Push | Local Deployment |
| :--- | :--- | :--- | :--- | :--- |
| **`agentic-coding`** (New) | [agentic-coding/](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding) | `main` (`git init -b main`, initial commit `e3e4aa3`) | **No** (local-only, no remote configured) | Not Required |
| **`agentic`** (Root Workspace) | [agentic/](file:///Users/gpfister/Development/Projects/gpfister/agentic) | `main` ([PR #6](https://github.com/gpfister/agentic/pull/6) squash-merged at `6bcbf07`; worktree removed & pruned) | Merged to `origin/main` | Not Required |
| **Legacy Source Plugins** | `agentic-coding-plugin/`, `agentic-project-documenting-plugin/`, `agentic-project-grooming-plugin/` | Read-only (`main`, clean & unmodified) | N/A | N/A |

---

## 3. Execution Plan Summary

### Phase 1: `agentic-coding/` Standalone Plugin Repository
1. **Initialize & Package (`FR-1`, `FR-2`)**:
   - Initialize `agentic-coding/` on `main` with no remote.
   - Author `plugin.json` (`name: "agentic-coding"`, `version: "0.1.0"`, `license: "MIT"`, `scripts.post_install: "scripts/post_install.sh"`), `pyproject.toml` (`requires-python >= 3.11`, `pydantic>=2.10.0`, `pytest>=8.0.0`), `LICENSE`, `.gitignore`, and executable `scripts/post_install.sh`.
2. **Merge Subagents (`FR-3`)**:
   - Copy all 10 collision-free subagent directories (`coding`, `coding-clarify`, `coding-specify`, `coding-plan`, `coding-develop`, `coding-deploy`, `coding-review`, `coding-merge`, `coding-document`, `coding-groom`) into `agentic-coding/agents/`.
   - Author consolidated `agentic-coding/agents/agent.md` documenting all 10 subagents, tool privilege flags, Dual-Mode Orchestration, Exclusive `@coding-develop` Code-Change Authority, Question & Artifact Approval Relay Protocols, 7-stage coding workflow, Obsidian worktree/PR lifecycle, and 4-step grooming pipeline.
3. **Merge Skills, Rules & Docs (`FR-4`, `FR-5`, `FR-6`)**:
   - Copy `clean-code-reviewer/`, `coding-orchestrator/`, `system/`, `coding-document/`, and `project-grooming/` into `agentic-coding/skills/`, updating internal references to `agentic-coding` while preserving external companion checks (`@coding-design`, `@coding-investigate`, `@coding-monitor`, `@coding-research`, `agentic-prompt-triage-plugin`).
   - Consolidate `rules/AGENTS.md` without contradictions and author `README.md` and `CONTRIBUTING.md`.
4. **Consolidate Tests & Initial Commit (`FR-7`)**:
   - Merge pytest suites into `agentic-coding/tests/` using shared `parse_frontmatter` / alias helpers, adapting legacy plugin-name assertions to `agentic-coding`.
   - Run `./scripts/post_install.sh` and `uv run pytest` (must pass 100% with exit code `0`), then commit to `main`.

### Phase 2: Root `agentic/` Workspace Integration (`FR-8`)
- Inside `.worktrees/agentic-coding-consolidation` (merged via [PR #6](https://github.com/gpfister/agentic/pull/6) at `6bcbf07`):
  - Added `agentic-coding` to `Makefile` (`REPOS`) and `/agentic-coding/` to `.gitignore` while keeping the three legacy entries.
  - Registered `agentic-coding/` in `AGENTS.md` (directory tree & Plugin Ecosystem Catalog) and `README.md` (`Repositories & Sub-projects` table).
  - Verified with `git diff` and `make help`; worktree and feature branch cleaned up post-merge.

---

## 4. Implementation & QA Verification Summary

- **`agentic-coding/` (`main` @ `e3e4aa3`)**:
  - 29 files committed (`uv.lock` generated via `./scripts/post_install.sh`); `scripts/post_install.sh` verified executable (`-rwxr-xr-x`); `git remote -v` empty.
  - `uv run pytest -v`: **39 passed in 0.03s** (`tests/test_plugin.py`, `tests/test_document.py`, `tests/test_groom.py`, sharing `tests/helpers.py`).
- **`agentic/` (`main` @ `6bcbf07`)**:
  - `.gitignore` (`+/agentic-coding/`), `AGENTS.md` (+7 lines), `Makefile` (`REPOS` updated), `README.md` (`Repositories & Sub-projects` row added).
  - `make help` exited `0`; zero unplanned changes; legacy source plugins untouched on `main`.
