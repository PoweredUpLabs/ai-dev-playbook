# Plain-English Tech & AI Glossary (Terms Legend)

New to coding, GitHub, design systems, QA testing, or AI agents? Use **Part 1** for everyday essentials and **Part 2** as an on-demand reference when you run into deeper architecture or security acronyms.

---

## PART 1: ESSENTIAL BASICS (START HERE)

### 1. Core App Building Blocks

| Term / Acronym | Plain-English Meaning | Real-World Analogy |
| :--- | :--- | :--- |
| **Frontend** | Everything the user sees, clicks, and taps on screen (buttons, menus, pages, colors). | The dining room and menu of a restaurant. |
| **Backend** | The behind-the-scenes engine that stores data, runs calculations, checks passwords, and enforces rules. | The kitchen and pantry where food is actually made. |
| **Full Stack** | Working across both the Frontend and Backend layers of an application. | Running both the dining room and the kitchen. |
| **Database (DB)** | Organized long-term storage for your app's information (users, tasks, messages, transactions). | A super-fast digital filing cabinet. |
| **CRUD** *(Create, Read, Update, Delete)* | The four basic operations almost every app performs on data. | Writing, reading, editing, and erasing index cards. |
| **API** *(Application Programming Interface)* | A structured doorway/messenger that lets the Frontend (or another app) ask the Backend for data or trigger actions. | The waiter carrying orders from the dining room to the kitchen and bringing back food. |
| **Webhook** | An automated notification an app sends to another app the instant an event happens (like a payment clearing or a PR merging). | A doorbell that rings automatically instead of you checking the porch every minute. |
| **Contract / Schema** | A strict agreement defining the exact shape of data passed between Frontend and Backend (e.g., every Task must have an `id`, `title`, and `done` status). | An order slip with fixed checkboxes so the kitchen never guesses what you meant. |
| **SDK** *(Software Development Kit)* | A packaged toolkit (rules, templates, and helper code) that lets developers—including yourself—build new features or plugins that plug cleanly into an app. | A Lego baseplate and instruction kit that guarantees new pieces snap on cleanly. |
| **IDE & CLI** *(Integrated Development Environment / Command-Line Interface)* | An **IDE** (like Cursor or VS Code) is your visual coding workspace; a **CLI** is the text terminal where you type commands (`git`, `npm`, `cargo`). | An IDE is a full cockpit with screens; a CLI is direct keyboard controls. |
| **Framework & Library** | A **Library** is a toolbox of reusable helper code you call when needed; a **Framework** (like React, Astro, or Slint) provides the overall skeleton your app lives inside. | A library is a power drill; a framework is the house frame. |
| **Local-First** | Software that saves and runs directly on your own device first (zero loading screens, works offline) and syncs to other devices in the background. | Keeping your notebook in your backpack instead of driving to a library every time you want to write. |
| **CRDT** *(Conflict-free Replicated Data Type)* | A special data structure that lets multiple devices or people edit the same file offline and mathematically merge all changes later without crashing or losing work. | Two editors marking up separate copies of a doc on airplanes and having the edits blend together cleanly upon landing. |

---

### 2. Git, GitHub & Project Management

