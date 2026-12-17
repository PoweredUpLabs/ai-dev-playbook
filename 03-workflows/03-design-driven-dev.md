# Design-Driven Development (Figma & Alternatives)

Architecture and deterministic pipeline specification for Design-Driven Development (DDD). While Figma is recommended for its mature ecosystem and native plugins, DDD is inherently tool-agnostic: any design environment exporting standardized design tokens can tether layouts via universal Dewey identifiers, prevent variant proliferation, and enforce deterministic headless backend bindings.

## 1. Core Principle: Split-Track Design & Backend First

To prevent AI code generation agents from hallucinating unstable layout structs, hardcoding literal dummy text, or inventing ungrounded schemas, all development proceeds via two parallel tracks converging at a strict interface boundary.

* **Track A (Design in Figma):** Systematic token extraction, assembly of single-responsibility unified Main Components, and creation of structured wireframes anchored by hierarchical Dewey identifiers.
* **Track B (Headless Backend):** Independent definition, implementation, and unit-testing of native data structures, persistence models, state machines, and API transport protocols in pure code.
* **Merge Point (Deterministic Binding):** Export frozen token contracts (`design-tokens.slint` / `tokens.css`), map UI component nodes directly to backend models via Dewey section coordinates, and attach live reactive data drivers.
* **GitHub Kanban Tethering:** Every finalized component, layout frame, or wireframe section is tethered to a numbered **GitHub Issue / Kanban card** (e.g., `#12`) paired with its Dewey identifier before AI agent code synthesis begins—establishing an auditable bridge across Design → SDK Contract → GitHub Kanban → Production Code.

## 1.5. Design Tool Options (Figma Recommended + Open Alternatives)

The DDD methodology functions across multiple visual authoring environments. Choose based on ecosystem maturity, license constraints, and AI workflow integration:

| Tool | License / Tier | Key Strengths | Considerations & Pipeline Fit |
| :--- | :--- | :--- | :--- |
| **Figma** (Recommended) | Proprietary (Free Starter plan / Paid) | Industry-standard Auto Layout, Variable Collections & Modes, rich community, official Slint plugin. | Starter plan strictly caps at 3 pages per file (solved via Section Dewey tethering). |
| **Penpot** (Best FOSS / Self-Hosted) | Open Source (MPL 2.0 / Docker) | Unlimited files & team seats, native W3C Design Tokens, CSS Grid/Flex inspect, official free MCP server. | Self-hostable without license tier limits; excellent direct interface for local AI code agents. |
| **Pencil (pen.dev) / Google Stitch** (AI-Native) | Open formats / Apache 2.0 SDK | Pencil edits open `.pen` files in VS Code/Cursor via local MCP; Stitch generates rapid screens with Apache-2.0 HTML export. | Ideal for fast iterative scaffolding and developer-centric agent workflows inside IDEs. |

## 2. Free-Plan 3-Page Figma Architecture (Starter Plan)

Figma Starter plans enforce a strict 3-page limit per file. Structural scalability is achieved using **Collapsible Figma Sections (`Shift+S`)** labeled with standardized Base Dewey Classification codes (`LLL.MMM.CCC`). This establishes bounded context domains inside a single canvas without workflow fragmentation.

| Page Allocation | Operational Role | Canvas Contents & Invariants |
| :--- | :--- | :--- |
| **Page 1: Master Components & Tokens (The Foundry)** | Single Source of Truth | Semantic color, spacing, and typography Variables; atomic **Main Components** (designated by the solid 4-diamond icon). Organized strictly into Dewey Sections (e.g., `SHL.NAV`, `CVS.QRY`, `TOL.BIL`). Whole-screen layouts are prohibited on this canvas. |
| **Page 2: Staging & AI Import (The Sandbox)** | Decompilation Workbench | Unprocessed screen captures and automated AI vision decompilations (Banani AI, Codia, DokeyMai). Raw vector geometry is ingested, inspected, refactored into modular components, and graduated to Page 1. |
| **Page 3: Production Wireframes (The Final Shell)** | Assembled Production Screens | High-fidelity interactive application views constructed **exclusively from Instances** (hollow single diamond) sourced from Page 1. Modifications to Page 1 primitives propagate instantaneously across the application canvas. |

## 3. Dewey Section Tethering Specification (`LLL.MMM.CCC.III.PPP`)

Every visual artifact in the workspace is assigned a deterministic Dewey address. This structural notation anchors design components directly to backend state models, schema fields, and frontend source code declarations.

| Segment | Meaning | Definition & Granularity | Example |
| :--- | :--- | :--- | :--- |
| `LLL` | Layer | High-level system architectural boundary | `SHL` (Shell), `CVS` (Canvas), `TOL` (Toolbar) |
| `MMM` | Module | Functional capability or feature domain | `NAV` (Navigation), `QRY` (Query), `BIL` (Billing) |
| `CCC` | Component | Concrete atomic or composite UI component | `KBN` (Kanban), `BTN` (Button), `INP` (Input) |
| `III` | Instance / Variant | Sub-variant, interaction state, or variant mode | `NON` (None/Base), `PRI` (Primary), `SEC` (Secondary) |
| `PPP` | Platform / Target | Targeted runtime execution environment | `DSK` (Desktop), `MOB` (Mobile), `UNI` (Universal) |

### Anchor Implementation Rules

