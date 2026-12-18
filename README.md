# AI Development Playbook — Getting Started

A lightweight, **tech-stack-agnostic** system for building software with AI coding agents (**Antigravity** across Web, Desktop, CLI, and IDE; **Claude Code**; **Codex**; **Cursor**; **Grok / Grok Bot**; and local **Ollama / Hermes**) without burning through rolling quotas, bloating context windows, or losing work mid-task.

> **Read-Only Reference Rule:** Treat `PoweredUpLabs/ai-dev-playbook` as **read-only** unless you intentionally fork or clone it to customize your own Playbook copy. **Never build your app inside this repo**—always point your AI at this Playbook as a reference, migrate only the lean customized starter files into **your own target repo**, and then detach or uninstall the temporary Playbook folder so it never interferes with your actual project.

## Quick Terms Upfront

* **AI Harness:** The app or runtime around an AI model that handles permissions, file edits, diffs, tool calls, and session state.
* **IDE (Integrated Development Environment):** Your visual coding workspace (such as Cursor or VS Code) combining a code editor, build/test runners, debugging tools, and extensions in one place.

## How It Works (30-Second Summary)

* **Zero-Clone Start (Read-Only Reference → Migrate → Clean Up):** You do not need to clone this repo first. Point your AI harness at this public Playbook (or drop it into a temporary `.ai-dev-playbook/` folder inside your own repo), let your AI migrate the tailored starter files into **your target repo**, and then detach or uninstall the Playbook copy so zero clutter stays behind.
* **Chained Atomic Micro-Tasks:** Agents execute **tiny micro-tasks** (1–2 files each), passing a build/test gate, committing & pushing, checking `[x]` in `TASKS.md`, and updating a `<= 15`-line `HANDOFF.md` after every task—then **chaining immediately into the next micro-task back-to-back** until the queue finishes, a blocker needs your input, or the session hits a 5-hour usage wall.
* **5-Hour Quota-Reset Resume Timer:** Arm a 5-hour timer (reset at the top of a new quota cycle) solely to restart the micro-task chain cleanly in a fresh conversation if an active chain ran out of usage and stopped.
* **Ultra-Low Prefill:** Specs are saved once as `SPEC.md` and sliced into `<= 50`-line task briefs (`docs/tasks/X.Y.md`). Global rules and project `AGENTS.md` stay razor-thin.

> **New to coding or stuck on a term?** If you ever get confused by a term, step, or setup question, just ask your AI: ***"What does that mean?"*** — it will pause, explain it in plain English using [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md), and wait until you're ready to continue.

## First Steps by Harness (Cloud, Desktop, CLI & IDE)

See [AI-Agnostic Harnesses, Model Routing & Handoffs](./03-workflows/01-ai-harnesses-and-routing.md) for rule placement, read-only vs. temporary drop-in workflows, and model routing details.

| Provider / Ecosystem | Web / Cloud | Desktop App | CLI / Terminal | IDE / Editor |
| :--- | :--- | :--- | :--- | :--- |
| **Google Antigravity** | Attach the Playbook (read-only) + your target repo in Remote Projects; detach the Playbook after setup. | Antigravity Desktop app with multi-session orchestration; attach Playbook + your target repo. | `agy` TUI for SSH/local runs; keep `AGENTS.md` & `.antigravityignore` at your repo root. | Editor-integrated agent panel sharing workspace rules. |
| **Claude (Anthropic)** | Cloud session continuation for long-running work. | Claude Desktop (**Code** tab, diffs, browser pane, parallel sessions). | Claude Code CLI in your target repo; point `CLAUDE.md` to `AGENTS.md`. | VS Code / IDE extension + terminal mode. |
| **OpenAI Codex** | Codex Web cloud workspaces & PR reviews. | Codex desktop app; attach Playbook (read-only) + target repo. | `codex` CLI; answer setup questions before slicing `docs/tasks/`. | Codex IDE extension (VS Code, Cursor, Windsurf). |
| **Cursor** | Background/cloud flows where supported. | — | `cursor-agent` for scripts & CI. | Cursor IDE & Composer (`Cmd/Ctrl+I`); reference the Playbook URL or temporary `.ai-dev-playbook/`. |
| **Hermes / Local** | Optional API fallback. | Local/NAS-hosted runtime & dashboards. | CLI/daemon + MCP bridges (GitHub, Anytype, Home Assistant). | Connected via MCP/rules alongside your primary editor. |

