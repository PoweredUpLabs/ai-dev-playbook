# Chained Micro-Tasks, 5-Hour Resume Timer & Bootstrap Playbook

## 1. How Continuous Micro-Task Chaining + the 5-Hour Resume Timer Work

Rather than stopping after a single micro-task and waiting hours with unused quota, the Playbook combines **back-to-back micro-task chaining** with a **5-hour quota-reset resume timer**:

* **Chain Micro-Tasks Back-to-Back Until Done or Usage Runs Out:** During an active session, the agent works through `TASKS.md` one tiny micro-task (1–2 files) at a time—running the build/test gate, committing & pushing, checking `[x]` in `TASKS.md`, and updating the `<= 15`-line `HANDOFF.md` after **every single task**—and immediately chains straight into the next unchecked `[ ]` task back-to-back-to-back until either:
  1. Every task in `TASKS.md` is `[x]` (`BUILD COMPLETE`),
  2. A human decision/blocker is hit (logged in `HANDOFF.md` / `docs/DECISIONS_QUEUE.md`), or
  3. The session hits a **5-hour rolling usage wall**.
* **5-Hour Resume Timer (Only to Restart After a Usage Wall):** Set a recurring **5-hour timer** (`CRON_TZ=<YOUR_LOCAL_TIMEZONE> 0 */5 * * *`, reset/re-anchored at the top of a new quota cycle) strictly as a safety-net restarter. When the active chain runs out of usage and stops, the next 5-hour timer firing wakes up right after the rolling quota resets, recovers any interrupted partial diff via `git status`, reads `HANDOFF.md` + `TASKS.md`, and **restarts the back-to-back micro-task chain**.
* **Persists Offline & Zero Cold-History Bloat:** Antigravity Web's `/automation` runs on Google-managed cloud sandboxes even when your laptop is asleep. Running each 5-hour resume trigger in **`New conversation each run`** prevents stale 5-hour-old conversation history from being re-billed as uncached prefill, while chaining tasks inside each active window keeps the prompt cache warm.

## 2. Standard 5-Hour Resume Timer Settings

| Configuration Field | Recommended Specification | Operational Rationale |
| :--- | :--- | :--- |
| **Name** | `<repo-name> 5h Chain Resume` | Consistent identification across agent fleets |
| **Schedule** | `CRON_TZ=<YOUR_LOCAL_TIMEZONE> 0 */5 * * *` *(reset at the top of a new 5-hour cycle)* | Matches the 5-hour rolling quota reset window to restart the micro-task chain after hitting a usage wall (set `<YOUR_LOCAL_TIMEZONE>` to your IANA timezone such as `America/New_York`, `America/Los_Angeles`, `Europe/London`, `Asia/Tokyo`, or omit `CRON_TZ` for UTC) |
| **Overlap Guard** | `skip_if_still_running: true` *(or check active run)* | Prevents the timer from colliding with a micro-task chain that is still actively running and has not hit a usage wall |
| **Runs in** | `New conversation each run` | Flushes cold 5-hour-old history on resume so prefill starts tiny (`~1,500–3,000` tokens) |
| **Default Model** | `Gemini 4 Neon` | Primary execution engine; switch to Claude if weekly quota depletes |
| **Permission Test Run** | Mandatory Initial Approval | Pre-approves `git`, `npm`/`cargo`, and disk writes for headless runs |

> **Tip — Resetting the Timer at the Top:** Whenever you manually kick off a fresh sprint after a pause, reset/re-anchor the 5-hour timer to the top of your new quota window (or fire once 5 hours after hitting the wall) so the automatic restart aligns right after your 5-hour usage bucket refreshes.

## 3. Brick-Proof Chaining Guardrails

