---
title: "Agentic Workspace Architecture Overview"
date: "2026-12-20"
tags:
  - architecture
  - multi-repo
---

# Agentic Workspace Architecture Overview

## Motivation & Principles
The **Agentic** workspace is designed to author, test, and maintain a federation of **Google Antigravity** plugins, web applications, and developer CLI utilities while maintaining an indexed Obsidian knowledge base.

### Key Tenets
1. **Multi-Repo Federation**: Each plugin and project is self-contained with its own Git history, toolchain (`uv`, `npm`, or `go`), tests, and configuration. The parent directory acts as an orchestrator.
2. **Declarative Multi-Agent Orchestration**: Plugins define specialized subagents as markdown files (`agents/*.md`) registered at `SessionStart` and routed at `PreInvocation` via the **Laya Router** System 1 classifier.
3. **Interactive Artifact Gates & Relay Protocols**: Key lifecycle milestones (`specification.md`, `plan.md`, `issue-assessment.md`, `design-spec.md`) use Antigravity's interactive `RequestFeedback=True` approval modals at the root orchestrator level, relayed via standardized protocol envelopes to avoid subagent execution timeouts.
4. **Knowledge Continuity**: Agent interactions, reasoning steps, tool usage, and generated artifacts from both `~/.gemini/antigravity/brain` and `~/.gemini/antigravity-cli/brain` are exported to `agentic-obsidian/sessions/` using structured callouts and frontmatter metadata.
5. **Progressive Disclosure**: Skills and rules adhere strictly to Antigravity guidelines, minimizing context overhead while providing targeted guidance.
6. **Standard Antigravity Packaging**: All plugins comply with native manifest and lifecycle specs (`plugin.json`, `agents/`, `rules/AGENTS.md`, `skills/`, `hooks.json`, `mcp_config.json`).
7. **Declarative Workspace Synchronization**: Multi-repository synchronization and workspace health are managed declaratively via `agentic-cli` (`manifest.json` and `manifest-lock.json`), replacing legacy shell loops.

---

## System Topology & Subagent Federation

```mermaid
flowchart TD
    User(["User Prompt / Task"]) --> Triage["Dynamic Prompt Triage<br/>(agentic-prompt-triage-plugin / Laya Router)"]
    
    subgraph Execution["Agent & Skill Execution Federation"]
        subgraph Subagents["Standardized @coding-* Subagent Federation"]
            Orch["@coding<br/>(Software Development Lifecycle)"]
            Design["@coding-design<br/>(PenPot UI/UX Design & Specs)"]
            Investigate["@coding-investigate<br/>(Issue Diagnosis & RCA)"]
            Monitor["@coding-monitor<br/>(Telemetry & Surveillance)"]
            Research["@coding-research<br/>(Topic & Web Research)"]
            Document["@coding-document<br/>(Knowledge Curator & Vault Specialist)"]
        end
        subgraph Skills["Primary Main-Agent Skills"]
            Grooming["/project-grooming<br/>(Project Grooming & Elicitation)"]
        end
    end

    Triage -->|Project Grooming / Scaffolding| Grooming
    Triage -->|Code Change Request| Orch
    Triage -->|UI/UX Design / PenPot| Design
    Triage -->|Issue / Bug Investigation| Investigate
    Triage -->|Telemetry / Streaming Log| Monitor
    Triage -->|Deep Literature / Web Research| Research
    Triage -->|Documentation / Vault Query| Document

    %% Inter-subagent and skill collaborations
    Grooming -.->|Delegates repository & code scaffolding| Orch
    Grooming -.->|Delegates Obsidian vault initialization| Document
    Orch -.->|"UI Design Stage & Loop (between P2 & P3)"| Design
    Orch -.->|Maintains documentation after each phase| Document
    Design -.->|Optional Standalone handoff| Orch
    Design -.->|Archives design-spec.md & tokens| Document
    Investigate -.->|Handoff remediation| Orch
    Investigate -.->|Archives approved assessment| Document
    Monitor -.->|Pause gate on error| Investigate
    Monitor -.->|Archives telemetry & alerts| Document
    Research -.->|Records research report| Document

    subgraph Vault["agentic-obsidian Vault"]
        DocProjects["projects/"]
        DocFeatures["features/"]
        DocDesigns["designs/"]
        DocArch["architecture/"]
        DocSessions["sessions/"]
        DocGit["git-status.md"]
    end

    Document --> Vault
```

---

## Repository Map

