# AI Development Playbook — Getting Started

A lightweight, **tech-stack-agnostic** system for building software with AI coding agents (**Antigravity** across Web, Desktop, CLI, and IDE; **Claude Code**; **Codex**; **Cursor**; **Grok / Grok Bot**; and local **Ollama / Hermes**) without burning through rolling quotas, bloating context windows, or losing work mid-task.

## Quick Terms Upfront

* **AI Harness:** The app or runtime around an AI model that handles permissions, file edits, diffs, tool calls, and session state.
* **IDE (Integrated Development Environment):** Your visual coding workspace (such as Cursor or VS Code) combining a code editor, build/test runners, debugging tools, and extensions in one place.

## How It Works (30-Second Summary)

* **Zero-Clone Start Supported:** You do not need to clone a repo first. Attach or point your AI harness at this Playbook and either **upload a spec** or **describe what you want to build in plain English**.
* **Chained Atomic Micro-Tasks:** Agents execute **tiny micro-tasks** (1–2 files each), passing a build/test gate, committing & pushing, checking `[x]` in `TASKS.md`, and updating a `<= 15`-line `HANDOFF.md` after every task—then **chaining immediately into the next micro-task back-to-back** until the queue finishes, a blocker needs your input, or the session hits a 5-hour usage wall.
* **5-Hour Quota-Reset Resume Timer:** Arm a 5-hour timer (reset at the top of a new quota cycle) solely to restart the micro-task chain cleanly in a fresh conversation if an active chain ran out of usage and stopped.
* **Ultra-Low Prefill:** Specs are saved once as `SPEC.md` and sliced into `<= 50`-line task briefs (`docs/tasks/X.Y.md`). Global rules and project `AGENTS.md` stay razor-thin.

> **New to coding or stuck on a term?** If you ever get confused by a term, step, or setup question, just ask your AI: ***"What does that mean?"*** — it will pause, explain it in plain English using [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md), and wait until you're ready to continue.

## First Steps by Harness (Cloud, Desktop, CLI & IDE)

See [AI-Agnostic Harnesses, Model Routing & Handoffs](./03-workflows/01-ai-harnesses-and-routing.md) for rule placement, cloning vs. zero-clone workflows, and model routing details.

| Provider / Ecosystem | Web / Cloud | Desktop App | CLI / Terminal | IDE / Editor |
| :--- | :--- | :--- | :--- | :--- |
| **Google Antigravity** | Attach the Playbook + spec/repo in Remote Projects; use `New conversation each run` for crons. | Antigravity Desktop app with multi-session orchestration; attach Playbook + spec/repo. | `agy` TUI for SSH/local runs; keep `AGENTS.md` & `.antigravityignore` at root. | Editor-integrated agent panel sharing workspace rules. |
| **Claude (Anthropic)** | Cloud session continuation for long-running work. | Claude Desktop (**Code** tab, diffs, browser pane, parallel sessions). | Claude Code CLI in repo/folder; point `CLAUDE.md` to `AGENTS.md`. | VS Code / IDE extension + terminal mode. |
| **OpenAI Codex** | Codex Web cloud workspaces & PR reviews. | Codex desktop app; attach Playbook + spec. | `codex` CLI; answer setup questions before slicing `docs/tasks/`. | Codex IDE extension (VS Code, Cursor, Windsurf). |
| **Cursor** | Background/cloud flows where supported. | — | `cursor-agent` for scripts & CI. | Cursor IDE & Composer (`Cmd/Ctrl+I`); `@`-tag the README & spec. |
| **Hermes / Local** | Optional API fallback. | Local/NAS-hosted runtime & dashboards. | CLI/daemon + MCP bridges (GitHub, Anytype, Home Assistant). | Connected via MCP/rules alongside your primary editor. |

## What's Inside This Playbook

