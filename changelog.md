---
title: "Workspace Release Changelog"
date: "2026-12-30"
status: "active"
tags:
  - changelog
  - releases
  - multi-repo
  - agentic-coding
  - agentic-coding-plugin
  - agentic-project-documenting-plugin
  - agentic-project-grooming-plugin
  - consolidation
  - coding-document
  - obsidian-vault
  - defer-pr
  - pull-request
  - agentic-prompt-triage-plugin
  - laya-router
  - system-1
  - semantic-classification
  - minigma-ai-web-app
  - spartan-ui
  - tailwind-v4
  - angular-19
  - agentic-design-plugin
  - coding-design
  - design-sync
  - semantic-versioning
  - change-request-loop
  - sketch
  - penpot
  - mcp
  - github-publication
  - git-worktree
  - anti-direct-coding
  - coding-develop
  - dual-mode
  - multi-hop-relay
  - guardrails
  - coding-orchestrator
  - coding-review
  - plan-audit
  - unplanned-changes
  - question-relay
  - artifact-approval-relay
  - coding-merge
  - branch-cleanup
  - git-prune
  - base-branch-sync
---

# Workspace Release Changelog

Chronological log of cross-repository releases, feature merges, and architectural upgrades across the `agentic` workspace.

---

## [2026-12-30] — `agentic-coding` Consolidation & Workspace Scaffolding (`agentic-coding-consolidation`)

