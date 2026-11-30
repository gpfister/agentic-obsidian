---
title: "UI Design Resource Lifecycle, Versioning & Compliance"
date: "2026-11-30"
status: "Merged / Completed"
phase: "Phase 7: Merge & Release Complete"
slug: "design-workflow-integration"
specification_path: "/Users/gpfister/.gemini/antigravity/brain/475d9cd9-9ba8-40aa-bf3c-0b79c1d1cb56/specification.md"
plan_path: "/Users/gpfister/.gemini/antigravity/brain/5ad6c8bc-7024-4816-9d5f-81b572a35645/plan.md"
review_path: "/Users/gpfister/.gemini/antigravity/brain/edaba368-6ae4-419c-b1c1-bd1d1ebfff29/review-design-workflow-integration.md"
adrs:
  - "[[architecture/adr-018-design-workflow-integration-and-local-resource-sync|ADR-018: UI Design Resource Lifecycle, Versioning & Local Sync Compliance]]"
tags:
  - feature
  - agentic-design-plugin
  - agentic-coding-plugin
  - coding-design
  - coding-review
  - design-sync
  - merged
  - completed
affected_plugins:
  - agentic-design-plugin
  - agentic-coding-plugin
branch: "main"
merged_branch: "feature/design-workflow-integration"
pr_urls:
  - "https://github.com/gpfister/agentic-design-plugin/pull/1"
  - "https://github.com/gpfister/agentic-coding-plugin/pull/9"
commits:
  - "agentic-design-plugin@c3973d8"
  - "agentic-coding-plugin@365a620"
aliases:
  - design-workflow-integration
---

# Feature: UI Design Resource Lifecycle, Versioning & Compliance

> [!NOTE] Lifecycle Status: Phase 7 Complete — Merged & Released
> - **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/475d9cd9-9ba8-40aa-bf3c-0b79c1d1cb56/specification.md)
> - **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/5ad6c8bc-7024-4816-9d5f-81b572a35645/plan.md)
> - **QA Review**: [review-design-workflow-integration.md](file:///Users/gpfister/.gemini/antigravity/brain/edaba368-6ae4-419c-b1c1-bd1d1ebfff29/review-design-workflow-integration.md) (**PASS** — `7/7` tests in `agentic-design-plugin`, `31/31` tests in `agentic-coding-plugin`)
> - **Architecture Plan**: [[architecture/design-workflow-integration|Architecture Plan: Design Workflow Integration & Local Resource Sync]]
> - **Decision Record**: [[architecture/adr-018-design-workflow-integration-and-local-resource-sync|ADR-018]]
> - **Merge & Cleanup**:
>   - `agentic-design-plugin`: [PR #1](https://github.com/gpfister/agentic-design-plugin/pull/1) merged `feature/design-workflow-integration` -> `main` at `c3973d8` (implementation commit `887dbb1`); `.worktrees/design-workflow-integration` removed & pruned; branches deleted.
>   - `agentic-coding-plugin`: [PR #9](https://github.com/gpfister/agentic-coding-plugin/pull/9) merged `feature/design-workflow-integration` -> `main` at `365a620` (implementation commit `0b86676`); `.worktrees/design-workflow-integration` removed & pruned; branches deleted.

---

## 1. Summary

Integrates the UI design resource lifecycle (`FR-1` through `FR-5`) across `agentic-design-plugin` and `agentic-coding-plugin` so UI tasks discover/version PenPot resources early, declare local repository sync targets (`DESIGN.md`, `assets/`, `docs/design/<resource>.penpot`) for `@coding-plan` and `@coding-develop`, enforce component reuse, and gate merges in `@coding-review` via an offline design compliance audit.

---

## 2. Requirements & Verification (`FR-1` – `FR-5`)

| Requirement | Scope | Key Agents | Verification |
| :--- | :--- | :--- | :--- |
| **`FR-1`: Early Discovery & `Design Resources`** | Clarify UI design availability early; invoke `@coding-design` during clarify/specify; mandate `## Design Resources` in `specification.md` (PenPot IDs, external links, or `N/A — Non-UI task`). | `@coding`, `@coding-clarify`, `@coding-specify`, `@coding-design` | Verified in `agentic-design-plugin` (`7/7`) & `agentic-coding-plugin` (`31/31`) |
| **`FR-2`: Non-Destructive PenPot Versioning** | Never overwrite or delete prior versioned PenPot pages/screens unless explicitly instructed; increment semantic versioned page/screen names and duplicate before edits. | `@coding-design` | Verified in `agentic-design-plugin` (`7/7`) |
| **`FR-3`: Local Repository Resource Sync** | Declare `DESIGN.md`, `assets/`, `docs/design/<resource>.penpot` in `design-spec.md` (`## Local Repository Resource Sync`), schedule in `plan.md`, write & commit in `.worktrees/<slug>`. | `@coding-design`, `@coding-plan`, `@coding-develop` | Verified in both plugin test suites |
| **`FR-4`: Offline Design Compliance Gate** | `@coding-review` (strictly no MCP tools) audits `git diff`, `DESIGN.md`, `assets/`, `docs/design/<resource>.penpot`; `Design Compliance & Local Resource Sync` section in `review-<slug>.md` blocks merge on UI drift or missing local updates. | `@coding-review` | Verified in `agentic-coding-plugin` (`31/31`) |
| **`FR-5`: Component Reuse & Fallback** | Enforce inspecting/reusing existing PenPot/codebase components across design, plan, develop, and review, with graceful fallback when `agentic-design-plugin` is absent or Figma/external tools are used. | `@coding-design`, `@coding-plan`, `@coding-develop`, `@coding-review`, `@coding` | Verified in both plugin test suites |
