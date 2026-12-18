# Starter Repo Kit

Drop these five lightweight files into the root of any new repository to configure it for Antigravity Cloud, Cursor, Claude Code, and Hermes execution pipelines.

## 1. `AGENTS.md` Template

Strict constraint: 35 lines or fewer.

```markdown
# Project Agent Instructions — <PROJECT_NAME>

## Stack & Repo Config
- **Default Branch:** `main`
- **Build / Verify Gate:** `<BUILD_CMD> && <TEST_CMD>`
- **Versioning:** SemVer releases (`v0.1.0`) + Date-Batch build stamps (`vYY.MM.DDbX`)

## Context Budget (Low-Prefill Rule)
- Read ONLY `AGENTS.md`, `HANDOFF.md`, `TASKS.md`, the single active `docs/tasks/X.Y.md` brief, and its `Allowed Files`.
- Do NOT read `SPEC.md` or completed task briefs unless a brief flags a missing formula.

## Agile Dev-Cycle Execution Loop
1. Run `git status` first; finish or cleanly reset any interrupted dirty diff before starting new work.
2. Check `HANDOFF.md` for `Current Dev-Cycle Stage` (`Stage 0`–`Stage 6`). Do NOT start Stage 4 feature coding until Stage 3 (CI/CD + Kanban + `@core` smoke check) is green.
3. Pick the next unchecked `[ ]` micro-task from `TASKS.md` and read ONLY its `docs/tasks/X.Y.md` brief and `Allowed Files`.
4. Verify exit checks via `<BUILD_CMD>` and `<TEST_CMD>` with zero errors.
5. Commit & push to `main` (referencing `Closes #<issue>`), check `[x]` in `TASKS.md`, and update `HANDOFF.md` (<= 15 lines).
6. **Chain or Pause at QA Gate:** Immediately chain into the next unchecked `[ ]` micro-task back-to-back until you hit a `QA-X` Periodic QA Review Gate row, a human blocker, all `[x]` complete, or a 5-hour usage wall.

## Project-Specific Invariants (Non-Negotiable)
- <Project-Specific Invariant 1 — Non-negotiable architectural rule>
- <Project-Specific Invariant 2 — Non-negotiable design or data rule>
- <Project-Specific Invariant 3 — Security, privacy, or dependency rule>
```

## 2. `TASKS.md` Template

Hardened atomic task queue table format synced 1:1 with GitHub Issues / Kanban cards and explicit Pre-Dev + Periodic QA Gates.

```markdown
# Atomic Task Queue — <PROJECT_NAME>

| Done | ID | Stage / Issue | Scope | Allowed Files | Target Model | Exit Check |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [ ] | 0.1 | Stage 3 · `#1` | Wire GitHub Actions CI + empty app shell + `@core` smoke test | `.github/workflows/ci.yml`, `<config-file>`, `<entrypoint>` | <TARGET_MODEL> | Green CI on `main` + `@core` smoke passes |
| [ ] | 1.1 | Stage 4 · `#2` | Core data models & interfaces | `<models-path>`, `<constants-path>` | <TARGET_MODEL> | `<BUILD_CMD> && <TEST_CMD>` pass |
| [ ] | 1.2 | Stage 4 · `#3` | Core domain logic vertical slice | `<core-logic-path>` | <TARGET_MODEL> | Unit tests pass |
| [ ] | QA-1 | **Stage 5 · QA Gate** | **Mandatory Milestone QA Review:** full test suite, lint, visual/E2E check & human sign-off | `tests/`, `HANDOFF.md` | <TARGET_MODEL> | Zero failures + human approval before Epic 2 |
```

## 3. `HANDOFF.md` Template

Strict constraint: 15 lines or fewer. Tracks the exact **Dev-Cycle Stage** so asking *"Where are we at?"* always returns an immediate, accurate answer.

```markdown
# Handoff State — <PROJECT_NAME>
- **Current Dev-Cycle Stage:** `Stage 3 — Pre-Dev CI/CD & Smoke Validation`
- **Release / Build Stamp:** `v0.1.0` (`vYY.MM.DDbX`)
- **Last Completed Task:** `0.1` (`#1`) — CI workflow & smoke gate wired
- **Last Commit:** `<short-sha>` on `main`
- **Next Task / Gate:** `1.1` (`#2`, `docs/tasks/1.1.md`) · Next QA Gate: `QA-1`
- **Active Model:** <TARGET_MODEL>
- **Blockers / Human Decisions Needed:** None
```

## 4. `.antigravityignore`, `.cursorignore` & `.gitignore` Template

Add `.ai-dev-playbook/` to both your AI ignore files and your project's `.gitignore` so temporary Playbook drop-ins are never accidentally committed or injected into prompt prefill.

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
.ai-dev-playbook/
SPEC.md
docs/archive/
*.lock
```

## 5. `docs/tasks/TEMPLATE.md`

Strict constraint: 40 lines or fewer.

```markdown
# Task X.Y — <Short Title>
- **Dev-Cycle Stage:** Stage 4 (Active Dev)
- **Kanban / GitHub Issue:** `#<number>` *(use `Closes #<number>` in commit/PR)*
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
- [ ] GitHub Issue `#<number>` linked (`Closes #<number>`) so Kanban updates automatically.
```
