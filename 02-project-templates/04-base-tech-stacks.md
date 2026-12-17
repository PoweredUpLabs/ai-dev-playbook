# Base Tech Stacks by Use Case & Language

A tech-stack-agnostic reference organized **two ways**—first **by Use Case / Platform** (breaking down Frontend, Backend, Database, and Connectors) and second **by Primary Language**—so any developer or AI agent can choose a proven starter stack, understand trade-offs, and swap individual layers cleanly.

## View 1: Pre-Built Tech Stacks by Use Case & Platform

Every use case below specifies its **Frontend**, **Backend**, **Database/Storage**, and **Connectors/Bridges** (auth, APIs, realtime, sync, webhooks), plus a **Primary** and **Alternative** stack.

### A. Static Websites, Portfolios & Content/SEO Sites

| Layer | Primary Recommended Stack | Alternative Stack | Swappable Connectors & Notes |
| :--- | :--- | :--- | :--- |
| **Frontend** | **Astro** (HTML/CSS/TypeScript) + Tailwind CSS | Plain **HTML + CSS + Vanilla TS (Vite)** or **Next.js** | Drop in interactive React/Svelte islands only where needed. |
| **Backend** | None (Static/Edge) or lightweight Edge Functions | **Rust (Axum SSR)** + Askama/Maud templates | Use Axum SSR if sharing Rust crates/Slint Wasm routes. |
| **Database** | Markdown / Git-backed content collections | Headless CMS (Directus / Sanity) or SQLite | Keep content in Git for zero-ops speed. |
| **Connectors** | Cloudflare Pages / Vercel / Docker Caddy + Form webhooks | Self-hosted Nginx + Plausible/Umami analytics | Add Stripe/LemonSqueezy links for simple /shop routes. |

### B. Interactive Web Apps & Full-Stack SaaS

| Layer | Primary Recommended Stack | Alternative Stack | Swappable Connectors & Notes |
| :--- | :--- | :--- | :--- |
| **Frontend** | **TypeScript + React + Vite** (or **Next.js** for SSR/SEO) + Tailwind CSS | **SvelteKit** (less boilerplate) or **Vue/Nuxt** | Enforce semantic CSS variables / design tokens in CI. |
| **Backend** | **TypeScript (Hono / Node or Bun)** REST/tRPC API | **Python (FastAPI)** (best for AI/data apps) or **Go / Rust (Axum)** | Separate API contract (OpenAPI/Zod) so frontend & backend evolve cleanly. |
| **Database** | **PostgreSQL** (multi-user SaaS) or **SQLite/LibSQL** (solo/local-first) | Managed **Supabase** or **Convex** (DB + realtime) | Use Drizzle (TS) or SQLAlchemy (Python) for typed migrations. |
| **Connectors** | **Auth:** BetterAuth / Clerk / GitHub OAuth · **Payments:** Stripe · **Realtime:** WebSockets / SSE · **Jobs:** Redis/BullMQ or cron | **Self-Hosted:** PocketBase / Supabase self-hosted in Docker | Connect external SaaS via typed webhook handlers + .env.example. |

### C. Mobile Apps (Android & iOS)

| Layer | Primary Recommended Stack | Alternative Stack | Swappable Connectors & Notes |
| :--- | :--- | :--- | :--- |
| **Frontend** | **React Native + Expo (TypeScript)** | **Flutter (Dart)** (custom GPU UI) or **Native Kotlin + Swift** | Expo gives fastest single-codebase iteration; Flutter avoids WebViews. |
| **Backend** | Shared **TypeScript (Hono)** or **Python (FastAPI)** API | **Supabase / Firebase** BaaS (no custom server) | Reuse the exact same backend API as your web app. |
| **Database** | Local **SQLite / Expo SQLite** (offline cache) + Cloud Postgres | **Automerge / PowerSync** for offline-first sync | Store tokens securely in OS Keychain / Keystore. |
| **Connectors** | **Push:** Expo Push / FCM · **Auth:** OAuth/Passkeys · **Hardware:** Expo native modules (Camera, BLE, NFC) | Bare Native modules for low-level BLE/NTAG424 NFC | Build cloud APKs/IPAs via EAS or GitHub Actions. |

### D. Cross-Platform Desktop Apps (Windows, macOS, Linux)

