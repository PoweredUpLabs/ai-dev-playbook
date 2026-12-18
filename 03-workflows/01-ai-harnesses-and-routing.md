# AI-Agnostic Harnesses, Model Routing & Handoffs

This Playbook is **100% AI-agnostic**. An **AI harness** is the app or runtime wrapped around a model that manages permissions, file edits, diffs, tool calls, and sessions—distinct from an **IDE** (a visual coding workspace combining editor, build/test, debugger, and extensions).

## 1. Harness Coverage Matrix (Cloud, Desktop, CLI & IDE)

| Provider / Ecosystem | Web / Cloud | Desktop App | CLI / Terminal | IDE / Editor | Rule / Config Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google Antigravity** | Web app & Remote Agents (`antigravity.google`) | Antigravity Desktop app | `agy` TUI (`~/.local/bin/agy`) | Editor-integrated agent panel | Keep `AGENTS.md` & `.antigravityignore` at repo root; use fresh threads for crons. |
| **Claude (Anthropic)** | Cloud continuation | Claude Desktop (**Code** tab, diffs, browser pane) | Claude Code CLI | VS Code / IDE extension | `~/.claude/CLAUDE.md` (global) + repo `CLAUDE.md` pointer to `AGENTS.md`. |
| **OpenAI Codex** | Codex Web workspaces & PRs | Codex desktop app | `codex` CLI | Codex IDE extension | `~/.codex/AGENTS.md` + repo `AGENTS.md`. |
| **Cursor** | Background/cloud flows | — | `cursor-agent` | Cursor IDE & Composer | User Rules + scoped `.cursor/rules/*.mdc` + `.cursorignore`. |
| **Hermes / Local** | Optional API fallback | Local/NAS runtime & dashboards | CLI/daemon + MCP bridges | MCP-linked to IDE | Keep one lean `AGENTS.md`; use local models (e.g., Qwen, Kimi, Gemma) for PM/ops. |

## 2. Read-Only Reference, Temporary Drop-In & Clean Uninstall

* **Read-Only Default (Never Build Inside This Repo):** Treat `PoweredUpLabs/ai-dev-playbook` as strictly read-only. Always point your AI at it as a reference, migrate only your tailored starter files (`SPEC.md`, `AGENTS.md`, `TASKS.md`, `HANDOFF.md`, `.antigravityignore`, `docs/tasks/`) into **your own target repository**, and then detach `ai-dev-playbook` from your cloud workspace so it never interferes with your project.
* **Temporary Drop-In (Single-Repo Harnesses):** If your harness can only read one repo at a time, drop a temporary copy into `.ai-dev-playbook/` (`git clone --depth=1 https://github.com/PoweredUpLabs/ai-dev-playbook.git .ai-dev-playbook && rm -rf .ai-dev-playbook/.git`), run the onboarding prompt to migrate your starter files into your repo root, and then run the **Uninstall / Cleanup Prompt** in [`README.md`](../README.md) (or `rm -rf .ai-dev-playbook`) to remove it cleanly.
* **Fork / Local Clone (Only to Edit the Playbook):** Only fork or `git clone https://github.com/PoweredUpLabs/ai-dev-playbook.git` if you want your own editable copy of the Playbook itself.

## 3. Model Routing & Threading Rules

* Route heavy architecture/math to top reasoning tiers, routine builds to primary coding tiers, small edits/lint to fast tiers, and PM/MCP triage to local/low-cost workers.
* Never swap models mid-thread during active tuning; hand off across harnesses via Git commits + `HANDOFF.md`.
