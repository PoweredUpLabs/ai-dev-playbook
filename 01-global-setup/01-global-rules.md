# Global AI Rules (Antigravity, Cursor & Claude Code)

## 1. The Global vs. Project Split

* **Global Rules (This File):** Universal engineering hygiene applying across any repo regardless of stack. Keep under ~25 lines when pasted into IDE user rules.
* **Project `AGENTS.md` (Per-Repo, <= 40 lines):** Project-specific invariants, architecture constraints, and build/test commands. Never duplicate global rules here.
* **Zero Bloat / Scoped Rules:** Scope agent rules by file globs or path triggers rather than applying globally, ensuring rules only load when modifying relevant files.

## 2. Copy-Paste Global Rules Block (User Rules / Instructions)

```markdown
### Global AI Engineering Rules
1. **Atomic Micro-Task Chaining:** Work one scoped micro-task at a time, strictly editing only its `Allowed Files`, passing the build/test gate, committing & pushing, and updating `HANDOFF.md` after every task—then chain immediately into the next unchecked task until `TASKS.md` is complete, a human blocker arises, or a 5-hour usage wall stops the run.
2. **Low-Prefill Hygiene:** Read only `AGENTS.md`, `HANDOFF.md`, `TASKS.md`, the active brief, and target files—never full specs or archives.
3. **Interrupted-Run Recovery:** Run `git status` first; resolve or cleanly reset uncommitted dirty diffs before starting new work.
4. **Mandatory Build Gate:** Never commit broken code; verify the repo build/type-check/test commands pass with zero errors.
5. **GitHub Default Branch:** Default to `main` unless `AGENTS.md` explicitly declares another branch; never force-push protected branches.
6. **Zero Secrets:** Never write API keys, tokens, or credentials into git, logs, or chat; use environment variables.
7. **Rolling Handoff Cap:** Keep `HANDOFF.md` strictly <= 15 lines (Completed, Last Commit, Version/Date Stamp, Next Task, Blockers).
8. **Fail-Closed & Tokenized UI:** Enforce fail-closed defaults; in UI code, use centralized tokens instead of magic values or arbitrary colors.
```

## 3. IDE & Sandbox Settings Checklist

* **Antigravity:** Enable Context/Quota indicators, disable unused MCP tools/skills per project, and keep an active `.antigravityignore` at root.
* **Cursor:** Paste Section 2 into User Rules, maintain `.cursorignore` (ignoring build artifacts and large specs), and prefer targeted file references over full codebase indexing.
* **Claude Code:** Place Section 2 into global instructions or root configuration, ensuring ignore lists exclude dependency directories and artifact folders.
