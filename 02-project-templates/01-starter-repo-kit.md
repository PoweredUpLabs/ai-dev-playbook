# Starter Repo Kit

Drop these five lightweight files into the root of any new repository to configure it for Antigravity Cloud, Cursor, Claude Code, and Hermes execution pipelines.

## 1. `AGENTS.md` Template

Strict constraint: 30 lines or fewer.

```markdown
# Project Agent Instructions — <PROJECT_NAME>

## Stack & Repo Config
- **Default Branch:** `main`
- **Build / Verify Gate:** `<BUILD_CMD> && <TEST_CMD>`
- **Versioning:** SemVer releases (`v0.1.0`) + Date-Batch build stamps (`vYY.MM.DDbX`)

## Context Budget (Low-Prefill Rule)
- Read ONLY `AGENTS.md`, `HANDOFF.md`, `TASKS.md`, the single active `docs/tasks/X.Y.md` brief, and its `Allowed Files`.
- Do NOT read `SPEC.md` or completed task briefs unless a brief flags a missing formula.

## Execution Loop
1. Run `git status` first; finish or cleanly reset any interrupted dirty diff before starting new work.
2. Pick the next unchecked `[ ]` micro-task from `TASKS.md` and read ONLY its `docs/tasks/X.Y.md` brief and `Allowed Files`.
3. Verify exit checks via `<BUILD_CMD>` and `<TEST_CMD>` with zero errors.
4. Commit & push to `main`, check `[x]` in `TASKS.md`, and update `HANDOFF.md` (<= 15 lines).
5. **Chain Immediately:** Repeat steps 2–4 back-to-back until all tasks in `TASKS.md` are `[x]`, a blocker requires human input, or a 5-hour usage wall stops the run (at which point the 5-hour resume timer restarts the chain).

## Project-Specific Invariants (Non-Negotiable)
- <Project-Specific Invariant 1 — Non-negotiable architectural rule>
- <Project-Specific Invariant 2 — Non-negotiable design or data rule>
- <Project-Specific Invariant 3 — Security, privacy, or dependency rule>
```

## 2. `TASKS.md` Template

Hardened atomic task queue table format.

```markdown
# Atomic Task Queue — <PROJECT_NAME>

| Done | ID | Scope | Allowed Files | Target Model | Exit Check |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [ ] | 1.1 | Initialize repository scaffolding | `<config-file>`, `<ignore-file>`, `<entrypoint>` | <TARGET_MODEL> | `<BUILD_CMD>` passes |
| [ ] | 1.2 | Core data models & interfaces | `<models-path>`, `<constants-path>` | <TARGET_MODEL> | `<BUILD_CMD> && <TEST_CMD>` pass |
| [ ] | 2.1 | Core domain logic implementation | `<core-logic-path>` | <TARGET_MODEL> | Unit tests pass |
```

## 3. `HANDOFF.md` Template

Strict constraint: 12 lines or fewer.

```markdown
# Handoff State — <PROJECT_NAME>
- **Release / Build Stamp:** `v0.1.0` (`vYY.MM.DDbX`)
- **Last Completed Task:** `1.1` — <Short description>
- **Last Commit:** `<short-sha>` on `main`
- **Next Task:** `1.2` (`docs/tasks/1.2.md`)
- **Active Model:** <TARGET_MODEL>
- **Blockers:** None
```

## 4. `.antigravityignore` & `.cursorignore` Template

File ignore list to maintain token economy and low context prefill overhead.

```gitignore
node_modules/
dist/
build/
target/
__pycache__/
.venv/
Binaries/
Intermediate/
.git/
SPEC.md
docs/archive/
*.lock
```

## 5. `docs/tasks/TEMPLATE.md`

Strict constraint: 40 lines or fewer.

```markdown
# Task X.Y — <Short Title>
- **Allowed Files:** `path/to/fileA`, `path/to/fileB`
- **Target Model:** `<TARGET_MODEL>`
- **Dewey ID (Optional):** `<LLL.MMM.CCC.III.PPP>`

## Goal
<2–3 concise sentences describing exact behavior to implement.>

## Exact Interfaces / Formulas Needed
<Paste only the exact types, signatures, or formulas required for this single task.>

## Exit Check
- [ ] `<BUILD_CMD>` compiles with zero errors.
- [ ] `<TEST_CMD>` passes cleanly.
```
