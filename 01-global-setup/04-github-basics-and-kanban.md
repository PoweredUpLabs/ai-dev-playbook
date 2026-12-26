# GitHub Basics, Kanban & Project Management

## 1. Why Project Management & Kanban Sit at the Core of AI Development

AI coding agents are fast, but without a structured task board they drift off-scope, duplicate work, or lose the thread when a rolling quota resets. Putting Issue Tracking + a Kanban Board at the foundation of your workflow solves three problems immediately:

* **Single Source of Truth:** Every feature, bug, and atomic sub-task lives as a numbered ticket (`#12`) instead of getting buried in chat history.
* **Visual Momentum:** Seeing work flow across `Backlog` → `Ready` → `In Progress` → `In Review` → `Done` keeps humans and AI agents aligned on what happens next.
* **Automated Handoffs:** When code commits and Pull Requests reference ticket IDs (e.g., `Closes #12`), your board updates itself automatically—bridging your repo's `TASKS.md` with human-readable project tracking.

## 2. GitHub 101: Plain-English Glossary for Beginners

If you are brand new to GitHub, think of it as **cloud-hosted save slots + version history for your code**, with a built-in to-do board attached. You do not need to memorize terminal commands—modern AI agents (Antigravity, Cursor, Claude Code) handle Git operations for you and can explain every step before running it.

| Term | Plain-English Meaning | How AI Helps You Use It |
| :--- | :--- | :--- |
| **Repository (Repo)** | The master project folder hosted on GitHub (contains your code, docs, and history). | Ask your AI to initialize the repo, write `.gitignore`, and push the first commit. |
| **`main` (Default Branch)** | The clean, working "live" version of your project. | Global rules protect `main` by requiring passing builds before any push. |
| **Branch** | A safe copy/sandbox of your project where you build a new feature without breaking `main`. | Tell your AI: *"Create a feature branch for task 1.2"*—it handles naming and switching. |
| **Commit** | A named save-point / snapshot of your changes (like a video game checkpoint). | AI writes clear commit messages summarizing what changed and links the issue (`Closes #12`). |
| **Push & Pull** | **Push** uploads your local commits to GitHub; **Pull** downloads the latest commits from GitHub (or cloud agents) to your machine. | Cloud agents push automatically; locally just run `git pull` (or ask your AI to sync). |
| **Pull Request (PR)** | A formal proposal to review and merge a feature branch into `main`. | AI runs `gh pr create` with a clean summary, test results, and linked Kanban issue. |
| **Merge** | Combining a reviewed branch back into `main` once checks pass. | AI resolves merge conflicts line-by-line and explains the diff before finalizing. |
| **Issue** | A tracked task, feature request, or bug ticket with a unique number (`#1`, `#2`, etc.). | AI can read an issue directly (`gh issue view 12`) to scope its next atomic task. |
| **GitHub Projects** | A built-in Kanban board, table, and roadmap view that pulls your Issues and PRs automatically. | Built-in GitHub automations move cards across columns as PRs open and merge. |

## 3. Default Playbook Recommendation: GitHub Projects (Native Kanban)

For solo builders, open-source projects, and AI-first workflows, **GitHub Projects** is the Playbook's default recommendation:

* **Zero Friction & Free:** Included free with GitHub—no extra accounts, webhooks, or paid seats required to start.
* **Native Code-to-Board Automation:** Issues and Pull Requests *are* the cards. Built-in workflows automatically move cards to **In Progress** when assigned/branched, **In Review** when a PR opens, and **Done** when a PR merges with `Closes #<issue>`.
* **AI-Native CLI Access:** Agents can inspect issues and board status directly via the official GitHub CLI (`gh issue list`, `gh project item-list`) without heavy third-party MCP schemas bloating prefill.

### 5-Minute GitHub Projects Quick Start

* **Step 1 — Create Your Repo:** On github.com, click **New Repository**, keep default branch `main`, and add a README.
* **Step 2 — Create a Kanban Board:** Open the repo's **Projects** tab → **New Project** → choose the **Board** template (`Todo`, `In Progress`, `Done`; optionally add `Backlog` and `In Review`).
* **Step 3 — Turn On Built-In Automations:** Click `...` → **Workflows** inside your Project and enable:
  * *Item added to project* → Set status to `Todo`
  * *Pull request linked to issue* → Set status to `In Review`
  * *Item closed* / *Pull request merged* → Set status to `Done`
* **Step 4 — Link Atomic Tasks to Issues:** Reference the GitHub Issue number right in `TASKS.md` (e.g., `1.2 (#4)`) and include `Closes #4` in your commit or PR description so the Kanban board stays 100% in sync automatically.