| Term / Acronym | Plain-English Meaning | Real-World Analogy |
| :--- | :--- | :--- |
| **Git** | Free version-control software that tracks every single edit made to your project files over time. | Unlimited "Save Slots" and undo history for your entire project folder. |
| **GitHub** | A cloud website that hosts your Git projects, tracks tasks, and lets humans and AI agents collaborate safely. | Google Drive for code, with a built-in to-do board. |
| **Repository (Repo)** | The master folder for one project on GitHub, holding its code, docs, and full edit history. | A project binder. |
| **Monorepo vs. Polyrepo** | A **Monorepo** keeps multiple related apps/packages inside one shared Git repo; a **Polyrepo** gives each app its own separate repo. | One multi-tab binder vs. separate binders on a shelf. |
| **`main` (Default Branch)** | The clean, working, "live" version of your project. | The published master copy. |
| **Branch** | A safe temporary copy of your project where you build a new feature without breaking `main`. | A photocopy you mark up before editing the original. |
| **Commit** | A named save-point / snapshot of your changes. | A video game checkpoint. |
| **Push & Pull** | **Push** uploads your local commits to GitHub; **Pull** downloads the latest commits from GitHub to your computer. | Uploading and downloading saves to the cloud. |
| **Pull Request (PR) & Merge** | A **PR** proposes combining your finished Branch back into `main` so checks can verify it; **Merge** locks it in. | Submitting a draft for a quick spell-check before stapling it into the master binder. |
| **Issue & Kanban Board** | An **Issue** is a numbered task/bug ticket (`#12`); a **Kanban Board** (like GitHub Projects) displays those tickets in visual columns (`Todo` → `In Progress` → `Done`). | Sticky notes moving across a whiteboard. |
| **MVP** *(Minimum Viable Product)* | The smallest, simplest working version of your idea that proves the core concept before adding extras. | Building a drivable go-kart before adding air conditioning and heated seats. |
| **CI/CD** *(Continuous Integration / Continuous Deployment)* | Automated robots on GitHub that test, compile, and publish your app automatically every time you push code. | An automated factory quality-check and shipping line. |

---

### 3. AI Coding & Quota Concepts

| Term / Acronym | Plain-English Meaning | Why It Matters in This Playbook |
| :--- | :--- | :--- |
| **LLM** *(Large Language Model)* | The underlying AI brain (like Gemini, Claude, GPT, Qwen, or Gemma) that reads text/code and predicts responses. | Different models excel at different tiers (heavy math vs. fast edits). |
| **AI Harness / Agent** | The app or tool wrapping an LLM so it can read files, edit code, and run commands (e.g., Antigravity, Cursor, Claude Code, Codex, Hermes). | This Playbook works in *any* harness because state lives in plain Git files. |
| **Tokens & Context Window** | **Tokens** are chunks of text (~3/4 of a word). The **Context Window** is the AI's short-term working memory for a single conversation. | Stuffing too many files into the window slows the AI down and burns your quota fast. |
| **Prefill** | All the instructions, files, and chat history re-sent to the AI every time you hit Send. | Keeping `AGENTS.md` and task briefs tiny cuts prefill by 90%+. |
| **Prompt Cache** | A short-lived discount (minutes) when you send back-to-back messages in the same thread with the same model. | Switching models mid-chat or waiting 6 hours wipes the cache—which is why 6-hour crons start fresh threads. |
| **Rolling Quota** | Usage limits that refresh every few hours (e.g., 5-hour windows) or weekly. | Small atomic tasks ensure you never get cut off halfway through a giant rewrite. |
| **MCP** *(Model Context Protocol)* | A universal plug-in standard that lets an AI agent talk directly to external tools (like your calendar, database, GitHub, or Anytype). | Powerful, but every enabled MCP adds hidden prefill—disable ones you aren't using. |
| **RAG** *(Retrieval-Augmented Generation)* | Searching your own notes/docs first and handing the relevant snippets to an AI so it answers from real facts instead of guessing. | Stops AI hallucinations when querying large personal or project knowledge bases. |
| **Hallucination** | When an AI confidently invents a fake function name, file path, or fact that doesn't exist. | Prevented by Contracts, Build Gates, and atomic `Allowed Files` scopes. |
| **Atomic Task (`TASKS.md`)** | One tiny, self-contained coding step (1–2 files) with a clear pass/fail check. | Prevents AI drift and makes every step safely resumable. |
| **`AGENTS.md` & `HANDOFF.md`** | `AGENTS.md` is the short rulebook for the repo (<= 40 lines); `HANDOFF.md` is a <= 15-line note telling the next AI session where the last one stopped. | Gives any fresh AI session instant memory without reading old chat logs. |

---

### 4. Testing & Quality Assurance (QA)

