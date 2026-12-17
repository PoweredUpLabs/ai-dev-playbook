# App Architecture, Scaffolding & Frontend-Backend Boundaries

A practical blueprint for turning rough wireframes and ideas into a clean, maintainable codebase—explaining **how Frontend and Backend differ**, **how Wireframes translate into Shells, Frames, Pages, and Components**, and **how to scaffold your project so AI coding agents never build spaghetti code**.

## 1. Frontend vs. Backend: The Clean Separation of Concerns

Before scaffolding a single file, lock in what belongs on each side of the boundary. Mixing them is the primary reason AI-generated applications degrade into unmaintainable states early in development.

| Dimension | Backend (The Headless Brain) | Frontend (The Visual Shell) | The Contract Bridge (Shared Boundary) |
| :--- | :--- | :--- | :--- |
| **Core Responsibility** | Data models, persistence (SQLite/Postgres/CRDT), business rules, auth/permissions, external APIs, background jobs. | Layout frames, navigation, design tokens, user input, optimistic UI, responsive rendering, accessibility. | Typed request/response schemas, state models, error codes, and event hooks. |
| **Golden Rule** | Must compile and pass unit tests **100% headlessly** with zero UI attached. | **Never** owns business truth, raw SQL queries, or secret API keys. Only renders state and fires actions. | Single source of truth (`contracts/`): OpenAPI/Zod/tRPC (Web) or Rust traits/channels/gRPC (Native). |
| **Swapability** | Swap SQLite to Postgres or local to cloud without touching UI screens. | Swap Web to Mobile to Desktop shell without rewriting business logic. | Both sides build in parallel once the contract is frozen. |

## 2. Wireframes to Real UI: Shell → Frames → Pages → Components

When translating wireframes from Figma, Penpot, or rough diagrams into code, partition the interface into **four nested layers** rather than allowing an AI agent to assemble complete screens within single, monolithic files:

```text
┌──────────────────────────────────────────────────────────────────────┐
│ 1. PERSISTENT SHELL (Mounted once: Window/App Chrome + Theme Tokens) │
│ ┌────────────┐ ┌───────────────────────────────────────────────────┐ │
│ │ 2. FRAME A │ │ 2. FRAME B: Topbar / Header Frame (Breadcrumbs)   │ │
│ │ Nav Rail / │ ├───────────────────────────────────────────────────┤ │
│ │ Sidebar    │ │ 2. FRAME C: Main Canvas Frame (Router Outlet)     │ │
│ │            │ │   ┌─────────────────────────────────────────────┐ │ │
│ │            │ │   │ 3. PAGE / VIEW (Swappable Route: /kanban)   │ │ │
│ │            │ │   │   ┌──────────────┐  ┌─────────────────────┐ │ │ │
│ │            │ │   │   │ 4. COMPONENT │  │ 4. COMPONENT        │ │ │ │
│ │            │ │   │   │ (Domain Card)│  │ (Atomic Button/Tag) │ │ │ │
│ │            │ │   │   └──────────────┘  └─────────────────────┘ │ │ │
│ │            │ │   └─────────────────────────────────────────────┘ │ │
│ └────────────┘ └───────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
```

* **The Persistent Shell (App Chrome):** The outer window or root layout holding global theme tokens, modal hosts, toast notifications, and top-level navigation. Mounted **once**—never destroyed or reloaded when switching pages.
* **Frames / Layout Zones:** Structural Auto Layout regions inside the shell (e.g., *Nav Rail*, *Context Sidebar*, *Sticky Topbar*, *Main Canvas*, *Slide-Over Drawer*). In Figma or Penpot, every major wireframe zone maps directly to a named structural Frame.
* **Pages / Views (Routes):** Swappable screens rendered inside the Main Canvas Frame (such as `/dashboard`, `/board`, `/settings`, or dynamic detail paths `/item/:id`). Pages fetch or subscribe to typed data from the Contract Bridge and pass it downstream to components.
* **Components (Atoms to Domain Widgets):**
  * **Primitives / Atoms (`ui/primitives/`):** Dumb, reusable building blocks (`Button`, `Input`, `Badge`, `Modal`) styled strictly through Design Tokens. These maintain zero knowledge of database structures.
  * **Domain Widgets (`ui/widgets/`):** Composed components (`KanbanCard`, `InvoiceRow`, `TelemetryHUD`) that consume typed props/models and emit structured user-action callbacks (`onMoveCard`, `onSubmit`).