| Layer | Primary Recommended Stack (Zero WebView) | Alternative Stack (Web UI + Native Core) | Swappable Connectors & Notes |
| :--- | :--- | :--- | :--- |
| **Frontend** | **Rust + Slint UI** (direct GPU Skia/FemtoVG; zero WebView2) | **Tauri v2 (React/TS + Rust)** *(uses OS WebView)* or **Electron** | Slint also compiles to Android, iOS, and WebAssembly. |
| **Backend** | **Embedded Rust Core Crates** (in-process, zero HTTP latency) | Local **TypeScript/Python** sidecar daemon over localhost IPC/gRPC | Keep business logic in headless crates/packages separate from UI. |
| **Database** | Local **SQLite (rusqlite WAL)** + **Automerge/Yjs CRDT** | Plain SQLite or **DuckDB** (analytics-heavy tools) | Offload heavy media/blobs to content-addressed storage (BLAKE3). |
| **Connectors** | **P2P Sync:** Iroh (QUIC) / Any-Sync · **AI:** local Ollama / llama-cpp-rs + Cloud APIs · **Tools:** MCP servers | Local WebSocket/HTTP bridge for OBS, DAWs, or IoT hardware | Use Ed25519/UCAN tokens for zero-knowledge peer permissions. |

### E. APIs, Automation, Data Pipelines & Local AI Services

| Layer | Primary Recommended Stack | Alternative Stack | Swappable Connectors & Notes |
| :--- | :--- | :--- | :--- |
| **Frontend** | None (CLI / Headless) or lightweight Admin Web UI | **Streamlit / Gradio** (rapid AI dashboards) | Keep ops services headless and scriptable first. |
| **Backend** | **Python 3.12+ (uv) + FastAPI + Pydantic** | **Go (net/http / Gin)** or **Rust (Axum)** for low-RAM daemons | Python wins for AI/ML & MCP; Go/Rust win for high-concurrency networking. |
| **Database** | **SQLite** (local) or **PostgreSQL + pgvector** (RAG/embeddings) | **Qdrant / LanceDB** (dedicated vector search) | Quantize local embeddings (i8) to cut RAM usage by 75%. |
| **Connectors** | **LLM:** Ollama / llama.cpp / OpenAI-compatible APIs · **Tools:** MCP SDK · **Workflow:** n8n / Webhooks | **Message Buses:** Redis Streams / NATS / MQTT (IoT) | Standardize on OpenAI-compatible endpoints so models swap in 1 line. |

### F. Self-Hosted Infrastructure & Docker Services (Home Lab / VPS)

| Layer | Primary Recommended Stack | Alternative Stack | Swappable Connectors & Notes |
| :--- | :--- | :--- | :--- |
| **Host & Runtime** | **Linux (Arch/Omarchy or Debian/Ubuntu) + Docker Compose** | Single static **Rust / Go binary** managed via `systemd` | Reproducible docker-compose.yml migrates cleanly between NAS and VPS. |
| **Networking / Ingress** | **Caddy** (auto-HTTPS) or **Nginx** + **Tailscale** (private mesh) | **Cloudflare Tunnels** (public exposure without opening ports) | Never expose raw admin ports or local API keys on open WAN. |
| **Storage & Backups** | Host bind-mounts + automated **Restic / Borg** snapshots | ZFS / Btrfs snapshots + S3-compatible off-site sync | Separate OS/DB NVMe from bulk media/model storage. |

### G. 3D Prototypes, Simulations & Games

