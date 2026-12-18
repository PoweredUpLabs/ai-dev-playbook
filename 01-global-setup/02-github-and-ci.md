# GitHub & Reusable CI Standards

Distilled from Grounded-Rules · Standardized for production and workflow orchestration.

## 1. Repository & Branch Conventions

* **Default Branch Standard:** Standardize on GitHub default (`main`) for all new repositories (such as `<ORG>/<REPO>`). Legacy repositories that use `master` remain branch-agnostic and must declare their tracking branch explicitly in `AGENTS.md`. Never force-rename branches or force-push mismatched commit histories without reconciling head pointers.
* **Vendor Upstream Remotes:** When seeding or syncing a repository against a third-party project or upstream SDK, preserve the vendor remote under `upstream`. The `origin` remote must always point directly to our internal canonical GitHub repository.

```bash
# Upstream configuration pattern
git remote add upstream https://github.com/vendor/original-repo.git
git fetch upstream
```

* **Branch Protection Rulesets:** Enforce protection policies on default branches against deletion, non-fast-forward updates (`force-pushes`), and unverified commits. Set branch protection rules to require passing CI status checks while explicitly designating repo owners and org admins as bypass actors to maintain frictionless workflows for direct administrative operations.

## 2. Secrets & Access Hygiene

* **Credential Storage Scope:** Store shared keys and deployment secrets as **Organization Secrets** when operating under an organization, or scoped repo secrets for standalone components. Never embed plain-text tokens or keys in application source, commit history, issue threads, or unencrypted local `.env` files.
* **Reusable Workflow Secret Inheritance:** When invoking centralized shared workflows, supply credentials using the explicit inheritance declaration:

```yaml
jobs:
  call-reusable-workflow:
    uses: <ORG>/shared-actions/.github/workflows/ci.yml@main
    secrets: inherit
```

* Avoid hardcoding static, inflexible environment variable names inside reusable actions to prevent parameter drift across consumer repos.
* **Dual-Credential LAN Tunneling Rule:** When exposing local service endpoints (such as the Anytype Local API) over private LAN bridges or Tailscale overlay tunnels, use an independent hop authorization token rather than passing raw underlying service master keys as wire client secrets.

## 3. Reusable GitHub Actions Reference & Gotchas

Maintain only active reusable actions (Node/TypeScript CI, Rust/Cargo checks, Playwright feature suites, and production web deploys). Deprecate and remove stale stubs for superseded execution environments.

## 4. Pre-Dev CI/CD Pipeline Gate (Stage 3 Mandatory Checkpoint)

Before starting **Stage 4** feature development in any new repository, wire and verify a formal CI workflow on `main` so every micro-task commit is automatically validated:

1. **Create `.github/workflows/ci.yml`** running on `push` to `main` and `pull_request` into `main` (install dependencies → lint/type-check → build → `@core` smoke tests).
2. **Protect `main`** with a GitHub Ruleset requiring passing CI checks while granting repo owners/org admins bypass access.
3. **Verify a Green Baseline Run:** Push the minimal empty shell + smoke test (Task `0.1` / `#1`) and confirm GitHub Actions turns green before chaining any feature micro-tasks.

```yaml
# Minimal stack-agnostic starter CI workflow (.github/workflows/ci.yml)
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Add your stack setup step (actions/setup-node, dtolnay/rust-toolchain, actions/setup-python, etc.)
      - name: Build & Smoke Gate
        run: <BUILD_CMD> && <TEST_CMD>
```