> [!NOTE] Release Summary: `agentic-coding-consolidation` Merged & Released
> - **Architecture Decision**: [[architecture/adr-020-agentic-coding-consolidation|ADR-020: Consolidate Coding, Documenting & Grooming Plugins into agentic-coding]]
> - **Feature Note**: [[features/agentic-coding-consolidation|Feature: agentic-coding Consolidation & Workspace Scaffolding]]
> - **Architecture Note**: [[architecture/agentic-coding-consolidation|Architecture Plan: agentic-coding Consolidation & Workspace Scaffolding]]
> - **Plugin Page**: [[plugins/agentic-coding|Plugin: agentic-coding]]
> - **Verification**: `39/39` automated tests passing in `agentic-coding` (`uv run pytest` in `0.03s`), `make help` exited `0` in `agentic`, QA review **PASS** ([review-agentic-coding-consolidation.md](file:///Users/gpfister/.gemini/antigravity/brain/2684ca24-8985-41da-b613-9fa4e3cd901c/review-agentic-coding-consolidation.md)) with zero unplanned changes.
> - **Branch & Worktree Lifecycle**: [`agentic` PR #6](https://github.com/gpfister/agentic/pull/6) squash-merged into `main` (`6bcbf07`); `.worktrees/agentic-coding-consolidation` removed & pruned in `agentic`; `feature/agentic-coding-consolidation` deleted locally & remotely; [`agentic-coding`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding) initialized locally on `main` (`e3e4aa3`, no remote configured per specification); legacy plugins (`agentic-coding-plugin`, `agentic-project-documenting-plugin`, `agentic-project-grooming-plugin`) remain untouched locally on `main`.

### Overview & Key Capabilities Delivered
Consolidated [`agentic-coding-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin), [`agentic-project-documenting-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-project-documenting-plugin), and [`agentic-project-grooming-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-project-grooming-plugin) into a single standalone Antigravity plugin repository ([`agentic-coding`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding)) and registered it in the root [`agentic`](file:///Users/gpfister/Development/Projects/gpfister/agentic) workspace (`FR-1` through `FR-8`):
- **Standalone Repository & Packaging (`FR-1`, `FR-2`)**:
  - Initialized `agentic-coding` on `main` (`e3e4aa3`) with `plugin.json` (`agentic-coding`, `0.1.0`, `MIT`), `pyproject.toml`, `LICENSE`, `.gitignore`, and executable `scripts/post_install.sh`.
- **Unified 10-Subagent & 5-Skill Catalog (`FR-3`, `FR-4`)**:
  - Merged `@coding`, `@coding-clarify`, `@coding-specify`, `@coding-plan`, `@coding-develop`, `@coding-deploy`, `@coding-review`, `@coding-merge`, `@coding-document`, and `@coding-groom` alongside `clean-code-reviewer`, `coding-orchestrator`, `system`, `coding-document`, and `project-grooming`.
- **Consolidated Rules, Docs & Shared Test Harness (`FR-5`, `FR-6`, `FR-7`)**:
  - Unified `rules/AGENTS.md`, `README.md`, `CONTRIBUTING.md`, and `tests/` (`test_plugin.py`, `test_document.py`, `test_groom.py`, and shared `tests/helpers.py`) with **39/39 tests passing**.
- **Root Workspace Registration (`FR-8`)**:
  - Registered `agentic-coding` in root `agentic/Makefile`, `.gitignore`, `AGENTS.md`, and `README.md` via [PR #6](https://github.com/gpfister/agentic/pull/6) (`6bcbf07`), preserving all three legacy plugin repositories locally untouched.

### Merged Repositories & Release Commits
- [`agentic` (root)](file:///Users/gpfister/Development/Projects/gpfister/agentic): [PR #6](https://github.com/gpfister/agentic/pull/6) squash-merged into `main` at `6bcbf07` — `chore(workspace): register consolidated agentic-coding repository (#6)`.
- [`agentic-coding`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding): Initialized locally on `main` at `e3e4aa3` — `feat: initialize consolidated agentic-coding plugin` (**39/39 tests passed**).

---

## [2026-11-30] — First-Class Sketch Support in `agentic-design-plugin` & Ecosystem (`sketch-first-class-support`)

> [!NOTE] Release Summary: `sketch-first-class-support` Merged & Released across 4 Repositories
> - **Architecture Decision**: [[architecture/adr-019-sketch-first-class-support|ADR-019: First-Class Sketch Support in agentic-design-plugin & Ecosystem]]
> - **Feature Note**: [[features/sketch-first-class-support|Feature: First-Class Sketch Support in agentic-design-plugin & Ecosystem]]
> - **Architecture Note**: [[architecture/sketch-first-class-support|Architecture Plan: First-Class Sketch Support]]
> - **Verification**: `7/7` automated tests passing in `agentic-design-plugin` (`uv run pytest` in `0.02s`), `32/32` automated tests passing in `agentic-coding-plugin` (`uv run pytest` in `0.03s`), `15/15` automated tests passing in `agentic-project-documenting-plugin` (`uv run pytest` in `0.03s`), `5/5` root `AGENTS.md`/`README.md` parity matches, QA review **PASS** ([review-sketch-first-class-support.md](file:///Users/gpfister/.gemini/antigravity/brain/8232ec0a-eae5-47c8-a811-306d384fa62a/review-sketch-first-class-support.md)) with zero unplanned changes.
> - **Branch & Worktree Lifecycle**: Merged via GitHub [`agentic-design-plugin` PR #2](https://github.com/gpfister/agentic-design-plugin/pull/2) (`2da82bd`), [`agentic-coding-plugin` PR #10](https://github.com/gpfister/agentic-coding-plugin/pull/10) (`b6398b5`), [`agentic-project-documenting-plugin` PR #4](https://github.com/gpfister/agentic-project-documenting-plugin/pull/4) (`4956d89`), and [`agentic` PR #5](https://github.com/gpfister/agentic/pull/5) (`101efbc`) into `main`; `.worktrees/sketch-first-class-support` removed & pruned across all 4 repositories; `feature/sketch-first-class-support` deleted locally & remotely; primary repositories clean on `main`.

### Overview & Key Capabilities Delivered
Elevated **Sketch** (`${SKETCH_MCP_URL:-http://localhost:31126/mcp}`) to a first-class MCP-backed UI/UX design backend alongside **PenPot** (`${PENPOT_MCP_URL:-http://localhost:4401/mcp}`) across [`agentic-design-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin), [`agentic-coding-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin), [`agentic-project-documenting-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-project-documenting-plugin), and root [`agentic`](file:///Users/gpfister/Development/Projects/gpfister/agentic):
- **Dual First-Class Backends & External/Local Fallback (`FR-1`, `FR-2`)**:
  - Auto-detects target design backend from `docs/design/*.sketch`, `docs/design/*.penpot`, `DESIGN.md`, `specification.md` `## Design Resources`, and prompt context, asking strictly one question at a time via Dual-Mode Question Relay when both or neither are indicated.
- **Sketch MCP Configuration & Fail-Fast Connectivity (`FR-3`, `FR-4`)**:
  - Documents `sketch` (`SKETCH_MCP_URL`) alongside `penpot` (`PENPOT_MCP_URL`) in external `mcp_config.json`, enforces `get_guide` pre-flight before `run_code`, non-destructive semantic versioning on Sketch pages/artboards, and Library/Symbol/Swatch/Shared Style reuse.
- **Local Repository Resource Sync & Offline Compliance (`FR-5`, `FR-6`)**:
  - Mirrors `.penpot` local sync for `DESIGN.md`, `assets/`, and `docs/design/<resource>.sketch` across `design-spec.md`, `specification.md`, `plan.md`, `@coding-develop` (with user-assisted Sketch Cloud/unsaved fallback), offline MCP-free `@coding-review`, and `@coding-document` design archival (`designs/`), backed by offline `uv run pytest` contract tests.

### Merged Repositories & Release Commits
- [`agentic-design-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin): [PR #2](https://github.com/gpfister/agentic-design-plugin/pull/2) merged into `main` at `2da82bd` — `feat(design): add first-class Sketch MCP support alongside PenPot (#2)` (**7/7 tests passed**).
- [`agentic-coding-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin): [PR #10](https://github.com/gpfister/agentic-coding-plugin/pull/10) merged into `main` at `b6398b5` — `feat: add first-class Sketch support alongside PenPot across coding lifecycle (#10)` (**32/32 tests passed**).
- [`agentic-project-documenting-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-project-documenting-plugin): [PR #4](https://github.com/gpfister/agentic-project-documenting-plugin/pull/4) merged into `main` at `4956d89` — `feat(document): support Sketch alongside PenPot in design archival (#4)` (**15/15 tests passed**).
- [`agentic` (root)](file:///Users/gpfister/Development/Projects/gpfister/agentic): [PR #5](https://github.com/gpfister/agentic/pull/5) merged into `main` at `101efbc` — `docs(workspace): document first-class Sketch support alongside PenPot (#5)` (**5/5 paired matches**).

---

## [2026-11-30] — UI Design Resource Lifecycle, Versioning & Compliance (`design-workflow-integration`)

> [!NOTE] Release Summary: `design-workflow-integration` Merged & Released across 2 Repositories
> - **Architecture Decision**: [[architecture/adr-018-design-workflow-integration-and-local-resource-sync|ADR-018: UI Design Resource Lifecycle, Versioning & Local Sync Compliance]]
> - **Feature Note**: [[features/design-workflow-integration|Feature: UI Design Resource Lifecycle, Versioning & Compliance]]
> - **Architecture Note**: [[architecture/design-workflow-integration|Architecture Plan: Design Workflow Integration & Local Resource Sync]]
> - **Verification**: `7/7` automated tests passing in `agentic-design-plugin` (`uv run pytest -v` in `0.02s`), `31/31` automated tests passing in `agentic-coding-plugin` (`uv run pytest -v` in `0.03s`), QA review **PASS** (`review-design-workflow-integration.md`) with zero unplanned changes.
> - **Branch & Worktree Lifecycle**: Merged via GitHub [`agentic-design-plugin` PR #1](https://github.com/gpfister/agentic-design-plugin/pull/1) (`c3973d8`) and [`agentic-coding-plugin` PR #9](https://github.com/gpfister/agentic-coding-plugin/pull/9) (`365a620`) into `main`; `.worktrees/design-workflow-integration` removed & pruned in both repositories; `feature/design-workflow-integration` deleted locally & remotely; primary repositories clean on `main`.

### Overview & Key Capabilities Delivered
Integrated the end-to-end UI design resource lifecycle (`FR-1` through `FR-5`) across [`agentic-design-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin) and [`agentic-coding-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin):
- **Early Design Discovery & `## Design Resources` (`FR-1`)**:
  - Updated `@coding-clarify`, `@coding-specify`, `@coding`, and `@coding-design` to support early PenPot resource discovery/creation for UI tasks and mandate a `## Design Resources` section in `specification.md` (PenPot file/page/versioned screen IDs, external links, or `N/A — Non-UI task`).
- **Non-Destructive Semantic Versioning on PenPot Pages & Screens (`FR-2`)**:
  - Enforced semantic versioned page/screen naming and duplication prior to edits in `agentic-design-plugin` (`rules/AGENTS.md`, `agents/coding-design/agent.md`, `skills/coding-design/SKILL.md`).
- **Local Repository Resource Sync (`FR-3`)**:
  - `@coding-design` remains strictly read-only on workspace files and specifies `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot` sync targets in `design-spec.md` (`## Local Repository Resource Sync`), scheduled by `@coding-plan` and written/committed inside `.worktrees/<slug>` by `@coding-develop`.
- **Offline `@coding-review` Design Compliance Gate (`FR-4`)**:
  - `@coding-review` operates strictly without MCP tools (`enable_mcp_tools` absent in frontmatter, `False` in `agents/agent.md`), auditing `git diff`, `DESIGN.md`, `assets/`, and `docs/design/<resource>.penpot`, and requiring `Design Compliance & Local Resource Sync` in `review-<slug>.md` to block merge on UI drift or missing local updates.
- **Cross-Stage Component Reuse & Fallback (`FR-5`)**:
  - Enforced component reuse auditing (`## Component Reuse Audit` in `design-spec.md`) across design, plan, develop, and review, with graceful fallback when `agentic-design-plugin` is absent or Figma/external tools are used.

### Merged Repositories & Release Commits
- [`agentic-design-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin): [PR #1](https://github.com/gpfister/agentic-design-plugin/pull/1) merged into `main` at `c3973d8` (`887dbb1`) — `feat(design): integrate early discovery, semantic versioning, component reuse, and local resource sync (#1)` (**7/7 tests passed**).
- [`agentic-coding-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin): [PR #9](https://github.com/gpfister/agentic-coding-plugin/pull/9) merged into `main` at `365a620` (`0b86676`) — `feat: integrate early UI design discovery, local resource sync, component reuse, and offline review compliance (#9)` (**31/31 tests passed**).

---

## [2026-11-26] — `agentic-design-plugin`: Remove Bundled `mcp_config.json` & Publish to GitHub

> [!NOTE] Release Summary: `remove-mcp-config-and-publish` Merged & Published (`agentic-design-plugin`)
> - **Feature Note**: [[features/remove-mcp-config-and-publish|agentic-design-plugin GitHub Remote Setup & Working Tree Finalization]]
> - **Architecture Note**: [[architecture/remove-mcp-config-and-publish|Architecture & Implementation Plan: agentic-design-plugin Cleanup & GitHub Publication]]
> - **Plugin Spec**: [[plugins/agentic-design-plugin|agentic-design-plugin]]
> - **Related ADR**: [[architecture/adr-013-coding-design-plugin-and-penpot-mcp|ADR-013: Coding Design Plugin (@coding-design) with Official PenPot MCP Integration]]
> - **Verification**: `7/7` automated tests passing in `agentic-design-plugin` (`uv run pytest -v` in `0.02s`), QA review **PASS** with zero unplanned changes.
> - **GitHub & Branch Lifecycle**: `task/remove-mcp-config-and-publish` (`3fa6b0f`) fast-forward merged into `main`; `.worktrees/remove-mcp-config-and-publish` removed & pruned; local branch deleted; [`https://github.com/gpfister/agentic-design-plugin`](https://github.com/gpfister/agentic-design-plugin) created (`PUBLIC`, mirrored settings from `gpfister/agentic-coding-plugin`); `origin` configured as `git@github.com:gpfister/agentic-design-plugin.git` and `main` pushed.

### Overview & Key Capabilities Delivered
Finalized the [`agentic-design-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin) working tree and published the repository to GitHub:
- **Externalized PenPot MCP Configuration**:
  - Removed bundled `mcp_config.json` (`git rm -f mcp_config.json`).
  - Updated [`README.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/README.md) (`## PenPot MCP Configuration`) to document host Antigravity MCP registration, `PENPOT_MCP_URL` (`http://localhost:4401/mcp`), and the stdio (`npx`) alternative.
  - Replaced `test_mcp_config_valid_and_portable` with `test_mcp_config_not_bundled` in [`tests/test_plugin.py`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/tests/test_plugin.py) (`7/7` passing).
- **GitHub Publication & Mirrored Repository Settings**:
  - Created [`gpfister/agentic-design-plugin`](https://github.com/gpfister/agentic-design-plugin) (`PUBLIC`) with description from [`plugin.json`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/plugin.json) and settings mirrored from `gpfister/agentic-coding-plugin` (`allow_squash_merge=true`, `allow_merge_commit=false`, `allow_rebase_merge=false`, `allow_auto_merge=true`, `delete_branch_on_merge=true`, `allow_update_branch=true`, `has_issues/projects/wiki/discussions=false`).
  - Configured `origin` (`git@github.com:gpfister/agentic-design-plugin.git`) and pushed `main` (`3fa6b0f`) with upstream tracking.

### Merged Repositories & Release Commits
- [`agentic-design-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin): Fast-forward merged into `main` and pushed to `origin/main` at `3fa6b0f` — `chore: remove bundled mcp_config.json and update README and tests` (**7/7 tests passed**).

---

## [2026-11-26] — Obsidian Vault Git Worktree & PR Lifecycle (`@coding-document`)

> [!NOTE] Release Summary: `obsidian-worktree-pr-lifecycle` Merged & Released across 2 Repositories
> - **Architecture Decision**: [[architecture/adr-016-obsidian-vault-worktree-and-pr-lifecycle|ADR-016: Obsidian Vault Git Worktree & PR Lifecycle]]
> - **Feature Note**: [[features/obsidian-worktree-pr-lifecycle|Obsidian Vault Git Worktree & PR Lifecycle (@coding-document)]]
> - **Architecture Note**: [[architecture/obsidian-worktree-pr-lifecycle|Obsidian Vault Git Worktree & PR Lifecycle Architecture Plan]]
> - **Verification**: `15/15` automated tests passing in `agentic-project-documenting-plugin` (`uv run pytest -v`), `28/28` automated tests passing in `agentic-coding-plugin` (`uv run pytest -v`), QA review **PASS** with zero unplanned changes.
> - **Branch & Worktree Lifecycle**: Merged via GitHub [PR #3](https://github.com/gpfister/agentic-project-documenting-plugin/pull/3) (`bb6ce00`) and [PR #8](https://github.com/gpfister/agentic-coding-plugin/pull/8) (`b843fbe`) into `main`; `.worktrees/obsidian-worktree-pr-lifecycle` removed & pruned in both repositories; `feature/obsidian-worktree-pr-lifecycle` deleted locally & remotely; primary repositories clean on `main`.

### Overview & Key Capabilities Delivered
Enabled `@coding-document` to self-manage the complete `*-obsidian/` Git worktree, branch (`docs/<slug>`), incremental commit, push, PR creation, Hybrid PR Waiting Gate, base sync, and cleanup lifecycle, coordinated by `@coding` via `defer_pr`:
- **Self-Managed `*-obsidian/` Worktree Isolation**:
  - Primary `<vault_root>` remains on `<base>` (`main`/`master`); all documentation edits target `<vault_root>/.worktrees/<slug>` on `docs/<slug>`.
  - `@coding-merge` remains scoped exclusively to code repositories.
- **Multi-Phase `defer_pr` Accumulation (`@coding`)**:
  - `@coding` passes consistent `slug=<slug>` and `defer_pr=true` on Post-Plan and Pre-Merge hooks (incremental commits without push/PR/cleanup) and `defer_pr=false` on Post-Merge (final status/changelog commit + Release & Cleanup).
  - Single-shot callers (`@coding-design`, `@coding-investigate`, `@coding-research`, `@coding-monitor`, direct invocations) default to `defer_pr=false`.
- **Release & Cleanup Strategies & Dual-Mode Question Relay**:
  - Supports Remote Release (`git push`, `gh pr create` / compare URL fallback, non-blocking Hybrid PR Waiting Gate, Post-Merge Base Sync & Cleanup), Local-Only Release, and Non-Git Fallback.
  - `@coding-document` uses `[QUESTION_RELAY_REQUEST]` / `[QUESTION_RELAY_RESPONSE]` in Subagent Mode (`caller_id` present) and `ask_question` directly in Standalone Mode.

### Merged Repositories & Release Commits
- [`agentic-project-documenting-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-project-documenting-plugin): [PR #3](https://github.com/gpfister/agentic-project-documenting-plugin/pull/3) merged into `main` at `bb6ce00` — `feat(document): add Obsidian git worktree, defer_pr, PR lifecycle, and Question Relay (#3)` (**15/15 tests passed**).
- [`agentic-coding-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin): [PR #8](https://github.com/gpfister/agentic-coding-plugin/pull/8) merged into `main` at `b843fbe` — `feat: coordinate @coding-document worktree defer_pr lifecycle and question relay (#8)` (**28/28 tests passed**).

---

## [2026-11-26] — `agentic-prompt-triage-plugin`: Semantic Laya Triage & Parallel `choice` + `noul` Decomposition (PR #2)

> [!NOTE] Release Summary: `agentic-prompt-triage-plugin` Semantic Laya Triage Merged & Released
> - **Architecture Decision**: [[architecture/adr-017-semantic-laya-triage-and-parallel-choice-noul-decomposition|ADR-017: Semantic Laya Triage & Parallel choice + noul Decomposition]]
> - **Feature Note**: [[features/semantic-laya-triage|Feature: Semantic Laya Triage & Parallel choice + noul Decomposition]]
> - **Architecture Note**: [[architecture/semantic-laya-triage|Semantic Laya Triage & Parallel choice + noul Decomposition Architecture Plan]]
> - **Plugin Spec**: [[plugins/agentic-prompt-triage-plugin|agentic-prompt-triage-plugin]]
> - **Verification**: `101/101` automated tests passing (`uv run pytest -v` in `3.96s`: `12` plugin tests, `89` prompt triage tests), CLI smoke test exited `0` (`{"injectSteps": []}`), empirical Laya evaluation (`scripts/eval_laya_triage.py`) selected `default` (`Router(preload=False)`) over `typed-decisions`, QA review **PASS** with zero unplanned changes.
> - **Branch & Worktree Lifecycle**: Merged via GitHub [PR #2](https://github.com/gpfister/agentic-prompt-triage-plugin/pull/2) (`feature/semantic-laya-triage` -> `main` at [`ff5a3ae`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-prompt-triage-plugin)); worktree `.worktrees/semantic-laya-triage` removed and pruned; `feature/semantic-laya-triage` deleted locally and remotely; primary repo clean on `main` (`ff5a3ae`).

### Overview & Key Capabilities Delivered
Refactored [`hooks/prompt_triage.py`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-prompt-triage-plugin/hooks/prompt_triage.py) in [`agentic-prompt-triage-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-prompt-triage-plugin) to improve Laya Router System 1 zero-shot classification accuracy, calibration, and observability in a single forward pass:
- **Semantic `criteria` Keys & Action-Oriented Descriptions**:
  - Replaced opaque `response 1`..`response 9` keys in `build_dynamic_triage_spec` with semantic keys (`inquiry`, `coding`, `monitoring`, `investigation`, `research`, `documentation`, `grooming`, `design`) and removed `mixed` from `choice` criteria while preserving `response_to_intent["mixed"]` and `response_to_directive["mixed"]`.
- **Single-Pass Parallel `choice` + `noul` Decomposition**:
  - Evaluates `"about"` (`choice`), `"requires_changes"` (`noul`), and `"is_mixed"` (`noul`) in one `self._router.predict({"prompt": text}, questions)` call.
  - Gates mutating agents (`MUTATING_AGENTS = frozenset({"coding", "documentation", "grooming", "design"})`) against `requires_changes == "no"` and `inquiry` against `requires_changes == "yes"`, while exempting `NON_MUTATING_AGENTS` (`monitoring`, `investigation`, `research`).
- **Anchored Instructions, `usage` Diagnostics & Calibrated Confidence**:
  - Set `TRIAGE_QUESTION = "Which single agent or action should handle `prompt`?"` and anchored `noul` questions to `` `prompt` ``.
  - Added `_inspect_usage` to warn on `truncated` / `truncated_questions` and `options` collisions, and preferred calibrated `ans.get("confidence")`.
  - Benchmarked `default` (`Router(preload=False)`) vs `typed-decisions` via [`scripts/eval_laya_triage.py`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-prompt-triage-plugin/scripts/eval_laya_triage.py), confirming `default` as the superior router configuration.

### Merged Repositories & Release Commits
- [`agentic-prompt-triage-plugin`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-prompt-triage-plugin): [PR #2](https://github.com/gpfister/agentic-prompt-triage-plugin/pull/2) merged into `main` at `ff5a3ae` — `feat: semantic Laya triage with parallel choice + noul decomposition (#2)`.

---

## [2026-11-25] — `minigma-ai-web-app`: UI Alignment (`spartan/ui` + Tailwind CSS 4) & Screen Cleanup (PR #4)

> [!NOTE] Release Summary: `minigma-ai-web-app` UI Alignment & Screen Cleanup Merged & Released
> - **Architecture Decision**: [[architecture/adr-015-minigma-ai-web-app-spartan-ui-and-screen-cleanup|ADR-015: Minigma AI Web App: spartan/ui + Tailwind CSS 4 Migration, Dual-Theme Tokens, and Route Surface Reduction]]
> - **Feature Note**: [[features/minigma-ai-web-app-ui-alignment|Minigma AI Web App — UI Alignment & Screen Cleanup]]
> - **Architecture Note**: [[architecture/minigma-ai-web-app-ui-alignment|Architecture Plan — Minigma AI Web App UI Alignment & Screen Cleanup]]
> - **Design Spec**: [[designs/minigma-ai-web-app-ui-alignment|Design Spec — Minigma AI Web App UI Alignment & Screen Cleanup]]
> - **Project Note**: [[projects/minigma-ai-web-app|Minigma AI Web App (`minigma-ai-web-app`)]]
> - **Verification**: `npx tsc --noEmit` (0 errors), `npm run build` (`481.49 kB` initial), and active local Kubernetes deployment at `http://app.localhost:8080/` (`minigma-ai-web-app:94f1f67-1795625897` in namespace `minigma-ai-web-app`).
> - **Branch & Worktree Lifecycle**: Squash-merged via GitHub [PR #4](https://github.com/gpfister/minigma-ai-web-app/pull/4) (`feature/penpot-ui-alignment` -> `main` at [`49360d2`](file:///Users/gpfister/Development/Projects/gpfister/minigma-ai/minigma-ai-web-app)); worktree `.worktrees/penpot-ui-alignment` removed and pruned; local and remote `feature/penpot-ui-alignment` deleted; primary repo clean on `main` (`49360d2`).

### Overview & Key Capabilities Delivered
Aligned [`minigma-ai-web-app`](file:///Users/gpfister/Development/Projects/gpfister/minigma-ai/minigma-ai-web-app) (Angular `^19.0.0`) with the approved **spartan/ui + Tailwind CSS 4** PenPot design system (`42288968-6e5e-808d-8008-fab5dcc739f5`):
- **Tailwind CSS 4 & `spartan/ui` Migration**:
  - Phased out `@angular/material`, `--mat-sys-*`, and Google Material Icons across `AppComponent`, `LoginComponent`, `CallbackComponent`, `OnboardingComponent`, `ChatComponent`, `src/styles.scss`, and `src/index.html`.
  - Adopted `@spartan-ng/brain`, local Hlm primitives (`src/app/shared/ui/`), and Tailwind CSS 4 (`.postcssrc.json`).
- **Dual-Theme Token System & Brand Assets**:
  - Configured **Late Sun Engineering (Light)** and **Twilight Engineering (Dark, `html[data-theme="dark"]`)** CSS custom properties (`--color-*`, `--font-mono`, `--font-sans`, `--space-*`, `--radius-*`) in `src/styles.scss`.
  - Added `logo-light.svg`, `logo-dark.svg`, and `prefers-color-scheme` favicons with `"output": "assets"` in `angular.json`.
- **Route Surface Reduction & Screen Alignment**:
  - Restricted `src/app/app.routes.ts` strictly to **Auth** (`auth/login`, `auth/callback`), **Onboarding** (`onboarding`), and **Chat** (`chat`), deleting `spec`, `code`, `ops`, `sandbox`, `user/account`, `admin/users`, and `adminGuard`.
  - Added `OrgService.selectOrganisation(id: string)` for the `spartan-navbar` Organisation Switcher on `/chat`, and aligned `CallbackComponent` to `HlmCardDirective` / `HlmButtonDirective` redirecting to `/chat`.

### Merged Repositories & Release Commits
- [`minigma-ai-web-app`](file:///Users/gpfister/Development/Projects/gpfister/minigma-ai/minigma-ai-web-app): [PR #4](https://github.com/gpfister/minigma-ai-web-app/pull/4) squash-merged into `main` at `49360d2` — `feat(ui): align web app with PenPot spartan/ui + Tailwind CSS 4 design (#4)`.