| Term / Acronym | Plain-English Meaning | Real-World Analogy |
| :--- | :--- | :--- |
| **QA** *(Quality Assurance)* | The systematic process of testing and checking software to catch defects before users see them. | A restaurant manager tasting dishes and checking orders before they leave the kitchen. |
| **Bug & Regression** | A **Bug** is any flaw causing unexpected behavior; a **Regression** is when a new edit accidentally breaks a feature that *used* to work. | Fixing a leaky faucet and accidentally turning off the hot water. |
| **Unit Test** | A fast, automated test checking one tiny function or calculation in complete isolation. | Testing a single spark plug on a workbench before putting it in the engine. |
| **Integration Test** | A test checking that two or more modules work properly when connected together (e.g., API + Database). | Testing that the fuel pump actually feeds the engine. |
| **E2E Test** *(End-to-End)* | An automated test simulating a real user clicking through an entire workflow from start to finish (e.g., Playwright opening a browser, logging in, and saving a card). | Taking the finished car on a full test drive around the block. |
| **Smoke Test** | A super-fast baseline check verifying the app builds, boots, and doesn't immediately crash. | Turning the key to make sure the engine starts without catching fire. |
| **Contract Test** | A test verifying that Frontend, Backend, and SDK plugins still agree on exact data shapes and API signatures. | Checking that a plug still matches the wall outlet shape. |
| **TDD** *(Test-Driven Development)* | Writing failing tests *before* writing the implementation code, then coding until the tests pass (Red → Green → Refactor). | Writing the grading rubric before writing the essay—especially effective for keeping AI agents honest. |
| **Linter & Type-Checker** | Automated code scanners that catch typos, unused variables, style violations, and mismatched data types before you even run the app. | Spell-check and grammar-check for code. |

---

### 5. Design, Scaffolding & Deployment

| Term / Acronym | Plain-English Meaning | Real-World Analogy |
| :--- | :--- | :--- |
| **UI vs. UX** *(User Interface / User Experience)* | **UI** is how the screens and buttons *look*; **UX** is how smooth, logical, and effortless the app *feels* to use. | UI is the car's dashboard design; UX is how comfortable and intuitive it is to drive. |
| **Wireframe & Prototype** | A **Wireframe** is a rough layout blueprint; a **Prototype** is a clickable mockup or barebones playable build used to test feel before full production. | Floor plan sketch vs. cardboard walkthrough model. |
| **Shell → Frame → Page → Component** | The 4 nested layers of a clean UI: outer app chrome (**Shell**), layout zones (**Frames**), swappable routes (**Pages**), and reusable pieces like buttons/cards (**Components**). | House → Rooms → Furniture Layout → Individual Chairs. |
| **Design Tokens** | Named visual variables (`--color-primary`, `--space-4`) shared between your design tool and code so colors and spacing stay consistent everywhere. | A master paint-swatch book so every room uses the exact same shade. |
| **Auto Layout & Responsive Design** | Layout rules that automatically stretch, wrap, and resize screens cleanly across phones, tablets, and ultrawide monitors. | Elastic shelving that adjusts to fit whatever room it's placed in. |
| **DDD** *(Design-Driven Development)* | Locking visual tokens, components, and user flows in a design tool (Figma/Penpot) before writing UI code. | Finalizing the blueprints before hiring carpenters. |
| **SemVer & Date-Batch Stamp** | **SemVer** (`v1.2.0`) is the public release version; **Date-Batch** (`v26.12.17b1`) stamps the exact day and build pass internally. | Model year on the car badge vs. exact factory serial number under the hood. |
| **Cron Job / Automation** | A scheduled timer that wakes up an AI agent or script automatically (e.g., every 6 hours) even while your laptop is closed. | A recurring alarm clock for cloud robots. |
| **Docker (Container)** | Packages an app and all its required dependencies into a portable, self-contained box that runs identically on any Linux server or laptop. | A standardized shipping container. |
| **Hosting / PaaS / SaaS** | **Hosting** is the server running your app; **PaaS** (*Platform as a Service* like Cloudflare Pages, Vercel, Railway, Coolify) automates deployment; **SaaS** (*Software as a Service*) is a cloud app users access via browser/subscription. | Renting a managed storefront (PaaS) vs. owning your own building (Self-Hosted). |

---

