# AI Development Playbook — Getting Started

A lightweight, **tech-stack-agnostic** agile development cycle for building software with AI coding agents (**Antigravity** across Web, Desktop, CLI, and IDE; **Claude Code**; **Codex**; **Cursor**; **Grok / Grok Bot**; and local **Ollama / Hermes**) with formal CI/CD pipelines, GitHub Projects Kanban tracking, mandatory periodic QA review gates, and low-prefill micro-task chaining.

> **Read-Only Reference Rule:** Treat `PoweredUpLabs/ai-dev-playbook` as **read-only** unless you intentionally fork or clone it to customize your own Playbook copy. **Never build your app inside this repo**—always point your AI at this Playbook as a reference, migrate only the lean customized starter files into **your own target repo**, and then detach or uninstall the temporary Playbook folder so it never interferes with your actual project.

## Quick Terms Upfront

* **AI Harness:** The app or runtime around an AI model that handles permissions, file edits, diffs, tool calls, and session state.
* **IDE (Integrated Development Environment):** Your visual coding workspace (such as Cursor or VS Code) combining a code editor, build/test runners, debugging tools, and extensions in one place.

## The Agile Dev Cycle (Stage 0 → Stage 6)

Every project follows **7 ordered stages** tracked directly in `HANDOFF.md` (`Current Dev-Cycle Stage`). Because every stage has a clear **Validation Gate** before moving on—including a mandatory **Stage 3 Pre-Dev CI/CD & Smoke Gate** *before* feature coding starts and **Stage 5 Periodic QA Review Gates**—you or your AI can always check `HANDOFF.md` + `TASKS.md` and know *exactly* where you are and what comes next.

| Stage | Phase | Key Actions | Mandatory Gate Before Next Stage |
| :--- | :--- | :--- | :--- |
| **Stage 0** | **Intake & Machine Prep** | Confirm target repo (Playbook stays read-only), install Global Rules ([`01-global-rules.md`](./01-global-setup/01-global-rules.md)) & quota monitor ([`03-quota-and-monitors.md`](./01-global-setup/03-quota-and-monitors.md)). | Target repo ready; AI knows your harness & timezone. |
| **Stage 1** | **Spec & Architecture Lock** | Draft `SPEC.md` ([`00-creating-a-project-spec.md`](./02-project-templates/00-creating-a-project-spec.md)), choose stack ([`04-base-tech-stacks.md`](./02-project-templates/04-base-tech-stacks.md)), lock Frontend/Backend boundaries ([`06-architecture-and-scaffolding.md`](./02-project-templates/06-architecture-and-scaffolding.md)). | Human confirms `SPEC.md`, stack, and build/test commands. |
| **Stage 2** | **Plan, Kanban & Task Slicing** | Create GitHub Projects Kanban board (`Backlog` → `Ready` → `In Progress` → `In Review / QA` → `Done`, [`04-github-basics-and-kanban.md`](./01-global-setup/04-github-basics-and-kanban.md)), seed GitHub Issues, slice `docs/tasks/X.Y.md`, generate `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, and ignore files ([`01-starter-repo-kit.md`](./02-project-templates/01-starter-repo-kit.md)). | Tasks in `TASKS.md` + Kanban (`Ready`); temporary `.ai-dev-playbook/` removed/detached. |
| **Stage 3** | **Pre-Dev CI/CD & Smoke Gate** | Wire formal GitHub Actions CI ([`02-github-and-ci.md`](./01-global-setup/02-github-and-ci.md)), protect `main`, scaffold minimal empty app shell + `@core` smoke test ([`03-decisions-adr-and-qa.md`](./02-project-templates/03-decisions-adr-and-qa.md)). | **Green CI run on GitHub** + `@core` smoke passes + Kanban auto-close verified *before* feature coding begins. |
| **Stage 4** | **Active Dev (Chained Micro-Tasks)** | Execute unchecked `[ ]` micro-tasks back-to-back (build/test gate → commit with `Closes #N` → push → check `[x]` → update `HANDOFF.md`); 5-hour resume timer restarts the chain if a usage wall hits ([`02-cloud-automation-and-bootstrap.md`](./03-workflows/02-cloud-automation-and-bootstrap.md)). | Milestone tasks `[x]` and passing CI until the next `QA-X` gate row. |
| **Stage 5** | **Periodic QA Review Gate** | Pause chaining at every milestone (or every 3–5 micro-tasks) for full unit/integration/E2E/visual QA validation, spec audit, and bug triage (`In Review / QA`, [`03-decisions-adr-and-qa.md`](./02-project-templates/03-decisions-adr-and-qa.md)). | Zero failing tests/regressions + human sign-off to start next milestone (or Stage 6). |
| **Stage 6** | **Compile, Release & Deploy** | Stamp Dual-Track version (`vMAJOR.MINOR.PATCH` + `vYY.MM.DDbX`), run 6-point pre-deploy checklist, ship via CI/CD ([`04-compile-host-deploy.md`](./03-workflows/04-compile-host-deploy.md)), close Kanban milestone, and loop to Stage 1/2 for the next release. | Production build live, release tagged, rollback verified. |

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
| [`README.md`](./README.md) | 7-stage Agile Dev Cycle map, read-only & uninstall guide, AI Harness & IDE definitions, onboarding prompt, and beginner check-in prompts. |
| [`00-index-and-philosophy.md`](./00-index-and-philosophy.md) | Core principles, repository map, and deprecations. |
| [`00-walkthrough-guide.md`](./00-walkthrough-guide.md) | Full stage-by-stage walkthrough (`Stage 0` → `Stage 6`) with entry criteria, step-by-step checklists, and exit validation gates. |
| [`00-tech-and-ai-glossary.md`](./00-tech-and-ai-glossary.md) | Beginner-friendly definitions for AI Harness, IDE, TUI, BYOK, API, MCP, Frontend, Backend, CRDT, SDK, and QA. |
| [`01-global-setup/`](./01-global-setup/01-global-rules.md) | [Global Rules](./01-global-setup/01-global-rules.md), [GitHub & Reusable CI Standards](./01-global-setup/02-github-and-ci.md), [Quota Optimization & Usage Monitors](./01-global-setup/03-quota-and-monitors.md), and [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md). |
| [`02-project-templates/`](./02-project-templates/00-creating-a-project-spec.md) | [Creating a Project Spec (`SPEC.md`) Guide](./02-project-templates/00-creating-a-project-spec.md), [Starter Repo Kit](./02-project-templates/01-starter-repo-kit.md), [Base Dewey Codes & Versioning](./02-project-templates/02-dewey-codes-and-versioning.md), [Decision Queue, ADR & Multi-Stack QA](./02-project-templates/03-decisions-adr-and-qa.md), [Base Tech Stacks](./02-project-templates/04-base-tech-stacks.md), [SDK-First Development](./02-project-templates/05-sdk-first-dev.md), and [App Architecture & Scaffolding](./02-project-templates/06-architecture-and-scaffolding.md). |
| [`03-workflows/`](./03-workflows/01-ai-harnesses-and-routing.md) | [AI-Agnostic Harnesses & Model Routing](./03-workflows/01-ai-harnesses-and-routing.md), [Chained Micro-Tasks & 5-Hour Resume Timer](./03-workflows/02-cloud-automation-and-bootstrap.md), [Design-Driven Development](./03-workflows/03-design-driven-dev.md), and [Compile, Host & Deploy Playbook](./03-workflows/04-compile-host-deploy.md). |

