# AI Development Playbook: Index, Philosophy & Deprecations

Unified, stack-agnostic engineering standards for PoweredUpLabs projects.

## 1. Purpose & Core Philosophy

The **AI Development Playbook** (`PoweredUpLabs/ai-dev-playbook`) is designed as a **public, tech-stack-agnostic resource** (TypeScript, Rust, Python, C++/UE5, Go) with ultra-light global/project rules and local-timezone-agnostic automation templates, establishing unified engineering standards for all PoweredUpLabs projects—from rapid prototypes (Neon Skyline) to production apps (Central, Creator Website).

It replaces monolithic, heavy-context rulebooks with a **Low-Prefill, Atomic-Task Architecture** engineered to survive 5-hour rolling quotas, weekly limits, and multi-model handoffs without losing work:

* **Chained Atomic Micro-Tasks Over Monolithic Runs:** Agents execute one tiny scoped sub-task (1–2 files) at a time—passing a mandatory build gate, committing & pushing, checking `[x]` in `TASKS.md`, and updating a 15-line `HANDOFF.md` after every task—then chain immediately back-to-back into the next unchecked task until done or hitting a 5-hour usage wall (at which point a 5-hour resume timer restarts the chain in a fresh session).
* **Minimal Prefill Over Always-On Bloat:** Never auto-inject giant history docs or full specs into every turn. Slice specs once into <= 50-line task briefs (`docs/tasks/X.Y.md`) and exclude bulk files via `.antigravityignore`.
* **Global vs. Project Separation:** Machine-wide engineering hygiene lives in [`01-global-setup/`](./01-global-setup/01-global-rules.md); product-specific architecture (e.g., Central's Rust/Slint topology or Neon Skyline's dragon physics) stays strictly inside that repo's lean <= 40-line `AGENTS.md`.
* **Dual-Track Versioning:** Public/user-facing releases use **SemVer (`vMAJOR.MINOR.PATCH`)** alongside **Date-Batch Build Stamps (`vYY.MM.DDbX`)** stored in build metadata/update tabs.
* **GitHub Default Branch Standard:** Standardize on GitHub's default (`main`) globally while remaining branch-agnostic for legacy repos that declare a different default (e.g., `master`) in their `AGENTS.md`.

## 2. Repository Structure

The Playbook is organized into four numbered tiers from getting started to automated delivery:

* [`README.md`](./README.md) — Quick Start README *(human quick-start, AI onboarding prompt, and stuck/idle check-in prompts)*
* [`00-index-and-philosophy.md`](./00-index-and-philosophy.md) — Playbook Index & Philosophy *(this document)*
* [`00-walkthrough-guide.md`](./00-walkthrough-guide.md) — Step-by-Step Playbook Walkthrough Guide
* [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md) — Plain-English Tech & AI Glossary
* **`01-global-setup/`** — Global Rules & Setup
  * [`01-global-rules.md`](./01-global-setup/01-global-rules.md) — Global Rules (Antigravity, Cursor & Claude Code)
  * [`02-github-and-ci.md`](./01-global-setup/02-github-and-ci.md) — GitHub & Reusable CI Standards
  * [`03-quota-and-monitors.md`](./01-global-setup/03-quota-and-monitors.md) — Quota Optimization & Usage Monitors
  * [`04-github-basics-and-kanban.md`](./01-global-setup/04-github-basics-and-kanban.md) — GitHub Basics, Kanban & Project Management
