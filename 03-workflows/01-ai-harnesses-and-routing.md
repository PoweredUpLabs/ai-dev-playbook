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

## 2. Zero-Clone Start & Local Cloning

* **Zero-Clone:** Attach the Playbook + spec/repo in web/desktop workspaces first to draft `SPEC.md` and confirm setup options.
* **Local Clone:** `git clone https://github.com/PoweredUpLabs/ai-dev-playbook.git` downloads files and Git history locally for CLI/IDE workflows and `git pull`/`git push`.

## 3. Model Routing & Threading Rules

* Route heavy architecture/math to top reasoning tiers, routine builds to primary coding tiers, small edits/lint to fast tiers, and PM/MCP triage to local/low-cost workers.
* Never swap models mid-thread during active tuning; hand off across harnesses via Git commits + `HANDOFF.md`.
