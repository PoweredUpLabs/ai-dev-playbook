# Step-by-Step Playbook Walkthrough Guide

While [`README.md`](./README.md) delivers a high-level overview and a copy-paste AI onboarding prompt, this guide provides a chronological walkthrough of every directory and file in the AI Development Playbook. Use this operational reference to understand the exact purpose of each artifact, identify the right moment to apply it, and recognize optional modules you can bypass.

## Overview: Structural Organization

The Playbook is partitioned into four distinct logical partitions designed to transition projects cleanly from initial workstation prep to production operations:

| Partition | Scope | Focus Area |
| :--- | :--- | :--- |
| [`00-*.md`](./00-index-and-philosophy.md) | Start Here | Foundations, system philosophies, [Playbook Index](./00-index-and-philosophy.md), this walkthrough guide, and the [Plain-English Tech & AI Glossary](./00-tech-and-ai-glossary.md) for first-time builders. |
| [`01-global-setup/`](./01-global-setup/01-global-rules.md) | Global Setup | Workstation configuration, account guardrails, Kanban practices, and quota telemetry. |
| [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md) | Per-Project Templates | [Creating a Project Spec (`SPEC.md`)](./02-project-templates/00-creating-a-project-spec.md), repository control files (`AGENTS.md`, `TASKS.md`, `HANDOFF.md`), stack selectors, and QA gates. |
| [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | Workflows & Automation | Multi-harness routing engines, chained micro-tasks with 5-hour quota-reset resume timers, and Figma translation pipelines. |

## Phase 1: One-Time Machine & Account Setup

Complete these initial steps once per workstation or developer environment. Configurations established here persist globally across all downstream code repositories.

### Step 1: Set Up GitHub & Project Tracking

* **Reference Document:** [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md)
* **Configuration Target:** Account-level VCS & Tracking
* **Implementation Checklist:**
  * Review Git foundational definitions: `main`, topic branches, micro-commits, pull requests, and atomic issues.
  * Initialize your source repository with `main` as the default branch.
  * Launch a GitHub Projects Kanban workspace using default status transitions (`Backlog`, `Ready`, `In Progress`, `Done`), or establish connectivity with your external tracking platform (Linear, Jira, ClickUp, Monday.com, Asana, Plane, or Anytype).

### Step 2: Install Ultra-Light Global AI Rules

* **Reference Document:** [Global Rules (Antigravity, Cursor & Claude Code)](./01-global-setup/01-global-rules.md)
* **Configuration Target:** Client Global Rule Settings
* **Implementation Checklist:**
  * Copy the unified 8-line engineering instruction block into your editor's global preferences:
    * Antigravity: *Global Instructions*
    * Cursor: *User Settings → Rules for AI*
    * Claude CLI: `~/.claude/CLAUDE.md`
    * Codex: `~/.codex/AGENTS.md`
  * Deactivate unneeded Model Context Protocol (MCP) servers, native tools, and background skills to eliminate token prefill tax on basic prompts.

### Step 3: Implement Centralized Quota Telemetry

* **Reference Document:** [Quota Optimization & Usage Monitors](./01-global-setup/03-quota-and-monitors.md)
* **Configuration Target:** OS Status Bar / System Tray
* **Implementation Checklist:**
  * Toggle the active context consumption meter inside your primary IDE workspace.
  * Install `ai-usagebar` (Rust native utility for Linux/Windows environments) or a system tray alternative (SGB Limit, Agent Island, AiUsageTray, or `quota-usage-monitor`).
  * Verify token thresholds and rate-limit counters across all API subscriptions within a single unified view.

### Step 4: Establish Version Control & Pipeline Guardrails

* **Reference Document:** [GitHub & Reusable CI Standards](./01-global-setup/02-github-and-ci.md)
* **Configuration Target:** Repository Branch Protection Rules
* **Implementation Checklist:**
  * Verify `main` is designated as the default protected branch.
  * Enable rules preventing unexpected branch deletion and force-pushes, ensuring owner override controls remain available.
  * Restrict secrets to `.env.local` files and platform vault managers. Never check authentication credentials into source control.
  * Review reusable CI action definitions to prevent execution loop overhead.

## Phase 2: Spin Up a New Project

Execute this phase every time you scaffold a new repository, functional module, or independent application build.

### Step 0: Idea → 1-Page MVP Spec (`SPEC.md`)

* **Reference Document:** [Creating a Project Spec (`SPEC.md`) Guide](./02-project-templates/00-creating-a-project-spec.md)
* **Reference Artifact:** `SPEC.md` (Repository Root)
* **Configuration Target:** Core Product Scope & Non-Goals
* **Implementation Checklist:**
  * Cut your product concept down into a concise 1-page specification before prompting AI engines or scaffolding code.
  * Document three mandatory sections in `SPEC.md`: **Core Goal** (single-sentence problem statement), **3–5 Must-Have MVP Features** (strict functional boundary), and **Explicit Non-Goals** (distractions and features deliberately deferred).
  * Keep the spec locked as an immutable boundary prior to running automated task slicers under `docs/tasks/`.

### Step 5: Select Your Project Tech Stack

* **Reference Document:** [Base Tech Stacks by Use Case & Language](./02-project-templates/04-base-tech-stacks.md)
* **Configuration Target:** Architecture Specification
* **Implementation Checklist:**
  * Define core system constraints by matching project requirements against the catalog:
    * Categorization: Web, Native Mobile, Desktop Client, Distributed APIs/AI, Containerized Infrastructure, or Real-time 3D/Games.
    * Language Core: TypeScript, Python, Rust, C++, Go, or Dart.
  * Lock down the four structural layers: Presentation Layer (Frontend), Engine/API Layer (Backend), Persistence Layer (Database), and Ingestion/RPC Connectors.

### Step 5.5: Scaffold Architecture & Frontend/Backend Boundaries

* **Reference Document:** [App Architecture, Scaffolding & Frontend-Backend Boundaries](./02-project-templates/06-architecture-and-scaffolding.md)
* **Configuration Target:** Component Hierarchy & Modular Boundaries
* **Implementation Checklist:**
  * Decouple core business workflows and data models cleanly into a headless backend layer before binding UI presentation.
  * Map visual wireframes systematically down the component hierarchy: **Shell → Frames → Pages → Components**.
  * Scaffold and test a single end-to-end vertical slice across all layers prior to horizontal expansion.

### Step 6: Deploy the Repository Starter Kit

* **Reference Document:** [Starter Repo Kit (AGENTS, TASKS, HANDOFF, Ignore)](./02-project-templates/01-starter-repo-kit.md)
* **Configuration Target:** Repository Root
* **Implementation Checklist:**
  * **`AGENTS.md`**: Restrict strictly to 30–40 lines. Detail operational stack commands, run/build instructions, and immovable architectural constraints.
  * **`TASKS.md`**: Build the execution registry with explicit column definitions: `Task ID`, `Allowed Files`, `Target Model`, and `Exit Verification Command`.
  * **`HANDOFF.md`**: Initialize a lightweight operational session scratchpad capped at 15 lines of rolling context.
  * **`.antigravityignore` / `.cursorignore`**: Exclude generated assets, caches, dependencies (`node_modules/`, `dist/`, `target/`), and raw specification documents from agent context ingestion.
  * **`docs/tasks/X.Y.md`**: Decompose project specs into discrete task briefs not exceeding 50 lines per file.

### Step 7: Enforce QA Gates and Module Standards

* **Reference Document:** [Decision Queue, ADR & Multi-Stack QA Templates](./02-project-templates/03-decisions-adr-and-qa.md) & [Base Dewey Code System & Versioning](./02-project-templates/02-dewey-codes-and-versioning.md)
* **Configuration Target:** Testing Scripts & Directory Layouts
* **Mandatory Quality Gates:**
  * Extract the single verification routine corresponding to your runtime environment from the Multi-Stack QA Matrix (e.g., `vitest` / Playwright for TypeScript, `cargo test` for Rust, `pytest` for Python, `go test` for Go).
  * Embed the validation command directly into the base instructions in `AGENTS.md`.
* **Optional Architectural Additions (Apply as Needed):**
  * Enterprise / Multi-Module Monorepos: Implement Dewey Decimal structural identifiers (`LLL.MMM.CCC.III.PPP`) and dual-track release versioning (SemVer paired with `vYY.MM.DDbX`).
  * High-Governance Systems: Instantiate `docs/DECISIONS_QUEUE.md` and `docs/adr/` logs to record architectural decisions.
  * Rapid Prototypes: Skip Dewey classifications and formal ADR registries to preserve context space and velocity.

### Step 7.5: Design Your SDK as Customer #0

* **Reference Document:** [SDK-First Development & External Dev Guide](./02-project-templates/05-sdk-first-dev.md)
* **Configuration Target:** Core Public Interfaces & Consumer Abstractions
* **Implementation Checklist (Optional for prototypes; recommended for platforms/modular apps):**
  * Execute development according to the **Full Triad** lifecycle sequence: **Design Tokens/Mount Points → SDK Contract → Fenced TDD Tests → Build as Customer #0**.
  * Establish typed client library interfaces and SDK contracts before writing internal backend implementation code.
  * Write end-to-end consumer tests against mock SDK targets to guard contract surfaces prior to feature rollout.
  * Consume your own SDK when building client frontends and services, treating your core application as Customer #0.

## Phase 3: Run, Automate & Scale

These procedural steps guide day-to-day active software construction, scheduled automation, and UI system integration.

### Step 8: Multi-Harness Integration & Routing

* **Reference Document:** [AI-Agnostic Harnesses, Model Routing & Handoffs](./03-workflows/01-ai-harnesses-and-routing.md)
* **Configuration Target:** Workspace AI Model Configuration
* **Implementation Checklist:**
  * Apply the Universal Adapter principle: maintain a single source of truth in `AGENTS.md` and reference it directly from secondary configs (`CLAUDE.md`, `.cursor/rules`).
  * Route algorithmic tasks, structural blueprints, and schema planning to Tier 2 reasoning engines.
  * Route daily code implementation, component scaffolding, and refactoring tasks to Tier 1 development models.
  * Route localized lint repairs, documentation updates, and small syntax changes to Tier 3 lightweight models.
  * Delegate task management, project issue creation, and system operations to Hermes running local models (Qwen, Kimi, Gemma) at zero variable inference cost.
  * Preserve session isolation: maintain dedicated workspace threads per engine tier and never switch model types mid-conversation.

### Step 9: Chain Micro-Tasks & Arm the 5-Hour Resume Timer

* **Reference Document:** [Chained Micro-Tasks, 5-Hour Resume Timer & Bootstrap](./03-workflows/02-cloud-automation-and-bootstrap.md)
* **Configuration Target:** Execution Loop & 5-Hour Cloud Resume Timer
* **Implementation Checklist:**
  * Run the one-shot specification slicer to populate atomic operational task briefs under `docs/tasks/`.
  * Chain micro-tasks back-to-back-to-back inside active runs: after each task, pass CI/test validation, commit and push changes, check `[x]` in `TASKS.md`, update `HANDOFF.md`, and immediately start the next unchecked micro-task until the queue is done, a blocker arises, or you hit a 5-hour usage wall.
  * Arm a recurring 5-hour resume timer (`CRON_TZ=<YOUR_LOCAL_TIMEZONE> 0 */5 * * *`, reset at the top of a new quota cycle, with `skip_if_still_running: true`) solely to restart the chain in a fresh conversation (`New conversation each run`) after a run stops at a 5-hour usage wall.
  * Confirm every resumed run checks `git status` first to recover or cleanly reset any partial diff interrupted by the usage wall before continuing the chain.

### Step 10: Run the Figma-to-Code Pipeline

* **Reference Document:** [Design-Driven Development (Figma & Alternatives)](./03-workflows/03-design-driven-dev.md)
* **Configuration Target:** Design-to-Development Bridge
* **Implementation Checklist:**
  * Select your design tooling: Figma is recommended for full ecosystem integrations; Penpot or Pencil provide open-source and local alternatives.
  * Organize workspace frames using the 3-Page layout: `Foundry` (core tokens), `AI Staging` (isolated clean frames), and `Production Wireframes`.
  * Standardize reusable UI components using explicit property toggles and variable color modes.
  * Export structured design tokens directly as CSS variables, Tailwind configuration maps, or Slint declarations (`design-tokens.slint`).
  * Strip placeholder mock data from layout frames before handing interfaces to agents for backend data binding.
  * Link finalized components and design frame URLs directly into GitHub Kanban Issues before dispatching tasks to coding agents.

### Step 11: Compile, Host & Deploy

* **Reference Document:** [Compile, Host & Deploy Playbook](./03-workflows/04-compile-host-deploy.md)
* **Configuration Target:** Production Hosting & Release Delivery
* **Implementation Checklist:**
  * Select target deployment topology based on architecture:
    * Static / JAMstack Frontends: Cloudflare Pages or Vercel.
    * Backend Services & APIs: Railway or Fly.io.
    * Self-Hosted Infrastructure: Coolify, Dokploy, or Docker Compose setups.
    * Native Clients: Automated build pipelines releasing signed binaries to GitHub Releases.
  * Execute the 6-point pre-deploy verification checklist: clean build pass, test suite clearance, environment variable verification, domain/TLS configuration, observability check, and rollback plan validation.

## Decision Matrix: Documentation Requirement by Scenario

Review this matrix to verify which documents are mandatory for your delivery model and which can be safely omitted.

| Execution Context | Mandatory Documentation | Recommended to Skip |
| :--- | :--- | :--- |
| **Weekend 2–3 Day Prototype**<br>Rapid micro-apps, proofs-of-concept, hackathons | [README](./README.md)<br>[Global Rules](./01-global-setup/01-global-rules.md)<br>[Quota Monitors](./01-global-setup/03-quota-and-monitors.md)<br>[Creating a Project Spec](./02-project-templates/00-creating-a-project-spec.md)<br>[Starter Repo Kit](./02-project-templates/01-starter-repo-kit.md)<br>[Chained Micro-Tasks & 5-Hour Resume Timer](./03-workflows/02-cloud-automation-and-bootstrap.md)<br>[Compile, Host & Deploy](./03-workflows/04-compile-host-deploy.md) | [Dewey Classification](./02-project-templates/02-dewey-codes-and-versioning.md)<br>[ADR Repositories](./02-project-templates/03-decisions-adr-and-qa.md)<br>[SDK-First Dev](./02-project-templates/05-sdk-first-dev.md)<br>[Design-Driven Dev Pipeline](./03-workflows/03-design-driven-dev.md) |
| **Full Production App**<br>Commercial platforms, multi-tenant SaaS, enterprise core | Complete sequence across [`00-*.md`](./00-index-and-philosophy.md), [`01-global-setup/`](./01-global-setup/01-global-rules.md), [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md), and [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | None |
| **New to Git & AI Engineering**<br>Initial onboarding, first assisted repository build | [README](./README.md) *(run Onboarding Prompt)*<br>[Plain-English Glossary](./00-tech-and-ai-glossary.md)<br>[GitHub Basics & Kanban](./01-global-setup/04-github-basics-and-kanban.md)<br>[Creating a Project Spec](./02-project-templates/00-creating-a-project-spec.md)<br>[Base Tech Stacks](./02-project-templates/04-base-tech-stacks.md) | [5-Hour Resume Automation](./03-workflows/02-cloud-automation-and-bootstrap.md)<br>Complex Multi-Model Handoffs |
