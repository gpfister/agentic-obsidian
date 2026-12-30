---
plugin_name: "agentic-coding"
status: "active"
tags:
  - antigravity-plugin
  - component-spec
  - subagents
  - markdown-agents
  - coding-workflow
  - documentation
  - project-grooming
version: "0.1.0"
adrs:
  - "[[architecture/adr-020-agentic-coding-consolidation|ADR-020]]"
---

# Plugin: `agentic-coding`

## Overview

`agentic-coding` is the consolidated core companion plugin in the `agentic` ecosystem, unifying `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and `agentic-project-grooming-plugin` into a single standalone repository at [`agentic-coding/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/). It bundles **10 declarative markdown subagents**, **5 progressive-disclosure skills**, consolidated **coding + Obsidian + grooming rules**, and a **unified pytest suite (39 tests)**.

> [!NOTE] Consolidation Origin
> Created per [[architecture/adr-020-agentic-coding-consolidation|ADR-020]] and [[features/agentic-coding-consolidation|agentic-coding Consolidation]]. Legacy plugins (`agentic-coding-plugin`, `agentic-project-documenting-plugin`, `agentic-project-grooming-plugin`) remain locally intact during the transition phase.

---

## Components

### 1. Manifest, Environment & Setup
- **Manifest**: [`plugin.json`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/plugin.json) — `name: "agentic-coding"`, `version: "0.1.0"`, `license: "MIT"`, `scripts.post_install: "scripts/post_install.sh"`.
- **Dependencies**: [`pyproject.toml`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/pyproject.toml) (`requires-python >= 3.11`, `pydantic>=2.10.0`, `pytest>=8.0.0`, managed via `uv`).
- **Setup Script**: [`scripts/post_install.sh`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/scripts/post_install.sh).
- **Rules**: [`rules/AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/rules/AGENTS.md) — unified engineering, Obsidian vault documentation, and project grooming standards.
- **Documentation**: [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/README.md) and [`CONTRIBUTING.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/CONTRIBUTING.md).
- **Tests**: [`tests/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/tests/) (`helpers.py`, `test_plugin.py`, `test_document.py`, `test_groom.py`).

### 2. Declarative Markdown Subagents (`agents/`)
Cataloged in [`agents/agent.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/agents/agent.md):

| Handle | Role | Key Capabilities |
| :--- | :--- | :--- |
| **`@coding`** | Lifecycle Orchestrator | Dual-Mode 7-stage pipeline orchestration, multi-hop Question & Artifact Approval Relay, Pre-Clarified Fast-Path, `DesignCheck` & `defer_pr` hooks |
| **`@coding-clarify`** | Stage 1: Clarifier | Matt Pocock `/grill-me` interrogation (one question at a time) & early UI design discovery |
| **`@coding-specify`** | Stage 2: Specification Architect | Verifiable `specification.md` authoring with mandatory `## Design Resources` section |
| **`@coding-plan`** | Stage 3: Architecture Planner | Multi-repo `plan.md` breakdown, branch planning, local deployment assessment, local design sync scheduling |
| **`@coding-develop`** | Stage 4: Software Engineer | **Exclusive code-change authority** (`edit_file`), isolated `.worktrees/<slug>` development, tests & linting |
| **`@coding-deploy`** | Stage 5: Local Deployment Specialist | Local deployment execution targeting `worktree_path`, health probes, `deployment-issue.md` self-healing loop |
| **`@coding-review`** | Stage 6: QA Gatekeeper | Offline plan-vs-changes git audit, design compliance (`DESIGN.md`, `assets/`, `docs/design/`), `review-<slug>.md`, Unplanned Changes Gate |
| **`@coding-merge`** | Stage 7: Release & Merge Engineer | Code repository merge/PR creation, Hybrid PR Waiting Gate, base sync, branch & worktree cleanup |
| **`@coding-document`** | Documentation Specialist | Obsidian vault (`agentic-obsidian/` / `*-obsidian/`) notes, ADRs, session archival, `git-status.md`, self-managed `docs/<slug>` worktree & `defer_pr` lifecycle |
| **`@coding-groom`** | Project Grooming Specialist | Non-destructive gap analysis, 7-dimension grilling, `Project_Request_Grooming.md` approval gate, scaffolding delegation |

### 3. Progressive-Disclosure Skills (`skills/`)
- [`skills/coding-orchestrator/SKILL.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/skills/coding-orchestrator/SKILL.md) — 7-stage orchestration playbook (`coding`)
- [`skills/clean-code-reviewer/SKILL.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/skills/clean-code-reviewer/SKILL.md) — Code quality & architectural cleanliness review (`clean-code-reviewer`)
- [`skills/system/run-workflow/SKILL.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/skills/system/run-workflow/SKILL.md) — System workflow execution helper
- [`skills/coding-document/SKILL.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/skills/coding-document/SKILL.md) — Obsidian vault documentation & `defer_pr` release strategy (`coding-document`)
- [`skills/project-grooming/SKILL.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/skills/project-grooming/SKILL.md) — 4-step interactive project grooming (`/project-grooming`)

---

## Core Protocols & External Companions

- **Core Protocols**: Exclusive `@coding-develop` Code-Change Authority ([[architecture/adr-012-exclusive-code-change-authority|ADR-012]]), `.worktrees/<slug>` Worktree Isolation ([[architecture/adr-011-worktree-based-development-lifecycle|ADR-011]]), Question Relay ([[architecture/adr-005-question-relay-protocol|ADR-005]]), Artifact Approval Relay ([[architecture/adr-006-artifact-approval-relay-protocol|ADR-006]]), and Obsidian Vault Worktree & PR Lifecycle (`defer_pr`, [[architecture/adr-016-obsidian-vault-worktree-and-pr-lifecycle|ADR-016]]).
- **External Companion Plugins**: `agentic-design-plugin` (`@coding-design`), `agentic-issue-investigation-plugin` (`@coding-investigate`), `agentic-task-monitoring-plugin` (`@coding-monitor`), `agentic-topic-researching-plugin` (`@coding-research`), and `agentic-prompt-triage-plugin`.

---

## Related Documentation
- [[architecture/adr-020-agentic-coding-consolidation|ADR-020: Consolidate Coding, Documenting & Grooming Plugins into agentic-coding]]
- [[architecture/agentic-coding-consolidation|Architecture Plan: agentic-coding Consolidation]]
- [[features/agentic-coding-consolidation|Feature: agentic-coding Consolidation]]
- [[plugins/agentic-coding-plugin|Legacy: agentic-coding-plugin]]
- [[plugins/agentic-project-documenting-plugin|Legacy: agentic-project-documenting-plugin]]
- [[plugins/agentic-project-grooming-plugin|Legacy: agentic-project-grooming-plugin]]
