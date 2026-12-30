---
title: "Architecture Decision Records Index"
date: "2026-12-30"
tags:
  - architecture-decisions
  - adrs
  - index
---

# Architecture Decision Records (ADRs)

Directory of formal Architecture Decision Records for the `agentic` workspace.

| ADR ID | Title | Status | Date | Primary Topics |
| :--- | :--- | :--- | :--- | :--- |
| [[architecture/adr-001-standardize-agent-handles\|ADR-001]] | Standardize Subagent Handles, Aliases, and Skill Identifiers to Coding Namespace | Accepted | 2026-10-26 | Agent handles, `@coding-*` namespace, skill standardization |
| [[architecture/adr-002-agent-display-names-and-plugin-renames\|ADR-002]] | Agent Display Names Standardization & Dual Plugin Repository Rename | Accepted | 2026-10-28 | Display names, `agentic-monitor-plugin`, `agentic-document-plugin` |
| [[architecture/adr-003-project-grooming-plugin\|ADR-003]] | Project Grooming Architecture, Skill-Only Execution, Grilling Protocol, Interactive Approval Gate, and Cross-Plugin Delegation | Accepted | 2026-10-31 | `/project-grooming`, 7-category grilling, interactive approval gate |
| [[architecture/adr-004-standardize-plugin-repository-names\|ADR-004]] | Standardize Antigravity Plugin Repository Names to Descriptive Action Grammar | Accepted | 2026-11-02 | Repository renames, descriptive action naming grammar |
| [[architecture/adr-005-question-relay-protocol\|ADR-005]] | Question Relay Protocol for Subagent User Inquiries | Accepted | 2026-11-05 | 60-second host timeout mitigation, question relay envelopes, subagent classification |
| [[architecture/adr-006-artifact-approval-relay-protocol\|ADR-006]] | Artifact Approval Relay Protocol for Subagent Approval Gates | Accepted | 2026-11-05 | 60-second host timeout mitigation, artifact approval relay envelopes, root orchestrator gate presentation |
| [[architecture/adr-007-coding-merge-remote-pr-and-sync\|ADR-007]] | Remote PR Creation, Question Relay Waiting Gate, and Post-Merge Synchronization for @coding-merge | Accepted | 2026-11-06 | Remote PR creation, GitHub CLI fallback compare URL, Question Relay waiting gate, post-merge base branch sync & branch deletion |
| [[architecture/adr-008-dual-mode-coding-orchestrator\|ADR-008]] | Dual-Mode Coding Orchestrator with Multi-Hop Relay and Anti-Direct-Coding Guardrails | Accepted | 2026-11-06 | Dual-mode orchestration, multi-hop question & artifact approval relay, anti-direct-coding guardrails, pre-clarified fast-path |
| [[architecture/adr-009-coding-merge-complete-branch-cleanup-and-remote-sync\|ADR-009]] | Complete Branch Cleanup, Base Branch Checkout, and Remote Tracking Prune for @coding-merge | Accepted | 2026-11-08 | Local branch cleanup, remote branch deletion (`git push origin --delete`), remote tracking prune (`git fetch --prune origin`), base branch verification |
| [[architecture/adr-010-coding-review-plan-audit-and-unplanned-changes-gate\|ADR-010]] | Plan-vs-Changes Audit, Non-Blocking Review Artifact, and Unplanned Changes Validation Gate for @coding-review | Accepted | 2026-11-17 | Plan-vs-Changes git audit, `review-<slug>.md` non-blocking artifact, Unplanned Changes Validation Gate via Question Relay, rework routing |
| [[architecture/adr-011-worktree-based-development-lifecycle\|ADR-011]] | Worktree-Based Development Lifecycle (.worktrees/<slug> Isolation) | Accepted | 2026-11-18 | Isolated `.worktrees/<slug>` development, `main`/`master` primary repo invariant, `worktree_path` propagation, `git worktree remove` & `prune` cleanup |
| [[architecture/adr-012-exclusive-code-change-authority\|ADR-012]] | Exclusive Code-Change Authority for @coding-develop Across All Agentic Plugins | Accepted | 2026-11-18 | Exclusive `edit_file` on `@coding-develop`, scoped `write_file`, non-mutating `run_command`, `/project-grooming` manual fallback |
| [[architecture/adr-013-coding-design-plugin-and-penpot-mcp\|ADR-013]] | Coding Design Plugin (@coding-design) with Official PenPot MCP Integration | Accepted | 2026-11-21 | `agentic-design-plugin`, `@coding-design`, PenPot MCP, Dual-Mode Relay, ADR-012 boundary, `@coding` / `@coding-document` / triage integration |
| [[architecture/adr-014-ui-design-stage-and-change-request-loop\|ADR-014]] | UI Design Stage & Change-Request Loop Between Specification and Planning | Accepted | 2026-11-25 | Strict `@coding-design` placement, dual-condition `DesignCheck`, Dual-Mode `design-spec.md` gate, Branch A/B change-request loop, Fast-Path consistency |
| [[architecture/adr-015-minigma-ai-web-app-spartan-ui-and-screen-cleanup\|ADR-015]] | Minigma AI Web App: spartan/ui + Tailwind CSS 4 Migration, Dual-Theme Tokens, and Route Surface Reduction | Accepted | 2026-11-25 | `@angular/material` phase-out, `spartan/ui` + Tailwind CSS 4, Late Sun / Twilight dual-theme tokens, Auth/Onboarding/Chat route reduction, `.worktrees/penpot-ui-alignment` |
| [[architecture/adr-016-obsidian-vault-worktree-and-pr-lifecycle\|ADR-016]] | Obsidian Vault Git Worktree & PR Lifecycle for @coding-document | Accepted | 2026-11-26 | Self-managed `*-obsidian/` `.worktrees/<slug>` on `docs/<slug>`, `defer_pr` multi-phase accumulation, Remote/Local/Non-Git release, Hybrid PR Waiting Gate, Dual-Mode Question Relay |
| [[architecture/adr-017-semantic-laya-triage-and-parallel-choice-noul-decomposition\|ADR-017]] | Semantic Laya Triage & Parallel `choice` + `noul` Decomposition | Accepted | 2026-11-26 | `agentic-prompt-triage-plugin`, semantic `criteria` keys, parallel `choice` + `noul`, `requires_changes` / `is_mixed` gating, `usage` diagnostics, calibrated `confidence` |
| [[architecture/adr-018-design-workflow-integration-and-local-resource-sync\|ADR-018]] | UI Design Resource Lifecycle, Versioning & Local Sync Compliance | Accepted | 2026-11-27 | Mandatory `## Design Resources` in `specification.md`, non-destructive page versioning, `DESIGN.md`/`assets/`/`docs/design/*.penpot` local sync, offline `@coding-review` compliance |
| [[architecture/adr-019-sketch-first-class-support\|ADR-019]] | First-Class Sketch Support in `agentic-design-plugin` & Ecosystem | Accepted | 2026-11-30 | `SKETCH_MCP_URL`, `PENPOT_MCP_URL`, auto-detection, `get_guide` pre-flight, semantic versioning, symbol/library reuse, `docs/design/*.sketch` local sync, offline `@coding-review` |
| [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli\|ADR-020]] | Declarative Multi-Repository Workspace Synchronization via `agentic-cli` | Accepted | 2026-12-20 | Go 1.27 CLI (`agentic`), Cobra, Charmbracelet TUI, two-tier state model (`manifest.json` / `manifest-lock.json`), 5-target compilation matrix, universal `install.sh` |
| [[architecture/adr-021-strict-semver-release-tagging-and-release-naming\|ADR-021]] | Strict SemVer Release Tagging (`X.Y.Z`) and Release Naming (`vX.Y.Z`) for `agentic-cli` | Accepted | 2026-12-20 | Strict SemVer Git tags (`X.Y.Z`, e.g., `1.0.0`), `v`-prefixed GitHub Release naming (`vX.Y.Z`, e.g., `v1.0.0`), installer sanitization & fallback, CI `golangci-lint` `v1.64.6` pin |
| [[architecture/adr-020-agentic-coding-consolidation\|ADR-020]] | Consolidate Coding, Documenting & Grooming Plugins into `agentic-coding` | Accepted | 2026-12-30 | `agentic-coding`, 10-subagent catalog, 5 skills, unified `rules/AGENTS.md`, shared pytest suite, root workspace registration |
