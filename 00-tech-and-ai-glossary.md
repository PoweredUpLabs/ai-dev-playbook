# Plain-English Tech & AI Glossary (Terms Legend)

New to coding, GitHub, AI harnesses, design systems, QA testing, or AI agents? Start with **Part 1** for everyday essentials and use **Part 2** as an on-demand reference.

## Part 1: Essential Basics

| Term / Acronym | Plain-English Meaning | Why It Matters Here |
| :--- | :--- | :--- |
| **AI Harness** | The app or runtime around an AI model that handles permissions, file edits, diffs, tool calls, and session state. | Models are the engine; the harness is the cockpit (Antigravity, Claude Code, Codex, Cursor, Hermes). |
| **IDE** *(Integrated Development Environment)* | Your visual coding workspace (e.g., Cursor, VS Code) combining a code editor, build/test runners, debugger, and extensions. | Gives you visual diffs, file trees, and inline AI edits in one window. |
| **TUI** *(Terminal User Interface)* | A keyboard-driven, text-based interactive app inside your terminal (e.g., `agy` CLI). | Low overhead for SSH/NAS sessions without a heavy GUI. |
| **Remote Agent vs. Remote Control** | **Remote Agents** run tasks in cloud/remote workspaces; **Remote Control** lets you steer or check in on sessions from another device. | Keeps background work moving even when your laptop is asleep. |
| **BYOK** *(Bring Your Own Key)* | Plugging your own API key or developer credits into a tool or harness instead of relying only on a built-in login. | Lets you connect credit-backed APIs to tools like Hermes where supported. |
| **Frontend & Backend** | **Frontend** is what users see and click; **Backend** is the behind-the-scenes logic, rules, and data storage. | Separating them prevents UI rewrites from breaking business logic. |
| **API** *(Application Programming Interface)* | A structured messenger that lets apps or components request data or trigger actions from one another. | Connects UI shells, services, and external tools cleanly. |
| **MCP** *(Model Context Protocol)* | A plug-in standard letting AI agents connect to external tools (GitHub, files, databases, Home Assistant). | Disable unused MCP servers so they don't bloat prefill. |
| **SDK** *(Software Development Kit)* | A packaged set of contracts, templates, and helpers for building extensions or apps on top of a platform. | Supports "Customer #0" dogfooding and third-party plugins. |
| **Local-First & CRDT** | **Local-First** saves and runs on your device first (works offline); **CRDT** (*Conflict-free Replicated Data Type*) lets offline edits merge safely without overwrites. | Fast startup and resilient multi-device sync. |
| **QA** *(Quality Assurance)* | Automated and manual checks (build gates, unit/integration/E2E tests) that verify code works before shipping. | Prevents broken commits and regressions. |

## Part 2: Extended Reference

* **Git / GitHub / Repo / Branch / Commit / PR / Merge:** Version-control building blocks covered in [GitHub Basics, Kanban & Project Management](./01-global-setup/04-github-basics-and-kanban.md).
* **Prefill & Prompt Cache:** Input context sent per turn; cache discounts repeat active turns, while model swaps or long gaps can invalidate it.
* **Docker / PaaS / Self-Hosted:** Containerized packaging and deployment targets (Cloudflare Pages, Vercel, Railway, Fly.io, Coolify, Dokploy).