## 4. Alternative Project Management Suites & GitHub Integration Matrix

Already working inside another project management tool or collaborating with non-developers? Keep **GitHub** as your code/issue engine and connect it to your preferred PM suite using the integration depth and selection criteria below:

| Tool | GitHub Integration Depth | Best-Fit Criteria | Setup & AI Workflow Notes |
| :--- | :--- | :--- | :--- |
| **GitHub Projects** *(Playbook Default)* | **Native (Built-In)** — zero external sync; auto-moves cards on Issue/PR events. | Solo devs, open-source repos, and AI-driven workflows wanting zero overhead. | Free with GitHub. Agents use `gh` CLI directly; zero extra MCP bloat. |
| **Linear** | **Native Bidirectional** — instant webhook sync on branch, commit, PR open, and merge. | Fast-moving software/product teams wanting keyboard speed, Cycles, and clean triage. | Connect GitHub org in Linear Settings; reference `LIN-123` in branch/PR titles to auto-close tickets. |
| **Jira** | **App Integration (Smart Commits)** — official GitHub for Jira app syncs branches, commits, and PRs. | Enterprise Agile teams with complex approval workflows, compliance, or multi-team reporting. | Include Jira issue keys (`PROJ-42`) in commit messages and PR titles; configure transition rules once. |
| **ClickUp** | **App-Level / Automation** — links commits, branches, and PRs to task cards; board moves via ClickUp Automations. | Cross-functional all-in-one workspaces combining docs, goals, and dev tasks. | Connect GitHub in ClickUp Integrations; include `#task_id` in commit/PR messages to attach activity. |
| **Monday.com (`monday dev`)** | **App Integration + No-Code Automations** — syncs GitHub Issues/PRs into visual boards & dashboards. | Visual-first teams and companies already running CRM/Ops/Service on Monday.com. | Use `monday dev` GitHub integration recipes (Standard+ plans) to trigger column status changes on PR merge. |
| **Asana** | **App-Level Link** — attaches GitHub PR status and merge state directly onto Asana tasks. | Marketing, operations, and cross-functional teams tracking launches alongside dev milestones. | Connect the GitHub for Asana app; paste PR URLs or use GitHub Actions to update Asana tasks on release. |
| **Plane** *(Open-Source)* / **Anytype** *(Local-First PKM)* | **Webhook / One-Way Sync Script** — syncs issues or mirrors local PKM Kanban cards into GitHub Projects. | Privacy-first or self-hosted builders who keep their personal source of truth local. | Keep your local tool as the master planner and run a lightweight one-way sync script to GitHub Issues/Projects. |

## 5. Keeping Project Management Low-Prefill for AI Agents

* **Do NOT enable heavy PM MCP servers on every coding turn** if you don't need them—tool schemas eat your 5-hour quota silently.
* **Sync at Milestone Boundaries:** Let your Kanban board (GitHub Projects, Linear, Jira, etc.) hold high-level features and epics, while your repo's `TASKS.md` + `docs/tasks/X.Y.md` holds the ultra-light atomic steps for the current sprint.
* **Standard Commit Convention:** Always end task commits/PRs with the ticket reference (`Closes #12`, `Fixes LIN-45`, or `PROJ-42`) so any connected board updates itself automatically with zero manual dragging.

## 6. Multi-Agent Swarm Handoffs (GitHub Issue Comments vs. `HANDOFF.md`)

When several AI agents (e.g., Claude, Cursor, Antigravity, Grokbot) swarm one repository in parallel—each on its own branch—a single shared `HANDOFF.md` becomes a merge-conflict magnet. Every agent touching the same file fights for the same diff.

**Default for multi-agent swarms:** Post each concise handoff as a **GitHub issue comment** on the issue just completed (or on that lane’s tracker issue), not as another commit to `HANDOFF.md`.

Keep each comment to **≤15 lines**:

* **What shipped** — branch/PR link and one-line summary.
* **Checks run** — build, lint, tests, or “not run (reason).”
* **Next unblocked issue** — issue number and lane, or a clear **blocker** if nothing is unblocked.

Reserve repo-root `HANDOFF.md` for **single-agent** workflows only, where one harness owns the file end-to-end.

**Pair issue-comment handoffs with lane isolation:**

* Apply **explicit agent lane labels** on issues (`Claude`, `Cursor`, `Antigravity`, `Grokbot`, `Powerline`, etc.) so triage and cron restarts know which harness owns which card.
* Scope each micro-task to **1–2 non-overlapping files** (or a single module) so parallel agents never edit the same paths on different branches.