* **Atomic Checkpoint After Every Micro-Task:** Even though micro-tasks chain back-to-back, **never batch multiple tasks into one giant commit**. Every single micro-task touches only its `Allowed Files`, passes `<BUILD_AND_TEST_COMMAND>`, commits & pushes, marks `[x]` in `TASKS.md`, and updates `HANDOFF.md` *before* starting the next task in the chain. If the usage wall hits mid-task #4, tasks #1–#3 are already safely pushed to GitHub.
* **Interrupted-Run Recovery:** Every 5-hour resume wake-up initializes with `git status`. If the previous chain hit a usage wall mid-edit, the fresh run either completes the in-flight micro-task cleanly or resets the partial diff before restarting the chain.
* **Auto-Stop Gate:** Once every item in `TASKS.md` is marked `[x]`, the runner outputs `BUILD COMPLETE — disable this automation` and halts immediately, preventing wasted runs on completed projects.

## 4. Reusable One-Shot Bootstrap Prompt Template

Create a Remote Project in `antigravity.google.com`, attach your GitHub repo and Google Drive specification folder, and paste the following operational instruction set:

```text
You are setting up a cloud-first, ultra-low-prefill development pipeline for `<ORG/REPO>` on default branch `<DEFAULT_BRANCH>`.
Treat `PoweredUpLabs/ai-dev-playbook` as strictly READ-ONLY—write all generated files ONLY inside `<ORG/REPO>` and never commit project files into the Playbook repo.

### Step 0: Interactive Setup Questionnaire
Before writing or modifying any repository files, pause and prompt the user to confirm or provide the following project variables:
1. GitHub repository identifier (`<ORG/REPO>`) and default branch (default: `main`).
2. Tech stack and verification build command (e.g., `npm run build`, `cargo check --workspace`, `pytest`, `go build ./...`; or pick a starter stack from `02-project-templates/04-base-tech-stacks.md` if undecided).
3. Testing framework and smoke test command (per `02-project-templates/03-decisions-adr-and-qa.md` Multi-Stack QA Matrix, e.g., `npm test`, `cargo test`, `pytest tests/smoke`).
4. Project Management & Kanban suite (Default recommendation: GitHub Projects Kanban + Issues; or specify Linear, Jira, ClickUp, Monday.com, Asana, Plane, or Anytype per `01-global-setup/04-github-basics-and-kanban.md` so ticket IDs and commit-closing rules are wired into `TASKS.md`).
5. Local IANA timezone for the 5-hour quota-reset resume timer (`CRON_TZ=<YOUR_LOCAL_TIMEZONE>`, e.g., `America/New_York`, `Europe/London`, or omit `CRON_TZ` to default to UTC).
6. Optional modules to include or omit in `AGENTS.md` (Base Dewey codes, Decision Queue/ADRs, Dual-Track Versioning, Figma-to-Code) to ensure `AGENTS.md` strictly adheres to the <= 30–40 line budget.

Wait for the user's response before proceeding to Step 1.

### Step 1: Pull Spec Once, Set Up Kanban & Slice Into Atomic Briefs (Stages 1–2)
1. Read `<DRIVE_SPEC_NAME>` from the attached Google Drive folder (or local path) and save it to `SPEC.md` in `<ORG/REPO>` root (or draft `SPEC.md` from a plain-English description using `02-project-templates/00-creating-a-project-spec.md`).
2. Set up the **GitHub Projects Kanban board** (`Backlog` -> `Ready` -> `In Progress` -> `In Review / QA` -> `Done`) and create numbered GitHub Issues for Stage 3 Pre-Dev CI/Smoke (`#1`), Milestone 1 micro-tasks, and the Milestone `QA-1` Review Gate.
3. Slice `SPEC.md` into small, self-contained task briefs inside `docs/tasks/` (`1.1.md`, `1.2.md`, ...), each <= 50 lines, containing ONLY the exact interfaces, formulas, and exit checks needed for that single sub-task.
4. Create `.antigravityignore` (and ensure `.gitignore` includes) dependency/build directories (`node_modules/`, `dist/`, `target/`), `.git/`, `.ai-dev-playbook/`, and `SPEC.md`.
5. Create `TASKS.md` with columns: `Done | ID | Stage / Issue | Scope | Allowed Files | Target Model | Exit Check`—starting with Task `0.1` (`Stage 3 · #1` Pre-Dev CI/CD & `@core` smoke test) and inserting a `QA-X` (`Stage 5 · Periodic QA Review Gate`) row at every milestone or every 3–5 micro-tasks.
6. Create `HANDOFF.md` (<= 15 lines) tracking `Current Dev-Cycle Stage` (`Stage 3 — Pre-Dev CI/CD & Smoke Validation`), Release/Build Stamp (`v0.1.0` / `vYY.MM.DDb1`), Last Completed Task, Last Passing Commit, Next Task / QA Gate, and Blockers.
7. Create a concise `AGENTS.md` (<= 35 lines) incorporating the confirmed tech stack, `<BUILD_AND_TEST_COMMAND>`, non-negotiable invariants, low-prefill read rules, Stage 3 Pre-Dev CI gate, and the chained micro-task loop that pauses at `QA-X` Periodic QA Review Gates.
8. Remove any temporary `.ai-dev-playbook/` drop-in folder if one was created, commit and push all setup files to `<ORG/REPO>` on `<DEFAULT_BRANCH>`, and remind the user to detach `PoweredUpLabs/ai-dev-playbook` from their cloud workspace.

