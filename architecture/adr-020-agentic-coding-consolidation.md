---
adr_id: "020"
title: "Consolidate Coding, Documenting & Grooming Plugins into agentic-coding"
status: "accepted"
date: "2026-12-30"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/review-agentic-coding-consolidation.md"
tags:
  - architecture-decision
  - agentic-coding
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - agentic-project-grooming-plugin
  - consolidation
  - accepted
aliases:
  - ADR-020
  - adr-020-agentic-coding-consolidation
---

# ADR-020: Consolidate Coding, Documenting & Grooming Plugins into `agentic-coding`

> [!NOTE] Status: Accepted (Pre-Merge Hook)
> Approved specification ([specification.md](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/specification.md)), implementation plan ([plan.md](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/plan.md)), and QA review ([review-agentic-coding-consolidation.md](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/review-agentic-coding-consolidation.md)) passed with **39/39 pytest tests passing** in `agentic-coding` (`main` `e3e4aa3`) and root workspace integration ready in `agentic` (`.worktrees/agentic-coding-consolidation` `cfc9ab2`).

## Context

Maintaining `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and `agentic-project-grooming-plugin` as three separate Git repositories created recurring operational friction:
1. **Cross-Plugin Conditional Complexity**: `@coding` lifecycle hooks (`Post-Plan`, `Pre-Merge`, `Post-Merge`) and `/project-grooming` handoffs had to maintain conditional checks and fallback prose across three separate repositories.
2. **Duplicated Boilerplate**: Identical `pyproject.toml`, `LICENSE`, `.gitignore`, `scripts/post_install.sh`, and `tests/test_plugin.py` frontmatter/manifest validation harnesses were duplicated across all three repositories.
3. **Protocol Drift Risk**: Shared architectural invariants—[[architecture/adr-005-question-relay-protocol|Question Relay (ADR-005)]], [[architecture/adr-006-artifact-approval-relay-protocol|Artifact Approval Relay (ADR-006)]], [[architecture/adr-008-dual-mode-coding-orchestrator|Dual-Mode Orchestration (ADR-008)]], [[architecture/adr-011-worktree-based-development-lifecycle|Worktree Isolation (ADR-011)]], [[architecture/adr-012-exclusive-code-change-authority|Exclusive Code-Change Authority (ADR-012)]], and [[architecture/adr-016-obsidian-vault-worktree-and-pr-lifecycle|Obsidian Vault Worktree & PR Lifecycle (ADR-016)]]—had to be synchronized manually across three rule sets and test suites.

---

## Decision

Consolidate `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and `agentic-project-grooming-plugin` into a single, self-contained Antigravity plugin repository at `/Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding/` while keeping the three legacy directories untouched locally during the transition phase:

1. **Standalone Repository Initialization (`FR-1`, `FR-2`)**:
   - Initialize `agentic-coding/` on branch `main` (`git init -b main`) with an initial commit (`e3e4aa3`) and **no remote configured or pushed**.
   - Package with `plugin.json` (`"name": "agentic-coding"`, `"version": "0.1.0"`, `"license": "MIT"`), `pyproject.toml` (`requires-python >= 3.11`, `pydantic>=2.10.0`, `pytest>=8.0.0`), `LICENSE`, `.gitignore`, and executable `scripts/post_install.sh`.
2. **Unified 10-Subagent & 5-Skill Catalog (`FR-3`, `FR-4`)**:
   - Merge all 10 collision-free subagents (`@coding`, `@coding-clarify`, `@coding-specify`, `@coding-plan`, `@coding-develop`, `@coding-deploy`, `@coding-review`, `@coding-merge`, `@coding-document`, `@coding-groom`) under `agentic-coding/agents/` with a unified `agents/agent.md` catalog.
   - Merge `clean-code-reviewer`, `coding-orchestrator`, `system`, `coding-document`, and `project-grooming` under `agentic-coding/skills/`, treating coding, documenting, and grooming as native capabilities while preserving external companion checks (`@coding-design`, `@coding-investigate`, `@coding-monitor`, `@coding-research`, `agentic-prompt-triage-plugin`).
3. **Consolidated Rules, Docs & Shared Test Harness (`FR-5`, `FR-6`, `FR-7`)**:
   - Merge `rules/AGENTS.md` from all three plugins without contradictions.
   - Author unified `README.md` and `CONTRIBUTING.md`.
   - Consolidate pytest validation into `agentic-coding/tests/` with shared frontmatter parsing helpers (`tests/helpers.py`) and assertions updated to `agentic-coding`.
4. **Non-Destructive Root Workspace Registration (`FR-8`)**:
   - Register `agentic-coding` in root `agentic/Makefile` (`REPOS`), `agentic/.gitignore` (`/agentic-coding/`), `agentic/AGENTS.md`, and `agentic/README.md` via `.worktrees/agentic-coding-consolidation` (`feature/agentic-coding-consolidation`), while preserving `agentic-coding-plugin/`, `agentic-project-documenting-plugin/`, and `agentic-project-grooming-plugin/` locally untouched.

---

## Consequences

### Positive
- Eliminates boilerplate duplication and protocol drift across the core engineering, documentation, and grooming workflows.
- Simplifies installation (`./scripts/post_install.sh`) and verification (`uv run pytest`) into a single repository.
- Preserves all existing safety boundaries (`@coding-develop` exclusive code-change authority, `@coding-document` vault-only worktree scope, `@coding-groom` read-only interrogation) and keeps legacy repositories intact for safe rollback or gradual deprecation.

### Negative / Trade-offs
- Temporarily increases root workspace surface area while both `agentic-coding/` and the three legacy plugin directories coexist locally until a future deprecation/removal phase.
- Requires updating external companion plugins (e.g., `agentic-prompt-triage-plugin`, `agentic-design-plugin`) in a follow-up effort if they later drop legacy plugin-name checks.

---

## Related Documentation
- [[architecture/agentic-coding-consolidation|Architecture Plan: agentic-coding Consolidation & Workspace Scaffolding]]
- [[features/agentic-coding-consolidation|Feature Spec: agentic-coding Consolidation]]
- [[plugins/agentic-coding|Plugin: agentic-coding]]
- [[architecture/adr-004-standardize-plugin-repository-names|ADR-004: Standardize Plugin Repository Names]]
- [[architecture/adr-008-dual-mode-coding-orchestrator|ADR-008: Dual-Mode Coding Orchestrator]]
- [[architecture/adr-011-worktree-based-development-lifecycle|ADR-011: Worktree-Based Development Lifecycle]]
- [[architecture/adr-012-exclusive-code-change-authority|ADR-012: Exclusive Code-Change Authority]]
- [[architecture/adr-016-obsidian-vault-worktree-and-pr-lifecycle|ADR-016: Obsidian Vault Worktree & PR Lifecycle]]
- [Approved Specification](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/specification.md)
- [Approved Implementation Plan](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/plan.md)
- [QA Review Report](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/review-agentic-coding-consolidation.md)