| File / Folder | Purpose |
| :--- | :--- |
| [`README.md`](./README.md) | Quick overview, AI Harness & IDE definitions, harness matrix, AI onboarding prompt, and stuck/idle check-in prompts. |
| [`00-index-and-philosophy.md`](./00-index-and-philosophy.md) | Core principles, repository map, and deprecations. |
| [`00-walkthrough-guide.md`](./00-walkthrough-guide.md) | Chronological guide across setup, scoping, and shipping. |
| [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md) | Beginner-friendly definitions for AI Harness, IDE, TUI, BYOK, API, MCP, Frontend, Backend, CRDT, SDK, and QA. |
| [`01-global-setup/`](./01-global-setup/01-global-rules.md) | [Global Rules](./01-global-setup/01-global-rules.md), [GitHub & Reusable CI Standards](./01-global-setup/02-github-and-ci.md), [Quota Optimization & Usage Monitors](./01-global-setup/03-quota-and-monitors.md), and [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md). |
| [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md) | [Creating a Project Spec (`SPEC.md`) Guide](./02-project-templates/00-creating-a-project-spec.md), [Starter Repo Kit](./02-project-templates/01-starter-repo-kit.md), [Base Dewey Codes & Versioning](./02-project-templates/02-dewey-codes-and-versioning.md), [Decision Queue, ADR & Multi-Stack QA](./02-project-templates/03-decisions-adr-and-qa.md), [Base Tech Stacks](./02-project-templates/04-base-tech-stacks.md), [SDK-First Development](./02-project-templates/05-sdk-first-dev.md), and [App Architecture & Scaffolding](./02-project-templates/06-architecture-and-scaffolding.md). |
| [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | [AI-Agnostic Harnesses & Model Routing](./03-workflows/01-ai-harnesses-and-routing.md), [Chained Micro-Tasks & 5-Hour Resume Timer](./03-workflows/02-cloud-automation-and-bootstrap.md), [Design-Driven Development](./03-workflows/03-design-driven-dev.md), and [Compile, Host & Deploy Playbook](./03-workflows/04-compile-host-deploy.md). |

## Feed Your AI This Prompt (Upload a Spec OR Describe Your App)

```text
Read the Playbook documents in this repository (`00-*.md`, `01-global-setup/`, `02-project-templates/`, and `03-workflows/`, including `02-project-templates/00-creating-a-project-spec.md` and `02-project-templates/04-base-tech-stacks.md`).

- **Plain-English Help Anytime:** Remind me that if I ever get confused by a term, step, or setup question, I can simply ask "What does that mean?" at any point. Whenever I ask that, pause, explain it in plain English using `00-tech-and-ai-glossary.md`, and remind me I can ask "What does that mean?" anytime before continuing.

1. Give me a concise, plain-English summary of this Playbook, what an AI harness and IDE are, and how its low-prefill, chained atomic-task workflow works. If I am new to GitHub, briefly explain branches, commits, PRs, merges, and GitHub Projects from `01-global-setup/04-github-basics-and-kanban.md` (plus terms from `00-tech-and-ai-glossary.md`).
2. Repo Setup Check: Ask if I already have a target repo cloned locally; if not, explain cloning in plain English and give the exact attachment/clone steps for my chosen harness (Antigravity Web/Desktop/CLI/IDE, Claude Code, Codex, Cursor, or Hermes).
3. Spec Intake (Choose Path A or Path B):
   - Path A (Spec Uploaded/Attached): Normalize my attached spec into a clean `SPEC.md` draft and flag any missing details.
   - Path B (No Spec Yet): Ask me to describe what I want to build in plain English, save my raw notes to `NOTES.md`, and draft `SPEC.md` with me using `02-project-templates/00-creating-a-project-spec.md`.
4. Tech Stack Recommendation (Plain-English): Using `02-project-templates/04-base-tech-stacks.md`, give plain-English descriptions of the relevant app types and propose 1 Primary Stack + 1–2 Alternatives (including cross-platform options beyond Rust) with pros, cons, and when to choose each.
5. Setup Questionnaire: Confirm my chosen stack, testing framework, local IANA timezone (`CRON_TZ`) for the 5-hour resume timer, GitHub default branch (default: `main`), AI harnesses & rule placement (`03-workflows/01-ai-harnesses-and-routing.md`), Kanban/PM tool (default: GitHub Projects), and optional modules.
6. Wait for my confirmation on `SPEC.md` and the setup answers before generating `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, `docs/tasks/`, or automation configs.
```

## Stuck or Agent Sitting Idle? Quick Check-In Prompts

If you ever feel stuck, aren't sure what status the project is in, or notice your AI agent sitting idle waiting for input, paste any of these check-in prompts straight into the chat:

* `"Where are we at and what's the next step according to the Dev-playbook?"`
* `"Do you need anything from me? What's the next step?"`
* `"Does everything follow the dev-playbook so far?"`
