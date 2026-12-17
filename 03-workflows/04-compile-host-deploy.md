# Compile, Host & Deploy Playbook

Closing the loop from passing local tests to live websites, cloud APIs, self-hosted Docker servers, and native desktop/mobile releases.

## 1. Hosting & Deployment Options by App Type

| Target / Workload | Best Managed / Cloud Option | Best Self-Hosted / Sovereign Option | Key Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Static Sites, SPAs & Wasm** *(Astro, Vite, Three.js, Slint Wasm)* | **Cloudflare Pages** (unlimited free bandwidth) or **Vercel** (zero-config Next.js) | **Coolify / Dokploy** or **Docker Caddy/Nginx** behind Cloudflare Tunnels | Edge PaaS gives instant global CDN + PR previews; self-hosted gives full control and $0 seat scaling. |
| **Full-Stack Web Apps & APIs** *(Node/Hono, FastAPI, Go, Rust Axum)* | **Railway**, **Fly.io**, or **Cloudflare Workers** | **Coolify** (Apache-2.0, plain Docker/SSH) or **Dokploy** (Apache-2.0, Docker Swarm + Nixpacks/Buildpacks) | Managed PaaS eliminates server ops; Coolify/Dokploy give a Vercel-like Git-push experience on any $5 VPS or home NAS. |
| **Local-First / Home Lab Services** *(Docker Compose, AI Daemons, Sync Relays)* | Managed VPS (Hetzner / DigitalOcean / Oracle Free Tier) | **Linux NAS + Docker Compose + Tailscale** (private mesh) or **Cloudflare Tunnels** (public HTTPS, zero open router ports) | Tailscale keeps private tools invisible on the public internet; Cloudflare Tunnels expose public routes safely. |
| **Native Desktop Apps** *(Rust/Slint, Tauri, C++, Electron)* | **GitHub Releases** (automated via GitHub Actions OS matrix) | Self-hosted release server + update manifest (`latest.json`) | Build Windows (`.exe`/`.msi`), macOS (`.dmg`), and Linux (AppImage/PKGBUILD) in parallel CI runners. |
| **Mobile Apps** *(Expo/React Native, Flutter, Native)* | **Expo EAS Build** / Apple App Store & Google Play | **GitHub Actions** building signed `.apk` artifacts for direct sideloading | Store review adds lead time; keep a direct-APK or TestFlight preview track for rapid testing. |

## 2. Self-Hosted PaaS Comparison: Coolify vs. Dokploy vs. Raw Docker Compose

When Git-push deploys, automated SSL provisioning, PR preview environments, and one-click database management are required on dedicated hardware or private servers:

* **Coolify (v4+):** Apache-2.0 licensed, free self-hosted platform with complete feature access (including OIDC authentication, audit logging, S3/SFTP scheduled backups, and 280+ pre-configured application templates). Directly interfaces with standard Docker containers and orchestrates remote nodes over SSH. Broad ecosystem and active community.
* **Dokploy:** Apache-2.0 licensed, lightweight alternative built on TypeScript and Next.js, leveraging **Docker Swarm** under the hood for multi-node clustering and native rolling zero-downtime updates. Native compilation support includes Nixpacks, Dockerfiles, Compose files, and Heroku/Paketo buildpacks.
* **Raw `docker-compose.yml` + Caddy/Nginx:** Optimal configuration for absolute minimal host memory overhead, zero control plane attack surface, and entirely declarative, Git-versioned infrastructure-as-code deployments.

## 3. Standard Compile & Release Pipeline (GitHub Actions)

Maintain deterministic compilation and release execution aligned with the Playbook's [**Dual-Track Versioning**](../02-project-templates/02-dewey-codes-and-versioning.md):

* **Stage 1: Validation Trigger (Pull Request / Push to `main`):**
  * Execute parallelized builds and `@core` smoke suites (`npm run build`, `cargo check --workspace && cargo test`, `pytest`).
  * Enforce strict lint and type-checking gates before downstream packaging.
* **Stage 2: Transient Preview Environments (Web Targets):**
  * Automatically push PR heads to ephemeral deployment URLs (via Cloudflare Pages previews, Vercel preview environments, or dynamic Coolify/Dokploy staging targets).
* **Stage 3: Production Release Tagging (`vMAJOR.MINOR.PATCH`):**
  * Advance the project SemVer tag (e.g., `v0.2.0`) and inject the Date-Batch stamp (`vYY.MM.DDbX`) directly into `.build-meta.json`.
  * Trigger cross-platform CI matrix compilation for production bundles, push versioned container images to GHCR, and bundle multi-OS native release binaries.
  * Publish the structured GitHub Release alongside an automated changelog mapped to closed issues and pull requests.

## 4. Pre-Deploy Verification Checklist

Complete these operational verification items prior to promoting any release candidate into production:

* **Zero-Error Build & Tests:** Clean-slate CI runners complete full compilation and all `@core` test suites successfully without local state dependency.
* **Secrets & Environment Audit:** All configuration values are externalized; `.env.example` is fully synchronized with no hardcoded credentials or access tokens committed to version control.
* **Database Backup & Migration Dry-Run:** Any required schema migrations are staged and verified against an isolated production backup before applying migrations against live storage.
* **Dual-Track Version Stamped:** SemVer identifier (`vX.Y.Z`) and corresponding Date-Batch stamp (`vYY.MM.DDbX`) are synchronized across release notes, metadata files, and project handoff records.
* **Health Check & Telemetry Active:** Live `/health` response codes confirm healthy container orchestration, and client-side error-monitoring pipelines run clean without uncaught runtime exceptions.
* **Rollback Path Confirmed:** A verified, instantly restorable previous release artifact (Docker digest, prior edge deployment ID, or tagged binary) is documented and operational.