* **`02-project-templates/`** — Project Templates
  * [`00-creating-a-project-spec.md`](./02-project-templates/00-creating-a-project-spec.md) — Creating a Project Spec (`SPEC.md`) Guide
  * [`01-starter-repo-kit.md`](./02-project-templates/01-starter-repo-kit.md) — Starter Repo Kit (`AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`)
  * [`02-dewey-codes-and-versioning.md`](./02-project-templates/02-dewey-codes-and-versioning.md) — Base Dewey Code System (`LLL.MMM.CCC.III.PPP`) & Versioning
  * [`03-decisions-adr-and-qa.md`](./02-project-templates/03-decisions-adr-and-qa.md) — Decision Queue, ADR & Multi-Stack QA Templates
  * [`04-base-tech-stacks.md`](./02-project-templates/04-base-tech-stacks.md) — Base Tech Stacks by Use Case & Language
  * [`05-sdk-first-dev.md`](./02-project-templates/05-sdk-first-dev.md) — SDK-First Development & External Dev Guide
  * [`06-architecture-and-scaffolding.md`](./02-project-templates/06-architecture-and-scaffolding.md) — App Architecture, Scaffolding & Frontend-Backend Boundaries
* **`03-workflows/`** — Workflows & Automation
  * [`01-ai-harnesses-and-routing.md`](./03-workflows/01-ai-harnesses-and-routing.md) — AI-Agnostic Harnesses, Model Routing & Handoffs
  * [`02-cloud-automation-and-bootstrap.md`](./03-workflows/02-cloud-automation-and-bootstrap.md) — Chained Micro-Tasks, 5-Hour Resume Timer & Bootstrap
  * [`03-design-driven-dev.md`](./03-workflows/03-design-driven-dev.md) — Design-Driven Development (Figma & Alternatives)
  * [`04-compile-host-deploy.md`](./03-workflows/04-compile-host-deploy.md) — Compile, Host & Deploy Playbook

## 3. Deprecations Log (Migrated from `SubTerraCo/grounded-rules`)

The following legacy rules from `Grounded-Rules` are **intentionally deprecated** in the new Playbook to prevent prefill bloat, mid-run lockouts, and cross-project coupling:

| Deprecated Pattern (Old Grounded-Rules) | Why It Was Retired | Modern Playbook Replacement |
| :--- | :--- | :--- |
| **Heavy `alwaysApply: true` `.mdc` rules** (`governance-agent.mdc`, `material-3.mdc`) | Injected multi-KB architectural history into every single prompt turn, draining 5-hour quotas. | Lean <= 40-line `AGENTS.md` + scoped glob rules loaded only when touching relevant files. |
| **Multi-document conflict chains** (`ARCHITECTURE.md` + `GV-0001..0008` + `CI_OPS_CONSTITUTION.md` + `GOVERNANCE_OVERVIEW.md`) | Forced agents to read 4–5 files just to resolve which historical ruling won. | Single current-state `AGENTS.md` per repo; ADRs record *why* a decision was made but never require multi-hop conflict resolution during routine coding. |
| **Mandatory Round 1 + Round 2 interactive design gates on every task** | Blocks unattended cloud micro-task chains and burns turns on trivial edits. | Reserve Round 1/2 interactive locks strictly for initial architecture/spec creation; atomic execution chains proceed autonomously from pre-sliced `docs/tasks/X.Y.md`. |
| **Hardcoded `master`-only & TypeScript-only global rules** | Conflicted with GitHub's default `main` branch and Rust/Slint, C++/UE5, and Python projects. | Standardize globally on GitHub's default (`main`), allow repo-level overrides in `AGENTS.md`, and keep global rules stack-agnostic. |
| **SubTerra product topology mixed into global governance** (`subterra.manifest.yaml`, `admin`/`member` audience, BSL 1.1, Material 3 hexes) | Polluted unrelated projects (like *Neon Skyline* or creator scripts) with SubTerra-only constraints. | Keep SubTerra product rules isolated in `SubTerraCo/grounded-rules` / Central's repo; keep this Playbook 100% app-agnostic. |
| **Stale R0 CI stubs** (Electron `release-desktop.yml`, Expo `build-android.yml`, legacy twin-SDK `publish-npm.yml`) | Created dead maintenance surface for superseded stacks. | Maintain only live, active reusable workflows (Node/TS, Rust/Cargo, Playwright feature tags, Web deploy). |
