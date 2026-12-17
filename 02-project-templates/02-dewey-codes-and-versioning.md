# Base Dewey Code System (LLL.MMM.CCC.III.PPP) & Versioning

Engineering Standards & Architectural Address Taxonomy for modern software projects

## 1. App-Agnostic 5-Part Base Dewey Template

To give any project a deterministic, searchable, collision-free component and architecture map—usable across Rust/Slint apps (*Central*), 3D games (*Neon Skyline*), web applications, and Figma component libraries—use the **5-Part Base Dewey Template**:

`LLL.MMM.CCC.III.PPP[-INC]`

| Slot | Segment | Format | Meaning & Architectural Role |
| :--- | :--- | :--- | :--- |
| **1** | **`LLL`** | 3 letters | **Top-Level Layer:** Architectural stratum (e.g., `SHL` Shell/Frame, `CVS` Core Canvas/Views, `ENG` Core Engine/Physics/DB, `AGT` AI/Agents, `MKT` Marketplace/Store, `OPS` DevOps/QA/CI). |
| **2** | **`MMM`** | 3 letters | **Module / Domain:** Functional subsystem within that layer (e.g., `CHN` Channels Rail, `QRY` Query Views, `FLT` Flight Solver, `HUD` Telemetry HUD, `VLT` Vault Core, `AUT` Auth). |
| **3** | **`CCC`** | 3 letters or 3 digits | **Component:** Specific UI component, widget, or code unit (e.g., `BTN` Button, `KBN` Kanban Board, `DRG` Dragon Mesh — or faceted 3-digit codes: `0xx` Shell, `1xx` Header/Controls, `2xx` Primary Canvas/List, `3xx` Leaf Card/Item, `4xx` Modal/Popover, `8xx` State/Prefs, `9xx` Empty/Error). |
| **4** | **`III`** | 3 letters or 3 digits | **Integration / Implementation Layer:** External bridge or implementation grain (e.g., `NON` Core/Standalone, `ANY` Anytype, `BNK` Banking, `FIG` Figma Token, `MCP` MCP Tool — or faceted grain: `0xx` Wireframe, `1xx` Read/Query, `2xx` Write/CRUD, `3xx` UX/Keys, `4xx` Security/Sync, `5xx` AI Hook). |
| **5** | **`PPP`** | 3 letters | **Platform Target:** Execution environment target. Default to umbrella codes (`DSK` Desktop, `WEB` Web/Wasm, `MOB` Mobile, `NOD` Headless Server/Docker, `ALL` Cross-Platform); use OS-specific codes (`WIN`, `MAC`, `LNX`, `AND`, `IOS`) strictly for OS-native APIs. |
| *(Opt)* | **`-INC`** | `-001` | **Incident Suffix:** Optional regression or defect link tracking back to a specific `B-####` record. |

### Concrete Address Examples Across Projects

* **Central (Rust/Slint PKM):** `CVS.QRY.KBN.201.DSK` *(Core Canvas → Query Views → Kanban Board → Write/CRUD Callback → Desktop Umbrella)*
* **Neon Skyline (3D Flight Sim):** `ENG.FLT.BST.NON.WEB` *(Engine → Flight Solver → Booster TWR Physics → Standalone → Web/Three.js)*
* **Creator Website (Wasm Kanban):** `SHL.NAV.TOP.ANY.WEB` *(Shell → Navigation → Topbar → Anytype Sync → Web)*

### IDE & Figma Tether Rule (`@dewey`)

Annotate primary UI components, backend handlers, and Figma Main Components with a single grep-friendly comment tag:

```ts
// @dewey CVS.QRY.KBN.NON.DSK — Kanban Board
```

Running `rg "CVS.QRY.KBN"` jumps immediately between `docs/features.md`, `docs/roadmap.md`, codebase source files, Playwright test suites, and Figma node layers.

### Orthogonal Tracking Counters & Lifecycle States

* **`N-####`:** Per-repo New Feature counter, referenced in PR titles and `@N-####` verification test attributes.
* **`B-####`:** Per-repo Bug and Incident tracker.
* **Status Lifecycle (Immutable IDs):** `📋 planned` (`docs/roadmap.md`) → `🧪 partial` → `✅ implemented` (`docs/features.md`) → `🗄 deprecated`. Retired IDs are retained for history and never recycled.

## 2. Dual-Track Global Versioning Standard

Every modern software project pairs human-readable SemVer releases with date-stamped build metadata. This guarantees clean client-facing releases while enabling engineers and automated agents to track exact runtime state down to individual implementation sessions.

| Track | Format | Example | Where It Lives |
| :--- | :--- | :--- | :--- |
| **Release Version (Primary / Public)** | **SemVer (`vMAJOR.MINOR.PATCH`)** | `v0.1.0`, `v1.2.4` | Git tags, GitHub Releases, `package.json` / `Cargo.toml`, Application Title, and About screens. |
| **Build Stamp (Session / Internal)** | **Date-Batch (`vYY.MM.DDbX`)** | `v26.12.17b1`, `v26.12.17b2` | Hidden build metadata (`.build-meta.json`), About Details tab, `HANDOFF.md`, and CI/CD artifact bundles. |

### Operational Versioning Rules

* **New Calendar Day:** The build batch suffix automatically resets to `b1` (format: `vYY.MM.DDb1`).
* **Session Increments:** Increment `b1 → b2 → b3` per discrete implementation or verification pass completed on that date.
* **Diagnostics Display:** Surface the paired string within diagnostic menus, such as `v0.2.0 (build v26.12.17b2)`.
* **SemVer Lifecycle:** Use `0.x.y` during prototyping and initial pre-1.0 testing; advance to `1.0.0` upon stable production release; increment `PATCH` for bug fixes, `MINOR` for backwards-compatible additions, and `MAJOR` for breaking modifications.
