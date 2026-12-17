# AI Development Playbook: Quick Start README

A lightweight, **tech-stack-agnostic** system for building software with AI coding agents (Antigravity, Cursor, Claude Code, Codex, Grok, local Ollama/Hermes) without burning through rolling quotas, bloating context windows, or losing work mid-task.

## How It Works (30-Second Summary)

* **Atomic Micro-Tasks:** Agents execute **one tiny sub-task** (1–2 files) per run, pass a build/test gate, commit & push, update a 15-line `HANDOFF.md`, and stop.
* **Ultra-Low Prefill:** Big specs are sliced **once** into <= 50-line task briefs (`docs/tasks/X.Y.md`). Global rules and project `AGENTS.md` stay razor-thin so every session starts fast and cheap.
* **Any Stack, Any Model:** Works with TypeScript, Rust, Python, C++/UE5, or Go, and routes work cleanly across cloud and local models without breaking prompt caches.

## What's Inside This Playbook

| File / Folder | Purpose |
| :--- | :--- |
| [`README.md`](./README.md) | Quick human overview + the AI onboarding prompt below. |
| [`00-index-and-philosophy.md`](./00-index-and-philosophy.md) | Core principles, repository map, and deprecated anti-patterns. |
| [`00-walkthrough-guide.md`](./00-walkthrough-guide.md) | Full human-readable step-by-step guide walking through every folder and doc in order. |
| [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md) | Beginner-friendly legend explaining every tech, GitHub, and AI term (API, MCP, Frontend, Backend, SDK, Cron, etc.) in plain English. |
| [`01-global-setup/`](./01-global-setup/01-global-rules.md) | Ultra-light [Global Rules](./01-global-setup/01-global-rules.md), [GitHub & Reusable CI Standards](./01-global-setup/02-github-and-ci.md), [Quota Optimization & Usage Monitors](./01-global-setup/03-quota-and-monitors.md), and [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md). |
| [`02-project-templates/`](./02-project-templates/01-starter-repo-kit.md) | Drop-in [Starter Repo Kit](./02-project-templates/01-starter-repo-kit.md), [Base Dewey Codes & Versioning](./02-project-templates/02-dewey-codes-and-versioning.md), [Decision Queue, ADR & Multi-Stack QA](./02-project-templates/03-decisions-adr-and-qa.md), [Base Tech Stacks](./02-project-templates/04-base-tech-stacks.md), [SDK-First Development](./02-project-templates/05-sdk-first-dev.md), and [App Architecture & Scaffolding](./02-project-templates/06-architecture-and-scaffolding.md). |
| [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | [AI-Agnostic Harnesses & Model Routing](./03-workflows/01-ai-harnesses-and-routing.md), [6-Hour Cloud Automation & Bootstrap](./03-workflows/02-cloud-automation-and-bootstrap.md), [Design-Driven Development](./03-workflows/03-design-driven-dev.md), and [Compile, Host & Deploy Playbook](./03-workflows/04-compile-host-deploy.md). |

## Feed Your AI This Prompt (Interactive Getting Started)

Attach or point your AI coding assistant at this repository and paste the prompt below. This prompt works in any AI harness: Antigravity, Claude Code, Cursor, Codex, Grok / Grok Bot, or Hermes (with local Qwen/Kimi/Gemma models). Your AI will read the Playbook, explain how it works in plain language, and walk you through picking only the pieces you need:

```text
Read the Playbook documents in this repository (`00-*.md`, `01-global-setup/`, `02-project-templates/`, and `03-workflows/`).

1. Give me a concise, plain-English summary of what is in this Playbook and how its low-prefill, atomic-task workflow works. If I am new to coding or GitHub, explain any technical terms in plain English using `00-tech-and-ai-glossary.md` (Glossary) and `01-global-setup/04-github-basics-and-kanban.md` (GitHub Basics).

2. Present a short menu of optional modules I can enable or skip:
   - Global Rules (`01-global-setup/01-global-rules.md`)
   - Starter Repo Kit (`02-project-templates/01-starter-repo-kit.md`)
   - Multi-Stack QA & ADR / Decision Queue (`02-project-templates/03-decisions-adr-and-qa.md`)
   - Base Dewey Codes & Dual-Track Versioning (`02-project-templates/02-dewey-codes-and-versioning.md`)
   - SDK-First Architecture — Customer #0 (`02-project-templates/05-sdk-first-dev.md`)
   - App Architecture & Scaffolding (`02-project-templates/06-architecture-and-scaffolding.md`)
   - 6-Hour Cloud Automation (`03-workflows/02-cloud-automation-and-bootstrap.md`)
   - Design-Driven Development — Figma / Penpot (`03-workflows/03-design-driven-dev.md`)
   - Compile, Host & Deploy Pipeline (`03-workflows/04-compile-host-deploy.md`)
   - GitHub Projects Kanban / PM Integration (`01-global-setup/04-github-basics-and-kanban.md`)

3. Ask me the following quick setup questions before writing any files so you can tailor everything to my project and keep my rules as light as possible:
   - What is my primary tech stack and build command? (e.g., TypeScript/Vite, Rust/Cargo, Python, C++/UE5, Go). If I haven't picked one yet, follow `02-project-templates/04-base-tech-stacks.md` to walk through Frontend, Backend, Primary Language, Database, and Connectors (proposing a Primary recommended stack, an Alternative stack, and swappable components with pros and cons) before confirming my pick.
   - What testing framework(s) do I want to use for my stack? (e.g., Vitest/Playwright, cargo test/nextest, pytest, Catch2/UE Automation, go test)
   - What is my local IANA timezone for scheduled automations? (e.g., America/New_York, Europe/London, UTC)
   - What is my GitHub default branch? (default: main)
   - Which AI tools/models am I using? (e.g., Antigravity, Claude Code, Cursor, Codex, Grok/Grok Bot, or Hermes with local Qwen/Kimi/Gemma). Adapt rule file placement per `03-workflows/01-ai-harnesses-and-routing.md` (e.g., `AGENTS.md`, `CLAUDE.md` pointer, `.cursor/rules`, or Hermes MCP).
   - How do I plan to manage tasks and issues? (Default recommendation: GitHub Projects Kanban; or integrate with Linear, Jira, ClickUp, Monday.com, Asana, Plane, or Anytype)
   - Which optional Playbook modules do I want to include in this repo?

Wait for my answers before generating AGENTS.md, TASKS.md, HANDOFF.md, .antigravityignore, or automation configs.
```