## PART 2: INTERMEDIATE & ADVANCED DEV REFERENCE (LOOK UP AS NEEDED)

### 6. Web, Runtimes & Data Architecture

| Term / Acronym | Plain-English Meaning |
| :--- | :--- |
| **DOM** *(Document Object Model)* | The live tree of HTML elements inside a web browser that JavaScript/TypeScript updates when you click or type. |
| **SPA vs. SSR** *(Single Page App / Server-Side Rendering)* | An **SPA** loads one web page and swaps views dynamically in the browser (app-like); **SSR** pre-builds HTML on the server before sending it (faster initial load & better SEO). |
| **PWA** *(Progressive Web App)* | A website that can be installed to a phone or desktop home screen and work offline like a native app. |
| **Wasm** *(WebAssembly)* | A compact binary format that lets high-speed languages like Rust or C++ run inside a web browser—or inside secure plugin sandboxes—at near-native speed. |
| **CDN** *(Content Delivery Network)* | A global network of edge servers that caches copies of your website/images close to every visitor so pages load instantly worldwide. |
| **SQL vs. NoSQL** | **SQL** databases (SQLite, PostgreSQL) store data in strict, structured tables with relationships; **NoSQL** databases store flexible documents or key-value pairs. |
| **ORM** *(Object-Relational Mapping)* | A library (like Drizzle or SQLAlchemy) that lets you read and write database tables using normal programming code instead of raw SQL strings. |
| **IPC** *(Inter-Process Communication)* | A fast local channel (sockets, pipes, gRPC) allowing two programs on the same computer—like a UI shell and a local background daemon—to talk to each other. |
| **Latency** | The delay (usually measured in milliseconds, `ms`) between making a request and getting a response back. |

---

### 7. Security, Auth & Decentralized Sync

| Term / Acronym | Plain-English Meaning |
| :--- | :--- |
| **AuthN vs. AuthZ** *(Authentication / Authorization)* | **AuthN** proves *who you are* (logging in); **AuthZ** checks *what you are allowed to do* (permissions). |
| **OAuth & JWT** *(JSON Web Token)* | **OAuth** lets users sign in via trusted providers (like "Sign in with GitHub"); a **JWT** is a cryptographically signed digital pass proving an active logged-in session. |
| **Env Vars (`.env`)** | Environment Variables—a local, untracked file storing secret API keys and database passwords outside your Git code. |
| **E2EE** *(End-to-End Encryption)* | Data is scrambled on the sender's device and can only be unlocked by authorized recipients—even the cloud relay server cannot read it. |
| **P2P** *(Peer-to-Peer)* | Devices syncing directly with each other over Wi-Fi or the internet without needing a central corporate server in the middle. |
| **CAS & CID** *(Content-Addressable Storage / Content Identifier)* | Storing heavy files (like photos or PDFs) by their unique cryptographic fingerprint (**CID**). Prevents duplicate files and lets apps lazy-load full images only when tapped. |
| **UCAN** *(User Controlled Authorization Networks)* | Cryptographic capability tokens that grant specific, revocable permissions (e.g., "read-only access to Space X") without relying on a central login server. |

---

### 8. Engineering Habits & Principles

| Term / Acronym | Plain-English Meaning |
| :--- | :--- |
| **ADR** *(Architecture Decision Record)* | A short, permanent note (`docs/adr/`) recording *why* a major technical choice was made so future developers (and AI agents) don't undo it by accident. |
| **Refactoring** | Cleaning up and reorganizing existing code to make it simpler and easier to maintain *without* changing what the app does for the user. |
| **Technical Debt** | The future slowdown caused by taking quick, messy coding shortcuts today—just like financial debt, it accrues "interest" until paid down via refactoring. |
| **DRY** *(Don't Repeat Yourself)* | Keep every rule, formula, or component defined in one single source of truth instead of copy-pasting it in five places. |
| **KISS & YAGNI** *(Keep It Simple, Stupid / You Ain't Gonna Need It)* | Two golden guardrails against over-engineering: build the simplest solution that works today, and don't build speculative features you don't actually need yet. |
