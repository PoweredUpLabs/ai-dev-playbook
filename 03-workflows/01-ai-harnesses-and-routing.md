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
* Never swap models mid-thread during active tuning (preserves prompt cache and thread state); hand off across harnesses via Git commits plus **GitHub issue comments** on the completed ticket (see [Multi-Agent Swarm Handoffs](../01-global-setup/04-github-basics-and-kanban.md#6-multi-agent-swarm-handoffs-github-issue-comments-vs-handoffmd)). Use `HANDOFF.md` only when a single agent owns the repo.

## 4. Swarm Lane Routing & Model Tiering

Running multiple harnesses on one repo works when **lanes** are explicit, scopes do not overlap, and each thread stays on one model tier.

**Split lanes by harness and quota profile:**

| Lane role | Typical harness / tier | Scope |
| :--- | :--- | :--- |
| **Design / visuals** | High-quota cloud agent (e.g., Figma MCP, layout specs) | Mockups, tokens, copy—no app code unless a dedicated design branch. |
| **Parallel dev** | One agent per branch (`Claude`, `Cursor`, `Antigravity`, `Grokbot`, …) | 1–2 files or one atomic issue each; issue labels mark the lane. |
| **Coordinator / triage** | Fast or local model | Unblocks stalled issues, small fixes, CI nudges—fills gaps without stealing another lane’s files. |

**Model tiering per micro-task:**

* Pick the **smallest model** that still meets the task bar (reasoning depth, tool use, context size).
* **Do not change models inside an active thread**—start a fresh thread (or harness handoff) when you need a different tier.
* Document the chosen tier in the issue comment handoff so the next agent does not upshift blindly.

**Quota wall recovery (optional cron):**

Schedule a lightweight job (e.g., `0 */5 * * *` — every five hours) that **only** restarts agent chains that stopped at a quota/rate limit. Each restart should:

* Open a **new conversation** (clean context, no stale partial diffs).
* Read the latest **issue comment handoffs** and open issues for its lane label.
* Pick the next **unblocked** micro-task with non-overlapping file scope—never replay an in-progress branch another agent owns.
