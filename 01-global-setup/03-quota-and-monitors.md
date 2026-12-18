# Quota Optimization & Usage Monitors

> **Primary Cross-OS Standard (Top Recommendation):** [**akitaonrails/ai-usagebar**](https://github.com/akitaonrails/ai-usagebar) — Rust-based Omarchy Quattro panel widget, Waybar widget, and tabbed TUI (plus native macOS menu bar / tray app and Windows tray/TUI binaries) for tracking AI plan usage across Claude, Codex/ChatGPT, GitHub Copilot, Google Antigravity (independent Gemini and Claude/GPT OSS pools), Cursor, Z.AI (GLM), OpenRouter, DeepSeek, DeepInfra, Kimi, Nous Research, Grok/Grok Bot, and more.

## 1. Quick Install — `akitaonrails/ai-usagebar` (Omarchy / Linux, macOS & Windows)

* **Omarchy / Arch Linux (AUR):**
  * `yay -S ai-usagebar-bin` (prebuilt binary from GitHub Releases) or `yay -S ai-usagebar` (from source).
  * If using Omarchy Quattro, you can disable the default `omarchy.agents` status widget (`omarchy plugin disable omarchy.agents`) if you want AI Usage as the sole agent status item; left-click for the Quattro panel, right-click for `ai-usagebar-tui`, middle-click/wheel to switch providers.
* **Nix / NixOS:** `nix profile install github:akitaonrails/ai-usagebar` (or `nix run github:akitaonrails/ai-usagebar#tui`).
* **Cargo (Linux / macOS):** `cargo install ai-usagebar --bin ai-usagebar --bin ai-usagebar-tui` (or `cargo binstall`).
* **Windows:** Unzip `ai-usagebar-windows-x86_64.zip` from [Releases](https://github.com/akitaonrails/ai-usagebar/releases) and run `ai-usagebar-tray.exe` (also includes `ai-usagebar.exe` and `ai-usagebar-tui.exe`).
* **macOS:** Install `AI Usage.app` from the release archive or build via `cargo build --release --bin ai-usagebar-tray`.

## 2. Context Window & Prompt Cache Hygiene

* **Rolling Quotas & 5-Hour Resume:** 5-hour and weekly limits pause dispatch temporarily without wiping conversation state. Chain atomic micro-tasks back-to-back (committing and updating `HANDOFF.md` after each one) until you finish or hit the usage wall; a 5-hour timer then restarts the chain cleanly once quota resets.
* **Cold Cache & Model Swaps:** Chaining micro-tasks within an active session keeps the prompt cache warm, while long gaps (like waiting out a 5-hour quota reset) or switching models mid-thread invalidate prompt caches—keep 5-hour resume runs in fresh conversations (`New conversation each run`) and pin interactive threads per model.
* **Low-Prefill Discipline:** Prune unused MCP servers/tools, keep `.antigravityignore` / `.cursorignore` active, and work from `<= 50`-line `docs/tasks/X.Y.md` briefs plus a `<= 15`-line `HANDOFF.md`.

## 3. Windows Taskbar / Tray Alternatives

| Tool | Format / License | Best For |
| :--- | :--- | :--- |
| [**SGB Limit**](https://github.com/salihbyk/SGB-Limit) | MIT / Free (Windows WPF x64) | Taskbar/Dynamic Island widget independent of IDE process status. |
| [**Agent Island**](https://agent-island.dev/alternatives/codexbar/) | MIT / Free (Windows / macOS) | Session state, notifications, and weekly summaries. |
| [**AiUsageTray**](https://github.com/PramudithaN/AiUsageTray) | Free (Microsoft Store / GitHub) | Lightweight Windows notification-area tray monitor. |
| [**quota-usage-monitor**](https://github.com/rozsazoltan/quota-usage-monitor) | Open-Source / Portable | Standalone portable taskbar telemetry. |
