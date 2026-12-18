# AI-Agnostic Harnesses, Model Routing & Handoffs

This Playbook is **100% AI-agnostic**. Because project state lives in plain files (`AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `docs/tasks/X.Y.md`), you can start without cloning a repo first and hand off cleanly across harnesses.

## 1. Zero-Clone First Steps by Harness

| Harness | First Steps (Before Any Repo Clone) | Global & Project Rule Placement | Getting Started Flow |
| :--- | :--- | :--- | :--- |
| **Claude Code** | Open your target or Playbook folder in terminal; attach/paste your spec draft (or describe your app). | `~/.claude/CLAUDE.md` (global) + repo `CLAUDE.md` pointer to `AGENTS.md`. | Run the [`README.md`](../README.md) prompt; ask it to draft [`SPEC.md`](../02-project-templates/00-creating-a-project-spec.md) (Path B) or normalize your upload (Path A). |
| **Cursor IDE** | Open the folder in Composer (`Cmd/Ctrl+I`); `@`-tag the Playbook [`README.md`](../README.md) and any attached spec. | Cursor User Rules + scoped `.cursor/rules/*.mdc` + `.cursorignore`. | Paste the [`README.md`](../README.md) prompt; confirm `SPEC.md` before generating `TASKS.md`. |
| **Antigravity (Web / CLI)** | Create a Remote Project; attach the Playbook + spec/repo (or Drive folder). | Global Instructions + repo `AGENTS.md` + `.antigravityignore`. | Paste the [`README.md`](../README.md) prompt; use `New conversation each run` for scheduled crons. |
| **Codex (CLI / Cloud)** | Open a cloud/local workspace with the Playbook and spec attached. | `~/.codex/AGENTS.md` + repo `AGENTS.md`. | Paste the [`README.md`](../README.md) prompt; answer setup questions before slicing `docs/tasks/`. |
| **Grok / Grok Bot** | Paste Playbook summaries + your app idea or attached spec. | System/custom instructions + repo `AGENTS.md`. | Use for fast scoping, [`SPEC.md`](../02-project-templates/00-creating-a-project-spec.md) drafting, and issue/triage prep. |
| **Hermes Agent** | Connect local workspace + MCP tools (GitHub, Anytype, Home Assistant) and load the Playbook. | Hermes persona/MCP config + repo `AGENTS.md`. | Best for $0/local PM triage, `TASKS.md`/`HANDOFF.md` updates, and background ops. |

## 2. Model Routing Matrix

* **Tier 1 (Primary Builder):** Gemini 4 Neon, Claude Sonnet, GPT/Codex, or large local coding models (e.g., Qwen-Coder / Kimi).
* **Tier 2 (Heavy Architecture / Math):** Orchestrator/Carbon, Claude Opus, high-reasoning Codex, or heavy local MoE.
* **Tier 3 (Fast / Lightweight):** Hydrogen, Haiku, Grok Fast, or compact local models (e.g., Gemma 4 `e4b`/`12b`) for lint, constants, and handoff notes.
* **Tier 4 (Ops, PM & Memory):** Hermes + local models for issue triage, MCP sync, and docs.

## 3. Universal Adapter & Threading Rules

* Keep **one** `AGENTS.md` (`<= 40` lines) as the source of truth; point `CLAUDE.md` and scoped `.cursor/rules` to it.
* Use **fresh threads** for scheduled/unattended runs; keep **pinned per-model threads** during active tuning (never swap models mid-thread).
