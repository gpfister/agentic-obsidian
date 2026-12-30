---
adr_id: "020"
title: "Consolidate Coding, Documenting & Grooming Plugins into agentic-coding"
status: "accepted"
date: "2026-12-30"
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
---

# ADR-020: Consolidate Coding, Documenting & Grooming Plugins into `agentic-coding`

> [!NOTE] Canonical Record
> Full ADR maintained at [[architecture/adr-020-agentic-coding-consolidation|architecture/adr-020-agentic-coding-consolidation]].

- **Status**: Accepted (Pre-Merge Hook, `slug=agentic-coding-consolidation`) — `agentic-coding` initialized on `main` (`e3e4aa3`, 39/39 pytest passed) with no remote configured; `agentic` root workspace integration staged in `.worktrees/agentic-coding-consolidation` (`cfc9ab2`) and QA review passed.
- **Decision**: Consolidate `agentic-coding-plugin`, `agentic-project-documenting-plugin`, and `agentic-project-grooming-plugin` into a single standalone Antigravity plugin repository (`agentic-coding/`) bundling 10 subagents, 5 skills, unified `rules/AGENTS.md`, and a shared pytest suite while keeping legacy plugin directories untouched locally.