## What's Inside This Playbook

| File / Folder | Purpose |
| :--- | :--- |
| [`README.md`](./README.md) | Quick overview, read-only & uninstall guide, AI Harness & IDE definitions, onboarding prompt, and beginner check-in prompts. |
| [`00-index-and-philosophy.md`](./00-index-and-philosophy.md) | Core principles, repository map, and deprecations. |
| [`00-walkthrough-guide.md`](./00-walkthrough-guide.md) | Chronological guide across setup, scoping, and shipping. |
| [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md) | Beginner-friendly definitions for AI Harness, IDE, TUI, BYOK, API, MCP, Frontend, Backend, CRDT, SDK, and QA. |
| [`01-global-setup/`](./01-global-setup/01-global-rules.md) | [Global Rules](./01-global-setup/01-global-rules.md), [GitHub & Reusable CI Standards](./01-global-setup/02-github-and-ci.md), [Quota Optimization & Usage Monitors](./01-global-setup/03-quota-and-monitors.md), and [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md). |
| [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md) | [Creating a Project Spec (`SPEC.md`) Guide](./02-project-templates/00-creating-a-project-spec.md), [Starter Repo Kit](./02-project-templates/01-starter-repo-kit.md), [Base Dewey Codes & Versioning](./02-project-templates/02-dewey-codes-and-versioning.md), [Decision Queue, ADR & Multi-Stack QA](./02-project-templates/03-decisions-adr-and-qa.md), [Base Tech Stacks](./02-project-templates/04-base-tech-stacks.md), [SDK-First Development](./02-project-templates/05-sdk-first-dev.md), and [App Architecture & Scaffolding](./02-project-templates/06-architecture-and-scaffolding.md). |
| [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | [AI-Agnostic Harnesses & Model Routing](./03-workflows/01-ai-harnesses-and-routing.md), [Chained Micro-Tasks & 5-Hour Resume Timer](./03-workflows/02-cloud-automation-and-bootstrap.md), [Design-Driven Development](./03-workflows/03-design-driven-dev.md), and [Compile, Host & Deploy Playbook](./03-workflows/04-compile-host-deploy.md). |

## Feed Your AI This Prompt (Upload a Spec OR Describe Your App)

Point your AI at `https://github.com/PoweredUpLabs/ai-dev-playbook` (or attach it read-only alongside your own target repo) and paste the prompt below:

```text
Read the Playbook documents from `PoweredUpLabs/ai-dev-playbook` (`00-*.md`, `01-global-setup/`, `02-project-templates/`, and `03-workflows/`, including `02-project-templates/00-creating-a-project-spec.md` and `02-project-templates/04-base-tech-stacks.md`).

- **Plain-English Help Anytime:** Remind me that if I ever get confused by a term, step, or setup question, I can simply ask "What does that mean?" at any point. Whenever I ask that, pause, explain it in plain English using `00-tech-and-ai-glossary.md`, and remind me I can ask "What does that mean?" anytime before continuing.

0. Read-Only Playbook Guardrail (Mandatory):
   - Treat `PoweredUpLabs/ai-dev-playbook` as STRICTLY READ-ONLY unless I explicitly tell you I forked or cloned it to edit the Playbook itself.
   - NEVER write my app code, `SPEC.md`, `TASKS.md`, or commits inside `ai-dev-playbook`. All generated files belong strictly inside my own target project repository.
   - If this harness needs a local copy of the Playbook to read it, pull it into a temporary `.ai-dev-playbook/` folder inside my target repo, migrate only my customized starter files into my repo root, and remove `.ai-dev-playbook/` once setup is confirmed.

1. Give me a concise, plain-English summary of this Playbook, what an AI harness and IDE are, and how its low-prefill, chained atomic-task workflow works. If I am new to GitHub, briefly explain branches, commits, PRs, merges, and GitHub Projects from `01-global-setup/04-github-basics-and-kanban.md` (plus terms from `00-tech-and-ai-glossary.md`).
2. Target Repo Check: Ask which GitHub repo (or new repo) I want to build in, and whether it is already attached or cloned locally. Never build inside `ai-dev-playbook`; if I need a brand-new repo or cloud-to-cloud setup, walk me through the exact steps for my harness (Antigravity Web/Desktop/CLI/IDE, Claude Code, Codex, Cursor, or Hermes).
3. Spec Intake (Choose Path A or Path B):
   - Path A (Spec Uploaded/Attached): Normalize my attached spec into a clean `SPEC.md` draft in my target repo and flag any missing details.
   - Path B (No Spec Yet): Ask me to describe what I want to build in plain English, save my raw notes to `NOTES.md`, and draft `SPEC.md` with me using `02-project-templates/00-creating-a-project-spec.md`.
4. Tech Stack Recommendation (Plain-English): Using `02-project-templates/04-base-tech-stacks.md`, give plain-English descriptions of the relevant app types and propose 1 Primary Stack + 1–2 Alternatives (including cross-platform options beyond Rust) with pros, cons, and when to choose each.
5. Setup Questionnaire: Confirm my chosen stack, testing framework, local IANA timezone (`CRON_TZ`) for the 5-hour resume timer, GitHub default branch (default: `main`), AI harnesses & rule placement (`03-workflows/01-ai-harnesses-and-routing.md`), Kanban/PM tool (default: GitHub Projects), and optional modules.
6. Migrate & Clean Up: Wait for my confirmation on `SPEC.md` and the setup answers before migrating/generating `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, `docs/tasks/`, and automation configs into my target repo. Once confirmed and committed to my target repo, remind me to detach `PoweredUpLabs/ai-dev-playbook` (or delete any temporary `.ai-dev-playbook/` folder) so it never interferes with my project.
```

## Quick Cloud-to-Cloud Drop-In & Clean Uninstall

You have two clean ways to pull this Playbook into a new project without cluttering your repo:

* **Option A — Read-Only Attach / URL Reference (Recommended for Cloud Harnesses):** Attach `PoweredUpLabs/ai-dev-playbook` as a read-only reference alongside your own repo (or paste `https://github.com/PoweredUpLabs/ai-dev-playbook` into your prompt), run the prompt above to generate your customized files into your target repo, and then **detach/remove** `ai-dev-playbook` from your workspace once setup is complete.
* **Option B — Temporary Drop-In Folder (`.ai-dev-playbook/`) + One-Prompt Uninstall:** If your harness only sees one repo at a time and you want to pull the Playbook in without manually cloning it separately, ask your AI to drop it into a temporary folder (or run the 1-line command below inside your target repo):

```bash
git clone --depth=1 https://github.com/PoweredUpLabs/ai-dev-playbook.git .ai-dev-playbook && rm -rf .ai-dev-playbook/.git
```

Once your AI has migrated your tailored `SPEC.md`, `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, and `docs/tasks/` into your own repo root, paste this **Uninstall / Cleanup Prompt** (or run `rm -rf .ai-dev-playbook`):

```text
Uninstall the temporary AI Development Playbook copy from this repo:
1. Verify my generated project files (`SPEC.md`, `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, `docs/tasks/`) are present and cleanly committed in my own repo.
2. Delete the temporary `.ai-dev-playbook/` folder (if present) and make sure it is not tracked in Git.
3. Confirm `git status` is clean, remind me to detach `PoweredUpLabs/ai-dev-playbook` from my cloud workspace if attached, and tell me our exact next task from `TASKS.md`.
```

## Confused, Stuck, or Agent Sitting Idle? Just Ask Your AI!

You never need to guess what a term means or wait silently if the agent pauses. Talk to your AI freely—it is always okay to ask for plain-English explanations, a status update, or what to do next:

* **Confused by a word, command, or step?**
  * `"What does that mean? Explain it to me in plain English."`
  * `"Why are we doing this step, and what are my options?"`
* **Need a status update or notice the agent sitting idle?**
  * `"Where are we at and what's the next step according to the Dev-playbook?"`
  * `"Do you need anything from me? What's the next step?"`
  * `"What's our current status, and are we ready to keep chaining the next tasks?"`
* **Want a quick Playbook compliance check?**
  * `"Does everything follow the dev-playbook so far?"`