| Layer | Primary Recommended Stack | Alternative Stack | Swappable Connectors & Notes |
| :--- | :--- | :--- | :--- |
| **Browser 3D POC** | **TypeScript + Three.js (WebGL2) + Vite** + 2D Canvas HUD + Web Audio API | **Babylon.js** or **Rust + Bevy (Wasm)** | Zero-install browser sharing; ideal for validating physics/feel in 2–3 days. |
| **Full 3D / VR Game** | **Unreal Engine 5 (C++ core + Blueprints)** + Chaos Physics + OpenXR | **Godot (GDScript/C#)** or **Unity (C#)** | Use headless Linux dedicated servers (-nullrhi) for multiplayer. |

## View 2: Stacks Organized by Primary Language

If you already know which language you want to write in, start here to see its strongest Frontend, Backend, Database, and Connector pairings:

| Primary Language | Best-Fit Frontend Pairing | Best-Fit Backend Pairing | Typical Storage & Connectors | Ideal For |
| :--- | :--- | :--- | :--- | :--- |
| **TypeScript / HTML / CSS** | React/Vite, Astro, Next.js, SvelteKit, Expo (Mobile), Three.js (3D) | Hono, Node.js, Bun, Edge Workers | Postgres/SQLite, Drizzle, BetterAuth/OAuth, Stripe, Playwright/Vitest | Websites, SaaS, Mobile apps, Browser 3D POCs (fastest AI codegen). |
| **Python** | React/TS web UI, Streamlit/Gradio, or Headless CLI | FastAPI, Django, Hermes Agent / MCP Servers | Postgres/pgvector, SQLite, Ollama/PyTorch, n8n/Webhooks, pytest/ruff | AI/ML pipelines, local agents, data processing, automation APIs. |
| **Rust** | Slint UI (native zero-WebView + Wasm), Tauri v2, Iced/egui | Axum, Tokio, embedded Cargo crates, Wasmtime plugins | rusqlite, Automerge CRDT, BLAKE3 CAS, Iroh P2P, cargo test | Cross-platform native desktop/mobile apps, local-first engines, CLIs, low-RAM servers. |
| **C++** | Unreal Engine 5 (UMG/Slate/OpenXR), ImGui, Qt | UE5 Dedicated Linux Server, native DSP/engine core | Chaos Physics, binary assets, gRPC/sockets, Catch2/GoogleTest | AAA 3D games, VR simulators, real-time audio/video engines. |
| **Go (Golang)** | Separate Web/Mobile UI (talks via REST/gRPC) | net/http, Gin, Echo, P2P sync daemons (any-sync) | Postgres/SQLite, BadgerDB, gRPC/Protobuf, Docker/K8s, go test | Cloud APIs, sync daemons, DevOps/CLI tools, high-concurrency backends. |
| **Dart (Flutter)** | Flutter (Android, iOS, Windows, macOS, Linux, Web Canvas) | Separate TS/Python/Go/Rust API or Supabase/Firebase | SQLite/Drift, gRPC/HTTP, Platform Channels (BLE/NFC) | Pixel-identical cross-platform mobile + desktop apps without WebViews. |

## Swappable Component Cheat Sheet (Pros & Cons)

| Layer | Lightweight / Local-First Default | Scale / Cloud Alternative | Key Trade-Off |
| :--- | :--- | :--- | :--- |
| **Database** | **SQLite** (single file, zero ops, instant local reads) | **PostgreSQL** (multi-user concurrency, JSONB, `pgvector`) | SQLite wins for solo/desktop/local-first; Postgres wins for multi-tenant cloud SaaS. |
| **UI / Styling** | **Tailwind + Semantic Tokens** (Web) / **Slint Tokens** (Rust) | **Material 3 / shadcn/ui** component kits | Pre-built kits ship faster; token systems prevent vendor lock-in and AI hallucinations. |
| **Auth** | **Ed25519 / UCAN** (local/P2P) or **GitHub OAuth** | **Clerk / Auth0 / BetterAuth / Supabase Auth** | Managed auth saves weeks on SaaS; local crypto keeps offline apps sovereign. |
| **Deployment** | **Docker Compose + Tailscale** (self-hosted) | **Cloudflare Pages / Vercel / Fly.io** | PaaS gives zero-ops global deploys; Docker gives full hardware and cost control. |

## Interactive AI Stack-Selection Step-Through (For Onboarding Prompts)

When a user hasn't locked their tech stack yet, the AI assistant should run this 4-step walkthrough before writing `AGENTS.md`:

1. **Clarify Target & Layers:** Ask *"What are you building, which platforms must it run on (Web, Mobile, Desktop, Docker), and do you already prefer a primary language—or need recommendations for Frontend, Backend, Database, and Connectors?"*
2. **Propose Primary + Alternative:** Present **1 Primary Stack** (breaking down Frontend, Backend, Database, Connectors) and **1 Strong Alternative Stack** from View 1 or View 2.
3. **Highlight Swappable Parts + Pros/Cons:** Call out 2–3 swappable pieces (e.g., SQLite vs. Postgres, Hono vs. FastAPI, Slint vs. Tauri, Docker vs. Vercel) with clear pros and cons.
4. **Lock & Minimize:** Write **only** the user's confirmed stack, build command, and test command into `AGENTS.md` (<= 30–40 lines)—never bloat the repo with unselected stacks.
