# AI Development Playbook — Getting Started

A lightweight, **tech-stack-agnostic** system for building software with AI coding agents (Antigravity, Cursor, Claude Code, Codex, Grok/Grok Bot, and local Ollama/Hermes) without burning through rolling quotas, bloating context windows, or losing work mid-task.

## How It Works (30-Second Summary)

* **Zero-Clone Start Supported:** You do not need to know Git or clone a repo first. Attach or point your AI harness at this Playbook and either **upload a spec** or **describe what you want to build in plain English**.
* **Atomic Micro-Tasks:** Agents execute **one tiny sub-task** (1–2 files) per run, pass a build/test gate, commit & push, update a 15-line `HANDOFF.md`, and stop.
* **Ultra-Low Prefill:** Specs are converted once into `SPEC.md` and sliced into `<= 50`-line task briefs (`docs/tasks/X.Y.md`). Global rules and project `AGENTS.md` stay razor-thin.

## First Steps by Harness (No Repo-Cloning Required)

See [AI-Agnostic Harnesses, Model Routing & Handoffs](./03-workflows/01-ai-harnesses-and-routing.md) for rule placement and model routing details.

| Harness | How to Attach Playbook + New Project Spec (Zero-Clone Friendly) |
| :--- | :--- |
| **Antigravity (Web / CLI)** | Create a Remote Project → attach the Playbook folder/repo + your Drive/uploaded spec (or new repo). Paste the prompt below. |
| **Claude Code** | Open your project folder (or Playbook directory) in terminal, attach/paste your spec text, and run the prompt below. |
| **Cursor IDE** | Open the folder in Composer (`Cmd/Ctrl+I`), `@`-mention the README/spec or paste your idea directly, and run the prompt below. |
| **Codex (CLI / Cloud)** | Attach the Playbook + spec/repo in your cloud workspace (or local folder) and run the prompt below. |
| **Grok / Grok Bot / Hermes** | Provide the Playbook docs + spec text (or MCP/local files) and run the prompt below to draft `SPEC.md` and manage tasks. |

## What's Inside This Playbook

* [`README.md`](./README.md) — Quick overview + AI onboarding prompt.
* [`00-index-and-philosophy.md`](./00-index-and-philosophy.md) — Core principles, repository structure, and deprecations.
* [`00-walkthrough-guide.md`](./00-walkthrough-guide.md) — Chronological guide across setup, scoping, and shipping.
* [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md) — Beginner-friendly definitions for API, MCP, Frontend, Backend, CRDT, SDK, and QA.
* [`01-global-setup/`](./01-global-setup/01-global-rules.md) — [Global Rules](./01-global-setup/01-global-rules.md), [GitHub & Reusable CI Standards](./01-global-setup/02-github-and-ci.md), [Quota Optimization & Usage Monitors](./01-global-setup/03-quota-and-monitors.md), and [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md).
* [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md) — Includes [Creating a Project Spec (`SPEC.md`)](./02-project-templates/00-creating-a-project-spec.md), [Starter Repo Kit](./02-project-templates/01-starter-repo-kit.md), [Base Dewey Codes & Versioning](./02-project-templates/02-dewey-codes-and-versioning.md), [Decision Queue, ADR & Multi-Stack QA](./02-project-templates/03-decisions-adr-and-qa.md), [Base Tech Stacks](./02-project-templates/04-base-tech-stacks.md), [SDK-First Development](./02-project-templates/05-sdk-first-dev.md), and [App Architecture & Scaffolding](./02-project-templates/06-architecture-and-scaffolding.md).
* [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) — [AI-Agnostic Harnesses, Model Routing & Handoffs](./03-workflows/01-ai-harnesses-and-routing.md), [6-Hour Cloud Automation & Bootstrap](./03-workflows/02-cloud-automation-and-bootstrap.md), [Design-Driven Development](./03-workflows/03-design-driven-dev.md), and [Compile, Host & Deploy Playbook](./03-workflows/04-compile-host-deploy.md).

## Feed Your AI This Prompt (Upload a Spec OR Describe Your App)

```text
Read the Playbook files in this repository (`00-*.md`, `01-global-setup/`, `02-project-templates/`, and `03-workflows/`, including `02-project-templates/00-creating-a-project-spec.md`).

1. Give me a concise, plain-English summary of this Playbook and how its low-prefill, atomic-task workflow works. If I am new to GitHub, briefly explain branches, commits, PRs, merges, and GitHub Projects from `01-global-setup/04-github-basics-and-kanban.md` (plus plain-English terms from `00-tech-and-ai-glossary.md`).
2. Spec Intake (Choose Path A or Path B):
   - Path A (Spec Uploaded/Attached): Summarize my attached spec into a clean `SPEC.md` draft and flag any missing details (goal, platforms, MVP features, data/connectors, invariants, non-goals).
   - Path B (No Spec Yet): Ask me to briefly describe what I want to build in plain English, then use the `SPEC.md` checklist in `02-project-templates/00-creating-a-project-spec.md` to draft `SPEC.md` with me.
3. Present the optional modules menu (`01-global-setup/`, `02-project-templates/`, `03-workflows/`) and ask the setup questionnaire (tech stack/build gate via `02-project-templates/04-base-tech-stacks.md`, testing framework via `02-project-templates/03-decisions-adr-and-qa.md`, local IANA timezone, GitHub default branch, AI harnesses/rule placement via `03-workflows/01-ai-harnesses-and-routing.md`, Kanban/PM tool, and opt-in modules).
4. Wait for my answers and `SPEC.md` confirmation before generating `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, `docs/tasks/`, or automation configs.
```