| Repository / Path | Purpose |
| :--- | :--- |
| [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/agentic/AGENTS.md) | Root workspace coordination instructions, cross-plugin interoperability guidelines, Question Relay Protocol, and 7-stage flowchart. |
| [`scripts/sync_sessions.py`](file:///Users/gpfister/Development/Projects/gpfister/agentic/scripts/sync_sessions.py) | Exports Antigravity session transcripts and artifacts into `agentic-obsidian/sessions/`. |
| [`scripts/worktree.py`](file:///Users/gpfister/Development/Projects/gpfister/agentic/scripts/worktree.py) | Manages isolated Git worktrees across root and sub-repositories for parallel sessions. |
| [`agentic-cli/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-cli/) | Go 1.27 CLI workspace synchronization and repository management tool (`agentic`), providing declarative two-tier state reconciliation (`manifest.json` / `manifest-lock.json`), dirty worktree guards, and multi-arch packaging. |
| [`agentic-coding-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-coding-plugin/) | Structured 7-stage software development companion (`@coding`), operating as a Dual-Mode Orchestrator with Multi-Hop Relay, Anti-Direct-Coding Guardrails, clean code reviews, local deployment verification (`@coding-deploy`), and after-each-phase documentation maintenance. |
| [`agentic-design-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-design-plugin/) | Bidirectional PenPot UI/UX design & token extraction companion (`@coding-design`) with official PenPot and Sketch MCP integrations. |
| [`agentic-issue-investigation-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-issue-investigation-plugin/) | Autonomous multi-repo issue investigation plugin (`@coding-investigate`). |
| [`agentic-obsidian/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-obsidian/) | Centralized Obsidian vault for plugin specs, architecture docs, and session logs. |
| [`agentic-project-documenting-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-project-documenting-plugin/) | Centralized Obsidian documentation companion (`@coding-document`). |
| [`agentic-project-grooming-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-project-grooming-plugin/) | Interactive project grooming, Matt Pocock style interrogation across 7 categories, and scaffolding coordinator (`/project-grooming`). |
| [`agentic-prompt-triage-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-prompt-triage-plugin/) | Dynamic Laya Router System 1 prompt triage hook adapting to installed plugins. |
| [`agentic-task-monitoring-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-task-monitoring-plugin/) | Telemetry and stream surveillance companion (`@coding-monitor`). |
| [`agentic-topic-researching-plugin/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/agentic-topic-researching-plugin/) | Deep web and literature research companion (`@coding-research`). |
| [`minigma-ai-web-app/`](file:///Users/gpfister/Development/Projects/gpfister/agentic/minigma-ai-web-app/) | Angular 19 frontend web application for Minigma AI, aligned with the PenPot spartan/ui design system. |

---

## Architectural Decision Records (ADRs)

| ADR ID | Title | Status |
| :--- | :--- | :--- |
| [[architecture/adr-001-standardize-agent-handles\|ADR-001]] | Standardize Subagent Handles, Aliases, and Skill Identifiers to Coding Namespace | Accepted |
| [[architecture/adr-002-agent-display-names-and-plugin-renames\|ADR-002]] | Agent Display Names Standardization & Dual Plugin Repository Rename | Accepted |
| [[architecture/adr-003-project-grooming-plugin\|ADR-003]] | Project Grooming Architecture, Skill-Only Execution, Grilling Protocol, Interactive Approval Gate, and Cross-Plugin Delegation | Accepted |
| [[architecture/adr-004-standardize-plugin-repository-names\|ADR-004]] | Standardize Antigravity Plugin Repository Names to Descriptive Action Grammar | Accepted |
| [[architecture/adr-005-question-relay-protocol\|ADR-005]] | Question Relay Protocol for Subagent User Inquiries | Accepted |
| [[architecture/adr-006-artifact-approval-relay-protocol\|ADR-006]] | Artifact Approval Relay Protocol for Subagent Approval Gates | Accepted |
| [[architecture/adr-007-coding-merge-remote-pr-and-sync\|ADR-007]] | Remote PR Creation, Question Relay Waiting Gate, and Post-Merge Synchronization for @coding-merge | Accepted |
| [[architecture/adr-008-dual-mode-coding-orchestrator\|ADR-008]] | Dual-Mode Coding Orchestrator with Multi-Hop Relay and Anti-Direct-Coding Guardrails | Accepted |
| [[architecture/adr-009-coding-merge-complete-branch-cleanup-and-remote-sync\|ADR-009]] | Complete Branch Cleanup, Base Branch Checkout, and Remote Tracking Prune for @coding-merge | Accepted |
| [[architecture/adr-010-coding-review-plan-audit-and-unplanned-changes-gate\|ADR-010]] | Plan-vs-Changes Audit, Non-Blocking Review Artifact, and Unplanned Changes Validation Gate for @coding-review | Accepted |
| [[architecture/adr-011-worktree-based-development-lifecycle\|ADR-011]] | Worktree-Based Development Lifecycle (.worktrees/<slug> Isolation) | Accepted |
| [[architecture/adr-012-exclusive-code-change-authority\|ADR-012]] | Exclusive Code-Change Authority for @coding-develop Across All Agentic Plugins | Accepted |
| [[architecture/adr-013-coding-design-plugin-and-penpot-mcp\|ADR-013]] | Coding Design Plugin (@coding-design) with Official PenPot MCP Integration | Accepted |
| [[architecture/adr-014-ui-design-stage-and-change-request-loop\|ADR-014]] | UI Design Stage & Change-Request Loop Between Specification and Planning | Accepted |
| [[architecture/adr-015-minigma-ai-web-app-spartan-ui-and-screen-cleanup\|ADR-015]] | Minigma AI Web App: spartan/ui + Tailwind CSS 4 Migration, Dual-Theme Tokens, and Route Surface Reduction | Accepted |
| [[architecture/adr-016-obsidian-vault-worktree-and-pr-lifecycle\|ADR-016]] | Obsidian Vault Git Worktree & PR Lifecycle for @coding-document | Accepted |
| [[architecture/adr-017-semantic-laya-triage-and-parallel-choice-noul-decomposition\|ADR-017]] | Semantic Laya Triage & Parallel `choice` + `noul` Decomposition | Accepted |
| [[architecture/adr-018-design-workflow-integration-and-local-resource-sync\|ADR-018]] | UI Design Resource Lifecycle, Versioning & Local Sync Compliance | Accepted |
| [[architecture/adr-019-sketch-first-class-support\|ADR-019]] | First-Class Sketch Support in `agentic-design-plugin` & Ecosystem | Accepted |
| [[architecture/adr-020-declarative-workspace-synchronization-agentic-cli\|ADR-020]] | Declarative Multi-Repository Workspace Synchronization via `agentic-cli` | Accepted |
