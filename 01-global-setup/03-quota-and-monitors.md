# Quota Optimization & Usage Monitors

Engineering reference for context window mechanics, cache retention, Antigravity quota protection, and unified Linux/Windows usage monitoring tooling.

## 1. Context Window & Prompt Cache Economics

Understanding the billing mechanisms across Antigravity, Cursor, and Claude prevents mid-build work stoppages and maximizes available prompt cache efficiency.

* **Quota Limits Do Not Wipe Threads:** Reaching a 5-hour rolling threshold temporarily suspends request dispatch, but all conversation state and contextual history remain fully preserved.
* **Independent Quota Buckets:** Antigravity maintains isolated tracking pools for Gemini and Claude across 5-hour and weekly allocation windows. Quota status can be verified on demand using the `/usage` CLI command or the Web/Desktop client quota meter.
* **Cache Expiration on Long-Horizon Gaps:** LLM architectures re-transmit the entire conversation trajectory as input prefill with every interaction turn. Prompt caching discounts this prefill only during active cache windows (minutes). Following an extended session pause (such as a 6-hour cron gap), the cache turns cold, triggering full uncached billing on large historical context loads (e.g., 150K+ tokens).
* **Cache Invalidation via Mid-Thread Changes:** Changing target models (such as switching from Gemini 4 Neon to Carbon or Claude) or adjusting reasoning parameters inside an active thread drops 100% of the active prompt cache, forcing complete re-billing of the historical message tree.

## 2. Five Fixes to Stop Losing Antigravity Quota

1. **Enable Visual Quota Tracking:** Navigate to *Settings → Appearance → Advanced Settings → Context and quota indicator* to ensure real-time visibility into active token accumulation.
2. **Prune Unused MCP Integrations:** Deactivate MCP servers, tools, and unused skill plugins not strictly necessary for the active repository. Active tools inject schema definitions into every single prompt prefill phase.
3. **Configure Comprehensive Ignore Rules:** Maintain `.antigravityignore` to omit build artifacts and large reference trees like `node_modules/`, `dist/`, `target/`, `.git/`, unbounded root specs (`SPEC.md`), and historical task logs from continuous automated indexing.
4. **Decompose Requirements into Sub-50-Line Briefs:** Ingest primary architectural specs during initial setup to produce discrete deliverables in `docs/tasks/X.Y.md`. Running against scoped briefs (`AGENTS.md` + compact `HANDOFF.md` + single task brief) restricts input prefill to ~1,500–3,000 tokens per round, preventing 100K+ token surges.
5. **Enforce Deliberate Session Hygiene:**
   * `/clear`: Run following the completion of discrete units of work.
   * `/compact`: Execute to prune intermediate context in long-running sessions.
   * `/btw`: Direct ancillary side-queries outside the core conversation trace.
   * `/rewind`: Immediately discard unproductive debugging branches to restore clean context.

## 3. Unified AI Quota Monitors (Omarchy Linux & Windows)

Centralized tracking solutions across Antigravity, Cursor, Claude, and Grok ensure workload re-routing before hitting hard rate limits.

### Primary Cross-OS Standard: `ai-usagebar`

* **Repository:** [akitaonrails/ai-usagebar](https://github.com/akitaonrails/ai-usagebar) (Open-Source Rust)
* **Architecture & Role:** Acts as the native Rust status widget for Omarchy Quattro / Waybar environments, while providing dedicated native Windows binaries (`ai-usagebar-tray.exe` for system tray integration and `ai-usagebar-tui.exe` for terminal environments). This enables parity across Omarchy NAS nodes and Windows workstation environments.
* **Provider Support:** Antigravity CLI (`agy usage --json`), Claude, Codex, Grok, GitHub Copilot, OpenRouter, DeepSeek, Nous Research, and Cline.

### Tested Windows Taskbar / Tray Alternatives

| Tool | Format / License | Providers Covered | Best For |
| :--- | :--- | :--- | :--- |
| [**SGB Limit**](https://github.com/salihbyk/SGB-Limit) | MIT / Free (Native Windows WPF x64) | Antigravity, Cursor, Claude, Codex, Grok Bot, TRAE, OpenCode Go | Sleek native taskbar and Dynamic Island widget; queries Antigravity cloud quota independent of IDE process status. |
| [**Agent Island**](https://agent-island.dev/alternatives/codexbar/) | MIT / Free (Windows 10/11 & macOS) | Antigravity, Cursor, Claude Code, Codex, Grok | Real-time session state, user-turn notifications, threshold warnings, and weekly analytical summaries. |
| [**AiUsageTray**](https://apps.microsoft.com/detail/9pn5l4h8rqlf?hl=en-US&gl=US) | Free (Microsoft Store) | Antigravity / Gemini, Cursor, Claude, Codex, GitHub Copilot | Zero-configuration, lightweight Windows notification area tray monitor. |
| [**quota-usage-monitor**](https://github.com/rozsazoltan/quota-usage-monitor) | Open-Source / Portable (WinUI 3 / Scoop) | Codex, Grok Build, Copilot, OpenCode Go, and others | Portable standalone binary for taskbar monitoring with complete telemetry isolation. |

*Note: Groq Cloud API endpoints utilize header-based rate limiting instead of consumer subscription allocation windows; these can be tracked via OpenRouter metrics or custom API header inspection scripts.*