## Feed Your AI This Prompt (Upload a Spec OR Describe Your App)

Point your AI at `https://github.com/PoweredUpLabs/ai-dev-playbook` (or attach it read-only alongside your own target repo) and paste the prompt below:

```text
Read the Playbook documents from `PoweredUpLabs/ai-dev-playbook` (`00-*.md`, `01-global-setup/`, `02-project-templates/`, and `03-workflows/`, including `00-walkthrough-guide.md`, `02-project-templates/00-creating-a-project-spec.md`, and `02-project-templates/04-base-tech-stacks.md`).

- **Plain-English Help Anytime:** Remind me that if I ever get confused by a term, step, or setup question, I can simply ask "What does that mean?" at any point. Whenever I ask that, pause, explain it in plain English using `00-tech-and-ai-glossary.md`, and remind me I can ask "What does that mean?" anytime before continuing.
- **Stage Tracking Rule:** Follow the 7-stage Agile Dev Cycle (`Stage 0` through `Stage 6` in `00-walkthrough-guide.md`) in order and always keep `Current Dev-Cycle Stage` updated in `HANDOFF.md` so whenever I ask "Where are we at?", you can state our exact Stage, completed gate, and next step immediately.

0. Read-Only Playbook Guardrail (Mandatory):
   - Treat `PoweredUpLabs/ai-dev-playbook` as STRICTLY READ-ONLY unless I explicitly tell you I forked or cloned it to edit the Playbook itself.
   - NEVER write my app code, `SPEC.md`, `TASKS.md`, or commits inside `ai-dev-playbook`. All generated files belong strictly inside my own target project repository.
   - If this harness needs a local copy of the Playbook to read it, pull it into a temporary `.ai-dev-playbook/` folder inside my target repo (ignored in `.gitignore` & `.antigravityignore`), migrate only my customized starter files into my repo root, and remove `.ai-dev-playbook/` once setup is confirmed.

1. Stage 0 (Orientation & Target Repo): Give me a concise, plain-English summary of the 7-stage Agile Dev Cycle, what an AI harness and IDE are, and ask which GitHub repo (or new repo) I want to build in. If I am new to GitHub, briefly explain branches, commits, PRs, merges, and GitHub Projects from `01-global-setup/04-github-basics-and-kanban.md`.
2. Stage 1 (Spec & Stack Lock):
   - Spec Intake: Either normalize my attached spec into `SPEC.md` (Path A) or ask me to describe my app in plain English, save raw notes to `NOTES.md`, and draft `SPEC.md` using `02-project-templates/00-creating-a-project-spec.md` (Path B).
   - Tech Stack: Using `02-project-templates/04-base-tech-stacks.md`, propose 1 Primary Stack + 1–2 Alternatives (with pros/cons) and confirm my build/test commands, local IANA timezone (`CRON_TZ`) for the 5-hour resume timer, default branch (`main`), AI harnesses (`03-workflows/01-ai-harnesses-and-routing.md`), Kanban tool (default: GitHub Projects), and optional modules.
3. Wait for my confirmation on `SPEC.md` and setup choices before moving to Stage 2.
4. Stage 2 (Plan, Kanban & Task Slicing): Set up GitHub Projects Kanban (`Backlog` -> `Ready` -> `In Progress` -> `In Review / QA` -> `Done`), create GitHub Issues for tasks, generate `AGENTS.md`, `TASKS.md` (with Issue IDs + Stage 3 Pre-Dev row + Stage 5 `QA-X` Periodic QA Review Gate rows), `HANDOFF.md`, `.antigravityignore`/`.gitignore` (ignoring `.ai-dev-playbook/`), and `<= 50`-line `docs/tasks/X.Y.md` briefs. Then clean up any temporary `.ai-dev-playbook/` folder and remind me to detach the Playbook repo.
5. Stage 3 (Pre-Dev CI/CD & Smoke Checkpoint — Mandatory Before Feature Coding): Wire formal GitHub Actions CI (`01-global-setup/02-github-and-ci.md`), branch protection on `main`, minimal empty app shell, and `@core` smoke test (`02-project-templates/03-decisions-adr-and-qa.md`). Confirm CI is green on GitHub before starting Stage 4 chained micro-tasks.
6. Stage 4 & Stage 5 (Chain & Periodic QA Gates): Chain micro-tasks back-to-back with per-task commits (`Closes #<issue>`) and `HANDOFF.md` updates, pausing at every `QA-X` Periodic QA Review Gate row for full validation and human sign-off before the next milestone or Stage 6 deploy.
```

## Quick Cloud-to-Cloud Drop-In & Clean Uninstall

You have two clean ways to pull this Playbook into a new project without cluttering your repo:

* **Option A — Read-Only Attach / URL Reference (Recommended for Cloud Harnesses):** Attach `PoweredUpLabs/ai-dev-playbook` as a read-only reference alongside your own repo (or paste `https://github.com/PoweredUpLabs/ai-dev-playbook` into your prompt), run the prompt above to generate your customized files into your target repo, and then **detach/remove** `ai-dev-playbook` from your workspace once setup is complete.
* **Option B — Temporary Drop-In Folder (`.ai-dev-playbook/`) + One-Prompt Uninstall:** If your harness only sees one repo at a time and you want to pull the Playbook in without manually cloning it separately, ask your AI to drop it into a temporary folder (already excluded by the Starter Repo Kit's `.gitignore` and `.antigravityignore` templates):

```bash
git clone --depth=1 https://github.com/PoweredUpLabs/ai-dev-playbook.git .ai-dev-playbook && rm -rf .ai-dev-playbook/.git
```

Once your AI has migrated your tailored `SPEC.md`, `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, and `docs/tasks/` into your own repo root, paste this **Uninstall / Cleanup Prompt** (or run `rm -rf .ai-dev-playbook`):

```text
Uninstall the temporary AI Development Playbook copy from this repo:
1. Verify my generated project files (`SPEC.md`, `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, `docs/tasks/`) are present and cleanly committed in my own repo.
2. Delete the temporary `.ai-dev-playbook/` folder (if present) and verify `.ai-dev-playbook/` is listed in `.gitignore` and `.antigravityignore`.
3. Confirm `git status` is clean, remind me to detach `PoweredUpLabs/ai-dev-playbook` from my cloud workspace if attached, and tell me our current Dev-Cycle Stage and exact next task from `HANDOFF.md` / `TASKS.md`.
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
