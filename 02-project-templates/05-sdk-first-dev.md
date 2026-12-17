# SDK-First Development & External Dev Guide

## 1. The "Customer #0" Philosophy (Build Your SDK for Yourself First)

Most teams build an app first and bolt on a plugin API a year later—when the codebase is already tangled. **SDK-First Development** flips that order: you design your extension contracts, UI slots, and permission boundaries on Day 1, and **build your own core features using your own SDK as Customer #0**.

* **Clean Architectural Boundaries:** Your core shell/engine handles data, auth, permissions, and rendering; every feature module talks to the core strictly through the public SDK contract.
* **Supercharges AI Coding Agents:** Instead of forcing an AI agent to read your entire core codebase, you hand it a tiny SDK contract (`contracts/`) + starter template. The agent writes isolated, compliant modules with minimal prefill.
* **Instant Community Readiness:** The day you open-source your SDK on GitHub, external developers get battle-tested docs and working examples because your own app was built with them.

## 2. Methodology Comparison: Design-Driven vs. SDK-Driven vs. Test-Driven (And How to Combine Them)

You do not have to pick just one methodology. Each governs a different risk—and for production apps, they stack into a single **Contract-First Triad**:

| Methodology | What Starts First | Best For | Key Trade-Off |
| :--- | :--- | :--- | :--- |
| **Design-Driven (DDD)** | Visual flows, Design Tokens, Component Library (Figma / Penpot) | Consumer web/mobile apps, brand-heavy UIs, rapid UX validation | Can stall backend work if UI mocks aren't tied to real data contracts. |
| **SDK-Driven (Contract-First)** | Typed interfaces, lifecycle hooks, permission scopes, mount slots | Platforms, modular apps, plugin ecosystems, multi-agent codebases | Overkill for a disposable 2-day prototype or single-use script. |
| **Test-Driven (TDD)** | Failing unit/contract tests written *before* implementation code | Critical physics/math, financial ledgers, auth/crypto, AI agent guardrails | Slower initial scaffolding; requires stable contracts so tests don't churn. |

### The Combined "Full Triad" Workflow (Recommended for Production Apps)

Instead of running them as competing philosophies, layer them in order so each phase locks the next:

* **1. Design (Visual Contract):** Lock core user flows, Design Tokens (`tokens.json` / `tokens.css` / `.slint`), and **Mount Points** (where widgets/extensions can live in the shell).
* **2. SDK (Code Contract):** Define the typed request/response interfaces, lifecycle hooks (`onInit`, `onRender`, `onAction`), and fail-closed permission scopes in `contracts/`.
* **3. Tests (Behavioral Contract):** Write failing contract & unit tests against the SDK interface first, **fence the test files** (forbid the AI from weakening assertions), and let the AI implement until tests pass.
* **4. Build as Customer #0:** Build your own first feature using only your SDK + Design Kit, verifying the developer experience before deploying or inviting outside contributors.

*(For a fast 2–3 day prototype, skip the full SDK layer and use lightweight Design Tokens + build/smoke gates.)*

## 3. Designing Your Two-Half SDK (Figma Recommended, Tool-Agnostic)

A great SDK ships two synchronized halves:

### The Visual SDK (Design Kit)

* **Recommended:** Publish a read-only **Figma Community UI Kit** containing your Semantic Design Tokens, Master Components, and a **Mount Points Diagram** showing every valid host slot (sidebar, canvas view, modal, toolbar).
* **Tool-Agnostic Export:** Always mirror the exact same tokens as plain files in GitHub (`design-kit/tokens.json`, `tokens.css`, or `design-tokens.slint`) so developers using **Penpot**, **Pencil**, or pure code never get locked into Figma.

### The Code & Contract SDK

* **Single Contract Source:** Machine-readable schemas (TypeScript `.d.ts`, Rust traits / WIT for WebAssembly, or OpenAPI/JSON Schema).
* **Fail-Closed Permissions:** Every extension declares the exact capabilities it requests (e.g., `network:api.example.com`, `storage:read`). Everything else is denied by default.
* **"Hello World" Reference Extension:** A <= 50-line working plugin built using *only* the public SDK. If it feels clunky to build, simplify the SDK before writing real features.

## 4. Standard GitHub Repository Layout for an SDK

Whether hosted as `sdk/` inside a monorepo or as a dedicated public `<app>-sdk` repository, use this layout so human developers and AI agents can ship a working extension in under 5 minutes:

```text
<app>-sdk/
├── README.md                 # What you can build, 5-min Quickstart, Design Kit & Community links
├── QUICKSTART.md             # Copy-paste commands to scaffold, run locally, and test Hello World
├── AGENTS.md                 # <= 40-line AI guide so outside devs' AI agents build valid plugins on pass 1
├── contracts/                # Single source of truth: types, API/WIT schemas, permission scopes
├── design-kit/               # Link to Figma/Penpot UI Kit + exported tokens.json / tokens.css / .slint
├── templates/
│   └── starter-extension/    # Minimal cloneable scaffold with manifest + build/test script
├── examples/
│   ├── 01-hello-widget/      # Minimal working UI/logic example
│   └── 02-data-connector/    # Example reading/writing state with scoped permissions
├── docs/
│   ├── ARCHITECTURE.md       # How the host shell loads, sandboxes, and mounts extensions
│   ├── PUBLISHING.md         # SemVer versioning, signing, and marketplace submission
│   └── TROUBLESHOOTING.md    # Common errors and local debugging tips
└── CONTRIBUTING.md           # PR rules, GitHub Issue templates, and code of conduct
```

**Pro Tip:** Shipping a lean **`AGENTS.md`** inside your public SDK repo is a force multiplier—any external developer using Antigravity, Cursor, Claude Code, or Codex can point their AI at your SDK and generate compliant extensions on the first try.
