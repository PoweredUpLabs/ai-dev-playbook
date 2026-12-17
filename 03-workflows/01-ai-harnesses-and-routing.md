# AI-Agnostic Harnesses, Model Routing & Multi-Model Handoffs

This Playbook is **100% AI-agnostic**. Because all project state lives in plain Git files (`AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `docs/tasks/X.Y.md`), you can run the exact same low-prefill, atomic-task workflow in **any** coding harness—or combine multiple harnesses and local models in one pipeline without vendor lock-in.

## 1. Supported AI Harnesses: Roles, Purpose & Rule Locations

Every AI platform reads instructions slightly differently. Use this map to plug the Playbook into your preferred harness (or mix several together):

| AI Harness / Platform | Primary Purpose & Best Role | Models Supported | Where Global / Project Rules Live | How to Run the Getting Started Prompt |
| :--- | :--- | :--- | :--- | :--- |
| **Google Antigravity (`agy` / Web)** | Cloud sandboxes, 6-hour unattended `/automation` crons, `/browser` visual WebGL/UI checks, and multi-step orchestration. | Gemini 4 Neon, Orchestrator/Carbon, Hydrogen + separate Claude bucket | Global Instructions + repo `AGENTS.md` + `.antigravityignore` | Attach Playbook folder or repo in Antigravity Web/CLI and paste the [`README.md`](../README.md) prompt. |
| **Claude / Claude Code (`claude`)** | Terminal-first deep architecture, strict TypeScript/Rust refactoring, complex math, and PR reviews. | Claude Sonnet / Opus | `~/.claude/CLAUDE.md` (Global) + repo `CLAUDE.md` (or symlink/pointer to `AGENTS.md`) | Run `claude` in the repo root and paste the README onboarding prompt (tell it to mirror rules into `CLAUDE.md` → `AGENTS.md`). |
| **Cursor IDE (`cursor` / `cursor-agent`)** | Interactive live coding, rapid UI/physics feel tuning, inline diffs, and headless CLI delegation (`cursor-agent`). | Claude, Gemini, GPT, Grok, Auto | Cursor User Rules (Global) + scoped `.cursor/rules/*.mdc` + `.cursorignore` | Open repo in Cursor Composer (`Cmd/Ctrl+I`), tag [`README.md`](../README.md), and paste the onboarding prompt. |
| **OpenAI Codex (CLI / Cloud)** | Asynchronous cloud sandbox PRs, parallel bug-fix tasks, and terminal-driven builds. | OpenAI Codex / GPT reasoning models | `~/.codex/AGENTS.md` (Global) + repo `AGENTS.md` | Launch Codex in the repo or cloud workspace and paste the README onboarding prompt. |
| **Grok / Grok Bot (xAI)** | Fast research, live web/X context lookups, architecture brainstorming, and lightweight bot/PKM automation (e.g., Anytype/task triage). | Grok models | System prompt / custom instructions + repo `AGENTS.md` | Paste the README prompt alongside your project goal to brainstorm stack, spec slices, and task briefs before coding. |
| **Hermes Agent (Nous Research)** | **Local-first 24/7 ops & product management:** procedural memory, MCP servers (Anytype, GitHub, Home Assistant), small backend/script tasks, and zero-cost background triage. | Local **Qwen** (e.g., Qwen2.5/3-Coder), **Kimi**, **Gemma 4**, Hermes via **Ollama / llama.cpp / InferSSD** + optional Cloud APIs | Hermes persona/system prompt + MCP config + repo `AGENTS.md` | Point Hermes at your repo + MCP tools and paste the README prompt to manage `TASKS.md`, `HANDOFF.md`, and background PM/sync jobs at $0 cloud quota. |

## 2. Model Routing Matrix (Right Tier for the Job)

Never burn heavy cloud reasoning quota on boilerplate, and never ask a small local model to solve complex multi-file concurrency or 3D quaternion math:

| Tier / Role | Cloud Options | Local / $0 Options (via Hermes + Ollama / InferSSD) | Best Assigned Tasks |
| :--- | :--- | :--- | :--- |
| **Tier 1 — Primary Builder** | Gemini 4 Neon, Claude Sonnet, GPT/Codex | Heavy MoE / 32B+ Qwen-Coder or Kimi (when local hardware supports it) | Feature scaffolding, UI/Slint/Three.js scenes, cameras, HUDs, API routes, standard CRUD. |
| **Tier 2 — Heavy Architect / Math** | Antigravity Orchestrator / Carbon, Claude Opus, o-series/Codex High | Deep reasoning local MoE via InferSSD | 3D quaternion physics, CRDT/sync protocols, tricky race conditions, initial spec slicing. |
| **Tier 3 — Fast / Lightweight** | Antigravity Hydrogen, Claude Haiku, Grok Fast | **Gemma 4 (`e4b` / `12b`)**, **Qwen-Coder 7B–14B**, **Kimi** lightweight | Procedural audio, `constants.ts` tweaks, lint/import fixes, writing `HANDOFF.md` / `TASKS.md` updates. |
| **Tier 4 — Ops, PM & Memory** | Grok Bot (web research), Cloud overflow bucket | **Hermes Agent + Gemma 4 / Qwen / Kimi** (local 24/7) | Product management, GitHub Issues/Kanban triage, Anytype MCP sync, release notes, social/stream copy, Home Assistant hooks. |

## 3. Universal Adapter Rule (Keep One Source of Truth)

If you use multiple tools on the same repo (for example, Antigravity Cloud + Cursor + Claude Code + Hermes), **do not duplicate your project rules in four different files**:

* Keep **one canonical `AGENTS.md`** (<= 40 lines) in the repository root as the single source of truth.
* Point secondary harness files directly at it — e.g., a 1-line `CLAUDE.md` (`Read and follow AGENTS.md.`), a lightweight `.cursor/rules/` pointer, or your Hermes repo prompt.
* Keep all active execution state in plain Git files (`TASKS.md`, `HANDOFF.md`, `docs/tasks/X.Y.md`) so any harness can pick up where another left off.

## 4. Two Threading Modes (Never Mix Them)

1. **Unattended Scheduled Runs (Cloud Crons / Background Workers):**
   * Always run in **`New conversation each run`**.
   * Prefills only ~1,500–3,000 tokens (`AGENTS.md` + 15-line `HANDOFF.md` + active `docs/tasks/X.Y.md` + `Allowed Files`).
2. **Active Interactive Sessions (Live Tuning):**
   * Keep **separate pinned threads per model/harness** so prompt caches stay warm during rapid back-to-back turns.
   * **Hard Rule:** Never switch models mid-thread (switching wipes 100% of the prompt cache). Pass state across harnesses via Git commits + `HANDOFF.md`.

## 5. Cross-Harness Handoff Protocols

### A. Cloud-to-Local Handoff (Antigravity / Codex Cloud <-> Cursor / Claude Code)

1. Cloud agent finishes sub-task `X.Y`, passes build/test gate, commits & pushes to `main`, and updates `HANDOFF.md`.
2. Locally, run `git pull` and open in **Cursor** or **Claude Code** for visual inspection, live feel tuning, or strict refactors.
3. Commit & push your changes + updated `HANDOFF.md` so the next automated run picks up cleanly.

### B. Local Multi-Agent Loop (Hermes + Coding CLI via Herdr `hc`)

On a local workstation or Linux NAS (e.g., Omarchy), run the **"Talk to One Agent"** topology using `herdr-core` (`hc`):

* **Pane 1 (`lead` — `agy`, `claude`, or `codex`):** Your single chat interface; plans milestones, dispatches scoped tasks via `hc send`, and reviews diffs.
* **Pane 2 (`dev` — `cursor-agent` or `claude`):** Executes targeted code edits and runs the build/test gate.
* **Pane 3 (`ops` — `hermes` running local Qwen / Kimi / Gemma 4):** Handles product management, Kanban/GitHub Issue triage (`gh`), Anytype MCP memory, and small backend/automation scripts at $0 cloud quota.
