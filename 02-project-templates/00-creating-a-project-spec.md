# Creating a Project Spec (`SPEC.md`) — Quick Guide for AI Agents & Humans

A **`SPEC.md`** file is the single, plain-language blueprint for a new project. Keep it short so AI coding agents can slice it once into **<= 50-line task briefs** (`docs/tasks/1.1.md`, `1.2.md`, ...) and then ignore `SPEC.md` during routine coding runs to preserve low prefill and quota.

## Two Ways to Start

1. **Upload / Attach an Existing Spec:** Drop your existing `.md` or Google Doc spec into the project workspace (or Drive folder) and tell your AI agent to copy/normalize it into `SPEC.md`.
2. **Describe What You Want to Build:** Answer the 6 short prompts below in plain English—no code jargon required—and have your AI draft `SPEC.md` before slicing tasks.

## What Details an AI Agent Looks For in `SPEC.md`

* **Core Goal (1–2 sentences):** What the app/tool does and who it is for.
* **Platforms & Runtime:** Web, Android/iOS, Windows/macOS/Linux, Docker/NAS, or CLI.
* **Must-Have MVP Features (3–5 bullets):** Only what is needed for the first working version.
* **Data & Integrations:** What needs to be saved (local DB, cloud API, files) and any external connectors (GitHub, webhooks, auth).
* **Non-Negotiable Invariants:** Hard rules the agent must never break (e.g., offline-first, zero secrets in Git, fixed timestep, design tokens).
* **Explicit Non-Goals (Out of Scope):** Features deliberately deferred so the agent doesn't gold-plate or burn quota.

## Minimal `SPEC.md` Template

```markdown
# <Project Name> — MVP Spec
- **Goal:** <1–2 sentences>
- **Target Platforms:** <e.g., Web / Desktop / Docker>
- **Stack & Build Gate:** <e.g., TypeScript + Vite (`npm run build`) | Rust (`cargo check --workspace`)>

## MVP Features
1. <Feature 1>
2. <Feature 2>
3. <Feature 3>

## Data & Connectors
- Storage: <e.g., SQLite / Postgres / local JSON>
- Integrations: <e.g., GitHub Issues, REST API>

## Non-Negotiable Invariants
- <Rule 1>
- <Rule 2>

## Non-Goals (v1)
- <Deferred item 1>
```
