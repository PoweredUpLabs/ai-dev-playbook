# Step-by-Step Playbook Walkthrough Guide (Agile Dev Cycle)

While [`README.md`](./README.md) delivers a quick overview and copy-paste AI onboarding prompt, this guide walks chronologically through the **7-Stage Agile Dev Cycle (`Stage 0` → `Stage 6`)**. Every stage defines clear **Entry Criteria**, **Step-by-Step Actions**, and a **Mandatory Validation Gate** before advancing—so you or your AI can always check `HANDOFF.md` (`Current Dev-Cycle Stage`) + `TASKS.md` and immediately answer: *"Where are we at, and what's the next step?"*

## Overview: Structural Organization

The Playbook files are organized into four folders that power the 7-stage Agile Dev Cycle:

| Partition | Scope | Focus Area |
| :--- | :--- | :--- |
| [`00-*.md`](./00-index-and-philosophy.md) | Start Here | Foundations, system philosophies, [Playbook Index](./00-index-and-philosophy.md), this walkthrough guide, and the [Plain-English Tech & AI Glossary](./00-tech-and-ai-glossary.md) for first-time builders. |
| [`01-global-setup/`](./01-global-setup/01-global-rules.md) | Global Setup | Workstation configuration, CI/CD standards, GitHub Projects Kanban practices, and quota telemetry. |
| [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md) | Per-Project Templates | [Creating a Project Spec (`SPEC.md`)](./02-project-templates/00-creating-a-project-spec.md), repository control files (`AGENTS.md`, `TASKS.md`, `HANDOFF.md`), stack selectors, and QA gates. |
| [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | Workflows & Automation | Multi-harness routing engines, chained micro-tasks with 5-hour quota-reset resume timers, design-driven pipelines, and release deployment. |

---

## Stage 0: Intake & One-Time Workstation Setup

Complete machine-level setup once per developer workstation, and confirm your target project repo before writing any code.

* **Entry Criteria:** A new project idea or existing repo, plus access to `PoweredUpLabs/ai-dev-playbook` (read-only).

### Step 0.1: Install Ultra-Light Global AI Rules & Quota Monitor

* **Reference Documents:** [Global Rules (Antigravity, Cursor & Claude Code)](./01-global-setup/01-global-rules.md) · [Quota Optimization & Usage Monitors](./01-global-setup/03-quota-and-monitors.md)
* **Implementation Checklist:**
  * Copy the 8-line Global Rules block into your editor/harness user rules (Antigravity Global Instructions, Cursor User Rules, `~/.claude/CLAUDE.md`, or `~/.codex/AGENTS.md`).
  * Disable unused MCP servers and background tools so they don't bloat prompt prefill.
  * Install `akitaonrails/ai-usagebar` (or a tray alternative) to monitor 5-hour and weekly rolling quotas across providers.

### Step 0.2: Confirm Target Repo & Multi-Harness Setup

* **Reference Document:** [AI-Agnostic Harnesses, Model Routing & Handoffs](./03-workflows/01-ai-harnesses-and-routing.md)
* **Implementation Checklist:**
  * Create or attach **your own target repository** on GitHub with `main` as the default branch (treat `PoweredUpLabs/ai-dev-playbook` strictly as read-only).
  * Confirm which AI harnesses you will use (Antigravity Web/Desktop/CLI/IDE, Claude Code, Codex, Cursor, or Hermes) and keep one canonical `AGENTS.md` as the single source of truth.
* **Stage 0 Exit Gate:** Target repo exists on `main`, Global Rules are active, and the AI knows your harness and local IANA timezone (`CRON_TZ`).

---

## Stage 1: Spec & Architecture Lock (Before Planning or Coding)

Lock down *what* you are building, *which* tech stack powers it, and *how* the boundaries fit together before creating tasks or writing code.

* **Entry Criteria:** Stage 0 Exit Gate passed.

### Step 1.1: Idea → 1-Page MVP Spec (`SPEC.md`)

* **Reference Document:** [Creating a Project Spec (`SPEC.md`) Guide](./02-project-templates/00-creating-a-project-spec.md)
* **Implementation Checklist:**
  * Cut your concept down into a concise 1-page `SPEC.md` in the target repo root: **Core Goal**, **3–5 Must-Have MVP Features**, **Data & Connectors**, **Non-Negotiable Invariants**, and **Explicit Non-Goals**.
  * Lock `SPEC.md` as an immutable scope boundary before slicing tasks.

### Step 1.2: Select Your Tech Stack & Scaffolding Boundaries

* **Reference Documents:** [Base Tech Stacks by Use Case & Language](./02-project-templates/04-base-tech-stacks.md) · [App Architecture, Scaffolding & Frontend-Backend Boundaries](./02-project-templates/06-architecture-and-scaffolding.md)
* **Implementation Checklist:**
  * Lock your **Frontend**, **Backend**, **Database**, **Connectors**, and exact 1-line `<BUILD_CMD>` and `<TEST_CMD>`.
  * Separate your headless Backend (`backend/` or `crates/`) from your visual Frontend (**Shell → Frames → Pages → Components**) via a typed `contracts/` boundary.

### Step 1.3: Optional Modules — Design Tokens, SDK-First & Dewey/ADRs

* **Reference Documents:** [Design-Driven Development (Figma & Alternatives)](./03-workflows/03-design-driven-dev.md) · [SDK-First Development & External Dev Guide](./02-project-templates/05-sdk-first-dev.md) · [Base Dewey Code System & Versioning](./02-project-templates/02-dewey-codes-and-versioning.md)
* **Implementation Checklist (Pick Only What Fits Your Project):**
  * **UI-Heavy Apps:** Organize Figma/Penpot into the 3-Page layout (`Foundry`, `AI Staging`, `Production Wireframes`) and export semantic design tokens (`tokens.css` / `design-tokens.slint`).
  * **Platforms / Plugin Apps:** Follow the **Full Triad** (**Design Tokens/Mount Points → SDK Contract → Fenced TDD Tests → Build as Customer #0**).
  * **Enterprise / Multi-Module Repos:** Enable Dewey codes (`LLL.MMM.CCC.III.PPP`), Dual-Track versioning (`vMAJOR.MINOR.PATCH` + `vYY.MM.DDbX`), and `docs/DECISIONS_QUEUE.md` + `docs/adr/`. *(Skip for 2–3 day prototypes.)*
* **Stage 1 Exit Gate:** Human explicitly confirms `SPEC.md`, chosen tech stack, `<BUILD_CMD>` / `<TEST_CMD>`, and optional modules.

---

## Stage 2: Plan, GitHub Projects Kanban & Task Slicing

Translate `SPEC.md` into an organized Agile backlog with clear task states *before* writing application code.

* **Entry Criteria:** Stage 1 Exit Gate passed (`SPEC.md` and stack confirmed).

### Step 2.1: Set Up GitHub Projects Kanban & Seed Issues

* **Reference Document:** [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md)
* **Implementation Checklist:**
  * Create a **GitHub Projects** Kanban board (or connect Linear/Jira/ClickUp/Plane) with explicit task states: **`Backlog` → `Ready` → `In Progress` → `In Review / QA` → `Done`**.
  * Enable GitHub Projects built-in automations (*Item added* → `Ready`, *PR linked* → `In Review / QA`, *Issue closed / PR merged* → `Done`).
  * Create numbered GitHub Issues (`#1`, `#2`, `#3`, ...) for your Stage 3 Pre-Dev setup, Milestone 1 micro-tasks, and Milestone QA Review Gate.

### Step 2.2: Deploy Starter Repo Kit & Slice `docs/tasks/`

* **Reference Document:** [Starter Repo Kit (AGENTS, TASKS, HANDOFF, Ignore)](./02-project-templates/01-starter-repo-kit.md)
* **Implementation Checklist:**
  * Create **`AGENTS.md`** (<= 35 lines), **`TASKS.md`** (synced 1:1 with GitHub Issue `#N`, Stage 3 Pre-Dev row `0.1`, and `QA-X` Periodic QA Review Gate rows), and **`HANDOFF.md`** (<= 15 lines, initialized to `Stage 3 — Pre-Dev CI/CD & Smoke Validation`).
  * Create **`.antigravityignore` / `.cursorignore` / `.gitignore`** ignoring `node_modules/`, `dist/`, `target/`, `SPEC.md`, and `.ai-dev-playbook/`.
  * Slice `SPEC.md` into `<= 50`-line atomic task briefs in `docs/tasks/X.Y.md`.
  * Uninstall any temporary `.ai-dev-playbook/` folder and detach `PoweredUpLabs/ai-dev-playbook` from your cloud workspace.
* **Stage 2 Exit Gate:** `TASKS.md`, `HANDOFF.md`, `AGENTS.md`, ignore files, and `docs/tasks/` are committed to `main`, Kanban cards sit in `Ready`, and the Playbook reference is cleanly detached/uninstalled.

---

## Stage 3: Pre-Dev CI/CD & Smoke Validation Checkpoint (Mandatory Gate Before Feature Coding)

Never start chaining feature micro-tasks into a repo that has no CI pipeline or smoke test. Stage 3 proves the pipeline, tests, and Kanban automation work end-to-end on a minimal skeleton first.

* **Entry Criteria:** Stage 2 Exit Gate passed.
* **Reference Documents:** [GitHub & Reusable CI Standards](./01-global-setup/02-github-and-ci.md) · [Decision Queue, ADR & Multi-Stack QA Templates](./02-project-templates/03-decisions-adr-and-qa.md)
* **Implementation Checklist:**
  * Wire a formal **GitHub Actions CI workflow** (`.github/workflows/ci.yml`) running on pushes and PRs to `main` (install → lint/type-check → build → `@core` smoke test).
  * Enable **Branch Protection** on `main` (block deletion and force-pushes, require passing CI checks, keep owner/admin bypass).
  * Confirm secrets live strictly in `.env.local` (never committed) and GitHub Organization/Repo Secrets.
  * Scaffold the minimal empty app shell + one passing **`@core` smoke test** (Task `0.1` / `#1`) and push to `main` with `Closes #1`.
* **Stage 3 Exit Gate (Required Before Active Dev Begins):**
  * [ ] GitHub Actions CI workflow is **green** on `main`.
  * [ ] Local `<BUILD_CMD> && <TEST_CMD>` passes with zero errors.
  * [ ] Issue `#1` auto-closed and moved to **`Done`** on your GitHub Projects Kanban board.
  * [ ] `HANDOFF.md` updated to `Stage 4 — Active Dev (Chained Micro-Tasks)`.

---

## Stage 4: Active Development (Chained Atomic Micro-Tasks + 5-Hour Resume Timer)

Now execute feature work at full speed using back-to-back micro-task chaining with per-task commits and Kanban syncing.

* **Entry Criteria:** Stage 3 Exit Gate passed (green CI on `main`).
* **Reference Documents:** [Chained Micro-Tasks, 5-Hour Resume Timer & Bootstrap](./03-workflows/02-cloud-automation-and-bootstrap.md) · [AI-Agnostic Harnesses, Model Routing & Handoffs](./03-workflows/01-ai-harnesses-and-routing.md)
* **Implementation Checklist:**
  * Run `git status` first to ensure a clean tree (or recover/reset any partial diff from an interrupted run).
  * Execute unchecked `[ ]` micro-tasks from `TASKS.md` **back-to-back**: for each task, move its Kanban card to **`In Progress`**, read ONLY its `docs/tasks/X.Y.md` brief and `Allowed Files`, implement it, pass `<BUILD_CMD> && <TEST_CMD>`, commit & push with `Closes #<issue>` (auto-moving the card to **`Done`**), mark `[x]` in `TASKS.md`, and update `HANDOFF.md`.
  * Route tasks to the right model tier (Tier 2 heavy architecture, Tier 1 daily builds, Tier 3 fast lint/docs, Tier 4 local Hermes PM/triage) and never switch models mid-thread.
  * Arm a recurring **5-hour quota-reset resume timer** (`CRON_TZ=<YOUR_LOCAL_TIMEZONE> 0 */5 * * *`, reset at the top of a new cycle, `skip_if_still_running: true`, `New conversation each run`) solely to restart the chain cleanly if an active run hits a 5-hour usage wall.
* **Stage 4 Exit Gate (Pause Trigger):** Stop chaining immediately when you reach a **`QA-X` Periodic QA Review Gate** row in `TASKS.md`, hit a human blocker, or finish all milestone tasks.

---

## Stage 5: Mandatory Periodic QA Review Gate

Run this checkpoint at **every milestone / epic boundary** (or every **3–5 chained micro-tasks**) before starting the next batch of features.

* **Entry Criteria:** Current milestone's Stage 4 micro-tasks are `[x]` and CI is green on `main`.
* **Reference Document:** [Decision Queue, ADR & Multi-Stack QA Templates](./02-project-templates/03-decisions-adr-and-qa.md)
* **Implementation Checklist:**
  * Update `HANDOFF.md` to `Stage 5 — Periodic QA Review Gate (QA-X)` and move the milestone review card to **`In Review / QA`**.
  * Run the **full validation suite** for your stack: build + linter + type-checker + unit/integration tests + E2E / visual `/browser` verification (and strip any leftover ghost/mock data).
  * Audit implemented behavior line-by-line against `SPEC.md` MVP criteria and security/secret hygiene (zero committed keys).
  * Log any discovered bugs as GitHub Issues (`B-####`) in **`Ready`** and resolve regressions before advancing.
  * Present a concise milestone summary (what shipped, test results, live preview/screenshots) for quick **human sign-off**.
* **Stage 5 Exit Gate:** Zero failing tests, zero unresolved regressions, `QA-X` checked `[x]`, and human sign-off granted to either **loop back to Stage 4** (next milestone) or **advance to Stage 6** (release/deploy).

---

## Stage 6: Compile, Release & Deploy

Ship validated milestones cleanly to users and prepare the next Agile iteration.

* **Entry Criteria:** Final Milestone Stage 5 QA Review Gate passed with human sign-off.
* **Reference Document:** [Compile, Host & Deploy Playbook](./03-workflows/04-compile-host-deploy.md)
* **Implementation Checklist:**
  * Select your target deployment topology: Cloudflare Pages / Vercel (static & web), Railway / Fly.io (APIs), Coolify / Dokploy / Docker Compose (self-hosted), or GitHub Releases matrix (native desktop/mobile).
  * Stamp Dual-Track version (`vMAJOR.MINOR.PATCH` + `vYY.MM.DDbX`) and complete the 6-point pre-deploy verification checklist (clean CI build, secrets audit, DB migration dry-run, version stamp, `/health` check, verified rollback artifact).
  * Tag and publish the GitHub Release, close the milestone on GitHub Projects Kanban, and update `HANDOFF.md` (`Stage 6 Complete` → ready to loop back to **Stage 1/2** for the next release cycle).
* **Stage 6 Exit Gate:** Production build live, release tag published, `/health` green, rollback path verified.

---

## Decision Matrix: Documentation Requirement by Scenario

Review this matrix to verify which stages and documents are mandatory for your delivery model and which can be safely omitted.

| Execution Context | Mandatory Stages & Documentation | Recommended to Skip |
| :--- | :--- | :--- |
| **Weekend 2–3 Day Prototype**<br>Rapid micro-apps, proofs-of-concept, hackathons | Stages 0–4 + lightweight Stage 5 smoke check & Stage 6 deploy:<br>[README](./README.md)<br>[Global Rules](./01-global-setup/01-global-rules.md)<br>[Quota Monitors](./01-global-setup/03-quota-and-monitors.md)<br>[Creating a Project Spec](./02-project-templates/00-creating-a-project-spec.md)<br>[Starter Repo Kit](./02-project-templates/01-starter-repo-kit.md)<br>[Chained Micro-Tasks & 5-Hour Resume Timer](./03-workflows/02-cloud-automation-and-bootstrap.md)<br>[Compile, Host & Deploy](./03-workflows/04-compile-host-deploy.md) | [Dewey Classification](./02-project-templates/02-dewey-codes-and-versioning.md)<br>[ADR Repositories](./02-project-templates/03-decisions-adr-and-qa.md)<br>[SDK-First Dev](./02-project-templates/05-sdk-first-dev.md)<br>[Design-Driven Dev Pipeline](./03-workflows/03-design-driven-dev.md) |
| **Full Production App**<br>Commercial platforms, multi-tenant SaaS, enterprise core | All 7 Stages (`Stage 0` → `Stage 6`) across [`00-*.md`](./00-index-and-philosophy.md), [`01-global-setup/`](./01-global-setup/01-global-rules.md), [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md), and [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | None |
| **New to Git & AI Engineering**<br>Initial onboarding, first assisted repository build | Stages 0–3 guided interactively with your AI:<br>[README](./README.md) *(run Onboarding Prompt)*<br>[Plain-English Glossary](./00-tech-and-ai-glossary.md)<br>[GitHub Basics & Kanban](./01-global-setup/04-github-basics-and-kanban.md)<br>[Creating a Project Spec](./02-project-templates/00-creating-a-project-spec.md)<br>[Base Tech Stacks](./02-project-templates/04-base-tech-stacks.md) | [5-Hour Resume Automation](./03-workflows/02-cloud-automation-and-bootstrap.md)<br>Complex Multi-Model Handoffs |
