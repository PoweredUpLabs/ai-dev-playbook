# 6-Hour Cloud Automation & Bootstrap Playbook

## 1. Why 6-Hour Cloud `/automation` Works

* **Persists Offline:** Unlike `/schedule` (which stops when a browser tab closes), Antigravity Web's `/automation` runs on Google-managed cloud sandboxes even when your laptop is asleep or your NAS is offline.
* **Clears the 5-Hour Quota Reset:** Scheduling every 6 hours (`CRON_TZ=<YOUR_TIMEZONE> 0 */6 * * *`, using your local IANA timezone like `America/New_York`, `Europe/London`, or `UTC`) leaves a full 1-hour safety buffer past Antigravity's 5-hour rolling quota refresh.
* **Zero Context Bloat:** Running in `New conversation each run` prevents cold 6-hour-old history from being re-billed as fresh prefill.

## 2. Standard Cloud Automation Settings

| Configuration Field | Recommended Specification | Operational Rationale |
| :--- | :--- | :--- |
| **Name** | `<repo-name> 6h Micro-Step` | Consistent identification across agent fleets |
| **Schedule** | `CRON_TZ=<YOUR_LOCAL_TIMEZONE> 0 */6 * * *` | 6-hour execution cycle avoiding rolling reset windows (set `<YOUR_LOCAL_TIMEZONE>` to your IANA timezone such as `America/New_York`, `America/Los_Angeles`, `Europe/London`, `Asia/Tokyo`, or omit `CRON_TZ` for UTC) |
| **Runs in** | `New conversation each run` | Flushes state to avoid cold-history prefill bloat |
| **Default Model** | `Gemini 4 Neon` | Primary execution engine; switch to Claude if weekly quota depletes |
| **Permission Test Run** | Mandatory Initial Approval | Pre-approves `git`, `npm`/`cargo`, and disk writes for headless runs |

## 3. Brick-Proof Guardrails

* **Strict 1-Sub-Task Cap:** Each wake-up executes at most one unchecked `[ ]` row from `TASKS.md` and touches only its explicitly designated `Allowed Files`.
* **Interrupted-Run Recovery:** Every execution initializes with `git status`. If a previous cycle encountered a mid-edit quota cutoff, the fresh cycle either completes the in-flight change or executes a clean reset before taking on new work.
* **Auto-Stop Gate:** Once every item in `TASKS.md` is marked `[x]`, the runner outputs `BUILD COMPLETE — disable this automation` and halts immediately, preventing quota exhaustion on completed targets.

## 4. Reusable One-Shot Bootstrap Prompt Template

Create a Remote Project in `antigravity.google.com`, attach your GitHub repo and Google Drive specification folder, and paste the following operational instruction set:

```text
You are setting up a cloud-first, ultra-low-prefill development pipeline for `<ORG/REPO>` on default branch `<DEFAULT_BRANCH>`.

### Step 0: Interactive Setup Questionnaire
Before writing or modifying any repository files, pause and prompt the user to confirm or provide the following project variables:
1. GitHub repository identifier (`<ORG/REPO>`) and default branch (default: `main`).
2. Tech stack and verification build command (e.g., `npm run build`, `cargo check --workspace`, `pytest`, `go build ./...`; or pick a starter stack from `02-project-templates/04-base-tech-stacks.md` if undecided).
3. Testing framework and smoke test command (per `02-project-templates/03-decisions-adr-and-qa.md` Multi-Stack QA Matrix, e.g., `npm test`, `cargo test`, `pytest tests/smoke`).
4. Project Management & Kanban suite (Default recommendation: GitHub Projects Kanban + Issues; or specify Linear, Jira, ClickUp, Monday.com, Asana, Plane, or Anytype per `01-global-setup/04-github-basics-and-kanban.md` so ticket IDs and commit-closing rules are wired into `TASKS.md`).
5. Local IANA timezone for the 6-hour cron (`CRON_TZ=<YOUR_LOCAL_TIMEZONE>`, e.g., `America/New_York`, `Europe/London`, or omit `CRON_TZ` to default to UTC).
6. Optional modules to include or omit in `AGENTS.md` (Base Dewey codes, Decision Queue/ADRs, Dual-Track Versioning, Figma-to-Code) to ensure `AGENTS.md` strictly adheres to the <= 30–40 line budget.

Wait for the user's response before proceeding to Step 1.

### Step 1: Pull Spec Once & Slice Into Atomic Briefs
1. Read `<DRIVE_SPEC_NAME>` from the attached Google Drive folder (or local path) and save it to `SPEC.md` in the repo root (or draft `SPEC.md` from a plain-English description using `02-project-templates/00-creating-a-project-spec.md`).
2. Slice `SPEC.md` into small, self-contained task briefs inside `docs/tasks/` (`1.1.md`, `1.2.md`, ...), each <= 50 lines, containing ONLY the exact interfaces, formulas, and exit checks needed for that single sub-task.
3. Create `.antigravityignore` ignoring dependency/build directories (`node_modules/`, `dist/`, `target/`), `.git/`, and `SPEC.md`.
4. Create `TASKS.md` with columns: `Done | ID | Scope | Allowed Files | Target Model | Exit Check` (incorporating ticket IDs where applicable).
5. Create `HANDOFF.md` (<= 15 lines) tracking Release/Build Stamp (`v0.1.0` / `vYY.MM.DDb1`), Last Completed Sub-Task, Last Passing Commit, Next Sub-Task, and Blockers.
6. Create a concise `AGENTS.md` (<= 30–40 lines) incorporating the confirmed tech stack, `<BUILD_AND_TEST_COMMAND>`, non-negotiable invariants, low-prefill read rules, and the 1-task-per-run execution loop.
7. Commit and push all setup files to `<DEFAULT_BRANCH>`.

### Step 2: Arm the 6-Hour Cloud Automation
Use `/automation` to create:
- Name: `<REPO> 6h Micro-Step`
- Schedule: `CRON_TZ=<YOUR_LOCAL_TIMEZONE> 0 */6 * * *` (or `0 */6 * * *` for UTC)
- Runs in: `New conversation each run`
- Model: `Gemini 4 Neon`
- Prompt: "Read `AGENTS.md`, `HANDOFF.md`, and `TASKS.md`. If all items in `TASKS.md` are `[x]`, output 'BUILD COMPLETE — disable this automation' and exit immediately. Otherwise run `git status`, read ONLY the single next `docs/tasks/X.Y.md` brief and its `Allowed Files`, complete that ONE sub-task, verify `<BUILD_AND_TEST_COMMAND>` passes with zero errors, commit and push to `<DEFAULT_BRANCH>`, check `[x]` in `TASKS.md`, update `HANDOFF.md` (incrementing Date-Batch stamp), and stop."
- Execute the one-time permission test run now so `git`, build tools, and file writes are pre-approved.
```