## 3. Universal Scaffolding Directory Blueprint

Whether building a TypeScript monorepo, a standard full-stack web application, or a native compiled application, maintain a consistent directory topology so both human developers and AI agents immediately identify where logic resides:

```text
<project-root>/
├── AGENTS.md                  # <= 40-line project invariants + build/test gate
├── TASKS.md & HANDOFF.md      # Atomic task queue + <= 15-line rolling state
├── contracts/                 # Shared types, API/IPC schemas, DTOs, permission scopes
├── backend/  (or crates/)     # Headless core engines, DB/storage, auth, services + unit tests
├── frontend/ (or apps/)
│   ├── tokens/                # Exported design tokens (tokens.css / design-tokens.slint)
│   ├── shell/                 # Persistent app shell + layout Frames (Sidebar, Topbar, Outlet)
│   ├── pages/                 # Route-level Views mounted inside the Main Canvas Frame
│   └── components/
│       ├── primitives/        # Reusable dumb UI atoms (Button, Input, Card, Modal)
│       └── widgets/           # Domain-specific feature widgets bound to typed contracts
└── docs/
    ├── tasks/                 # <= 50-line sliced task briefs (1.1.md, 1.2.md, ...)
    └── adr/                   # Major architectural decisions
```

## 4. The 4-Step Scaffolding Order (How to Build Without Rewrites)

Avoid prompting AI models to scaffold entire applications at once. Execute work in a deterministic sequence across discrete atomic tasks:

* **Step 1 — Skeleton & Contracts First (`Task 1.1`):** Instantiate directory structures, workspace configs, ignore rules, and the `contracts/` package (defining core data shapes and interface stubs). Confirm that the empty workspace compiles cleanly.
* **Step 2 — Headless Backend Slice (`Task 1.2` – `2.x`):** Implement persistent storage, core domain operations, and unit test coverage for **one vertical slice** (e.g., Create, List, and Update an entity) strictly headlessly. Validate tests without UI dependencies.
* **Step 3 — Persistent Shell & Empty Frames (`Task 3.1`):** Import design tokens, assemble the persistent outer Shell alongside empty Frame boundaries (Nav Rail, Topbar, Main Canvas router outlet), and confirm route transitions function between layout placeholders.
* **Step 4 — Wire Pages & Purge Ghost Data (`Task 3.2+`):** Connect each Page and Domain Widget to backend interfaces via `contracts/`. Strip hardcoded mock strings ("John Doe", "Sample Task") immediately so the view layer mounts against real empty or seeded states.

## 5. Five Scaffolding Tips for AI Coding Agents

* **Lock Your Folder Tree in `AGENTS.md`:** Declare the top-level directories explicitly within `AGENTS.md` to prevent autonomous agents from creating arbitrary helper directories (`utils2/`, `temp_helpers/`) across extended sessions.
* **One Vertical Slice Beats Ten Empty Screens:** Finish one complete feature path end-to-end (Storage to Contract to Shell to Page to Component) prior to expanding the layout surface; this validates architectural soundness early.
* **Keep Pages Thin, Components Dumb, Backend Headless:** If a UI module directly initiates queries, interfaces with database drivers, or executes core domain calculations, extract that logic back to `backend/` or domain crates.
* **Name Frames & Components Identically Across Design & Code:** Align design file layer names (`SidebarFrame`, `TopbarFrame`, `KanbanPage`, `TaskCard`) with code declarations and directory labels to eliminate translation ambiguity during AI synthesis.
* **Handle 4 UI States on Every Page:** Ensure every Page and primary Frame explicitly handles and renders **Loading**, **Empty** (zero-state views), **Error**, and **Populated** states from initial scaffolding.