* **Figma Canvas Naming:** Name each Main Component using the full token string (e.g., `CVS.QRY.KBN.NON.DSK - Kanban Board`).
* **Source Code Integration:** Codebases reference components using standardized inline annotations: `// @dewey CVS.QRY.KBN.NON.DSK`.
* **CI Verification:** Continuous integration scans audit UI component manifests against backend route definitions to flag broken or unreferenced nodes before deployment.

## 4. Screenshot-to-Component AI Decompilation Pipeline

When transforming legacy UI assets or reference screenshots into clean production components, raw machine vision output must undergo structured validation before entering production systems.

* **Stage 1 (Raw Vision Ingestion):** Target screenshots are processed via specialized decompilers (such as Banani AI, Codia, or DokeyMai) directly onto Page 2 (The Sandbox).
* **Stage 2 (Geometric Normalization):** AI-generated absolute coordinates, non-standard layout groupings, and redundant nested wrappers are dismantled.
* **Stage 3 (Auto Layout Transformation):** Reconstruct pure flex-direction behavior using explicit Auto Layout frames with standardized gap metrics and padding.
* **Stage 4 (Token Binding):** Detach all raw hex values and manual font definitions, repointing properties directly to defined Figma Variable tokens.
* **Stage 5 (Foundry Promotion):** The isolated element is converted into a base Main Component, assigned its appropriate Dewey ID, and migrated to Page 1.

## 5. Unified Component Mastery (Preventing Variant Explosion)

Uncontrolled variant matrices produce severe canvas latency and maintenance overhead. Rather than multiplying variants across every visual permutation, configure components across distinct operational layers:

```text
Variant Explosion (Anti-pattern):
Button [3 Styles] × [4 States] × [2 Icons] × [2 Labels] × [5 Themes] = 240 Variants

Unified Architecture (Standard):
12 Style × State Variants + Component Properties (Booleans/Swaps) + Variable Modes = Scalable System
```

### Component Architecture Matrix

* **Component Properties (Content Logic):**
  * **Boolean Properties:** Toggle visibility (`Show Icon`, `Show Label`). When toggled off, native Auto Layout rules automatically collapse surrounding margins and padding without script intervention.
  * **Instance Swap Properties:** Dynamic iconography (`Icon`), enabling in-place glyph substitution while maintaining unified sizing vectors.
  * **Text Properties:** Content mapping (`Label`), isolating text editing from layer hierarchy manipulation.
* **Component Variants (Visual Style × Interaction State Only):**
  * Limit variants exclusively to static visual treatment (`Filled`, `Outline`, `Muted`) multiplied by discrete pointer states (`Default`, `Hovered`, `Toggled`, `Disabled`).
  * Yields a compact matrix of ~12 predictable states per functional base (e.g., `Button`, `Split Button`, `Button Group`).
* **Variable Modes (Thematic Dynamic Tokenization):**
  * Bind container fills, borders, and typography styles directly to semantic Variable Collections (`Theme / Accent`).
  * Manage palettes (Brand Indigo, Slate, Emerald, Light/Dark modes) entirely through Figma Variable Modes. Switching an outer frame mode automatically recolors nested child components without variant mutation.
* **Semantic Preset Instances:**
  * Populate dedicated *Common Actions* sections using instances of the underlying master component pre-configured with distinct labels and icons (`Back`, `Forward`, `Share`).
  * Never duplicate base component trees to represent contextual operational semantics.

## 6. Deterministic Figma-to-Code Handoff

Manual translation between visual files and source code is replaced with an automated extraction and binding sequence.

```text
Figma Variables
      │
      ▼
Slint Figma Plugin / Style Dictionary
      │
      ├───► design-tokens.slint (Native Rust / Wasm Targets)
      └───► tokens.css (Web / SSR HTML Scaffolds)
      │
      ▼
LLM / Cursor / Antigravity Ingestion
      │  (Purge literal text, map // @dewey anchors)
      ▼
Typed Reactive Bindings (VecModel / Signal State)
```

### Handoff Protocol

* **Token-First Export:**
  * **Slint Native Runtime (Rust Native / Wasm):** Run the official Slint Figma plugin to export variable collections directly to `design-tokens.slint`. When supporting mixed SSR web routes, derive `tokens.css` from the Slint token manifest to maintain strict parity.
  * **Web Runtime (Tailwind / Modern CSS):** Map Figma Variable definitions directly to CSS Custom Properties (e.g., `--surface-canvas`, `--color-primary`, `--space-4`). Configure CI linters to fail builds containing raw hex values or arbitrary utility classes outside designated theme scales.
* **Ghost Data Deletion Protocol:**
  * When feeding exported Slint or TSX layouts into code agents (such as Antigravity, Cursor, or Claude Code), explicitly mandate the immediate extraction of static mockup content.
  * Static strings, test names, and static layout rows must be stripped from markup trees and rebound to typed observable data models (e.g., Slint `VecModel`, Rust structs, or framework signals).

## 7. Curated Reference Tutorials

* **File Organization & Scalability:**
  * Rachel How — *Organize Your Figma File Like a PRO*
  * Flux Academy — *Figma Tutorial: Project Organization (Sections & Frames)*
* **Component Mastery & Property Architecture:**
  * Figma Official Systems Training — *Building with Components Workshop*
  * Arnau Ros — *MASTER Figma Components in 10 Minutes*