### Step 2: Pass Stage 3 Pre-Dev CI/Smoke Gate, Arm 5-Hour Resume Timer & Start Stage 4 Chain
1. Complete Task `0.1` (`#1`): wire `.github/workflows/ci.yml` (`01-global-setup/02-github-and-ci.md`), branch protection on `<DEFAULT_BRANCH>`, minimal empty app shell, and `@core` smoke test (`02-project-templates/03-decisions-adr-and-qa.md`). Confirm a **green CI run on GitHub** and Kanban auto-close before advancing `HANDOFF.md` to `Stage 4`.
2. Use `/automation` (or scheduled triggers) to create a 5-hour resume timer—reset at the top of each new quota cycle—solely to restart the chain whenever a run hits a 5-hour usage wall:
   - Name: `<REPO> 5h Chain Resume`
   - Schedule: `CRON_TZ=<YOUR_LOCAL_TIMEZONE> 0 */5 * * *` (or `0 */5 * * *` for UTC; reset at the top of the cycle when starting fresh)
   - Overlap Guard: `skip_if_still_running: true` (do not interrupt an active chain)
   - Runs in: `New conversation each run`
   - Model: `Gemini 4 Neon`
   - Prompt: "Read `AGENTS.md`, `HANDOFF.md`, and `TASKS.md`. If all items in `TASKS.md` are `[x]`, output 'BUILD COMPLETE — disable this automation' and exit immediately. Otherwise run `git status` to recover or cleanly reset any interrupted partial diff, verify Stage 3 CI/Smoke is complete, then enter the Stage 4 micro-task chain loop: for each next unchecked `[ ]` row in `TASKS.md`, if it is a `QA-X` Periodic QA Review Gate row, run the full Stage 5 QA checklist, move the milestone card to `In Review / QA`, update `HANDOFF.md` with results, and PAUSE for human sign-off. Otherwise read ONLY that `docs/tasks/X.Y.md` brief and its `Allowed Files`, implement it, verify `<BUILD_AND_TEST_COMMAND>` passes with zero errors, commit and push to `<DEFAULT_BRANCH>` (with `Closes #<issue>`), check `[x]` in `TASKS.md`, and update `HANDOFF.md` (incrementing Date-Batch stamp). Immediately chain into the next unchecked `[ ]` micro-task back-to-back until hitting a `QA-X` gate, all tasks `[x]`, a human blocker, or a 5-hour usage wall."
   - Execute the one-time permission test run now so `git`, build tools, and file writes are pre-approved, then start the initial Stage 4 micro-task chain immediately.
```
