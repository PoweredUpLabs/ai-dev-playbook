# Decision Queue, ADR & Multi-Stack QA Templates

Ported and streamlined from `SubTerraCo/grounded-rules` so any project can use structured decision-making and contract QA without carrying SubTerra-specific baggage.

## 1. Clickable Decision Queue (`docs/DECISIONS_QUEUE.md`)

Replaces buried chat questions with a single living queue of open blockers that need human approval before agents proceed. Never delete answered items—move them from Open to **Answered** to preserve history.

```markdown
# Decision Queue — <PROJECT_NAME>

## Open
- [DEC-001](#dec-001-short-title) — One-line summary of the decision needed

## Answered
- [DEC-000](#dec-000-initial-stack) — Option A selected / YYYY-MM-DD

---

## DEC-001 — <Short Title>

- **Status:** open | answered | watching
- **Needed:** decision | status
- **Question:** <Clear single question>
- **Options:**
  - [ ] A) <Recommended option + tradeoff>
  - [ ] B) <Alternative option + tradeoff>
  - [ ] C) Other (fill Text below)
- **Text:**
- **Context:** `<relative path to ADR, PR, or task brief>`
```

## 2. Architecture Decision Record Template (`docs/adr/ADR-NNNN-slug.md`)

Use ADRs strictly for **major architectural locks** (runtime choice, data model, security invariants). Routine feature tasks do not need an ADR.

```markdown
# ADR-NNNN — <Decision Title>
- **Date:** YYYY-MM-DD
- **Release / Build:** `v0.1.0` (`vYY.MM.DDbX`)
- **Status:** Proposed | Locked | Superseded by ADR-XXXX
- **Dewey Scope:** `<LLL.MMM.CCC.III.PPP>`

## 1. Context & Problem
<2–4 sentences explaining the constraint or conflict being resolved.>

## 2. Locked Decisions
| Ref | Decision |
| :--- | :--- |
| D1 | <Concrete, testable rule> |
| D2 | <Concrete, testable rule> |

## 3. What Still Stands vs. What Changed
- **Still Stands:** <Earlier decisions untouched by this ADR>
- **Supersedes:** <Any prior rule replaced>

## 4. What This Pass Does NOT Do
- <Explicit out-of-scope guardrails so agents do not scope-creep>
```

## 3. Multi-Stack QA & Testing Contract (Tech-Stack Agnostic)

Separate **product-local unit/e2e tests** (owned by each repo) from **cross-package contract tests** (schema parity, token enforcement, API boundaries). Pick only the row matching your project's tech stack so agent instructions stay minimal.
Every project picks one lightweight verification gate matching its stack and declares it in AGENTS.md. Keep the gate fast so atomic tasks can run it before every commit without burning tokens.

| Tech Stack | Fast Build Gate | Unit / Integration Runner | E2E / Contract Tooling & Tag Filter |
| :--- | :--- | :--- | :--- |
| **TypeScript / Web** | `npm run build` or `pnpm type-check` | `vitest` or `jest` | **Playwright** (`@playwright/test`) · `PLAYWRIGHT_GREP="@N-####|@core"` |
| **Rust (Native / Wasm)** | `cargo check --workspace` | `cargo test` or `cargo nextest run` | `cargo clippy -- -D warnings` + Slint/Wasm smoke · `--features qa-smoke` |
| **Python** | `ruff check . && mypy .` | `pytest -q` | `pytest` + contract tests · `pytest -m "core or N_0001"` |
| **C++ / UE5** | CMake / UnrealBuildTool compile | Catch2 / GoogleTest | UE5 Headless Automation Runner · tags (`[core]`, `[N-0001]`) |
| **Go** | `go build ./... && go vet ./...` | `go test ./...` | `go test -race ./...` + `golangci-lint` · `-run "TestCore|TestN0001"` |
| **Fast Prototypes / POCs** | Build-only gate (zero compile errors) | Optional smoke check | Manual local / browser verification |

### Universal QA Rules (Any Stack)

1. **Two Minimum Tiers:** Every repo defines a fast **`core` smoke tier** (runs on every commit/PR: build compiles + critical path passes) and an optional **feature-tag tier** (`N-####`, runs when developing or verifying a specific feature).
2. **Keep Test Commands in `AGENTS.md`:** Declare the exact 1-line build + test gate in your project's `AGENTS.md` (e.g., `npm run build && npx vitest run` or `cargo check --workspace && cargo test`) rather than pasting multi-stack instructions into every repo.
3. **AI-Assisted TDD:** Write failing tests against the contract first, fence the tests so the AI cannot weaken assertions, and then implement.
4. **Optional Playwright Web E2E Snippet (`playwright.config.ts`):** Keep the existing Playwright env vars (`PLAYWRIGHT_GREP`, `PLAYWRIGHT_FEATURES=1`, `PLAYWRIGHT_HEADED=1`) and `playwright.config.ts` snippet clearly labeled as **Optional — Web / TypeScript Stack Only**.

### Optional Module: Web E2E Feature-Tag Contract (Playwright — Web / TypeScript Stack Only)

For web or Wasm repos that opt into browser E2E testing, separate product-local e2e from cross-package contract tests using two lightweight tags:

* **`@core`**: Baseline smoke tests (app boots, zero console errors, critical path) — runs on every push/PR.
* **`@N-####`**: Feature-specific tests tied 1:1 to a Feature/Task ID — runs when that feature is active.
* Standard env toggles: `TEST_GREP` (or `PLAYWRIGHT_GREP`), `TEST_HEADED=1` (visible browser locally), and trace/video capture on failure only.

### Product Config Snippet (`playwright.config.ts` — Optional Web / TypeScript Stack)

```ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  grep: process.env.PLAYWRIGHT_GREP
    ? new RegExp(process.env.PLAYWRIGHT_GREP)
    : undefined,
  use: {
    headless: process.env.PLAYWRIGHT_HEADED !== "1",
    trace: process.env.PLAYWRIGHT_FEATURES === "1" ? "retain-on-failure" : "off",
    video: process.env.PLAYWRIGHT_FEATURES === "1" ? "retain-on-failure" : "off",
  },
});
```
