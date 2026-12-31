<div align="center">

<img src="https://tarianihub.me/logo.png" alt="Tariani Hub Logo" width="96" />

# Tariani Hub

**A modern Git forge, push-to-deploy host, secret scanner, and CI suite in a single Node.js application.**

Host repositories, review cross-fork pull requests, scan secrets on public *and* private Forges for free, run zero-execution CI pipelines, and ship live apps on every `git push`.

<p>
  <a href="https://tarianihub.me"><strong>Live Demo</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://tarianihub.me/?view=guide"><strong>Documentation</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://tarianihub.me/?view=anvil"><strong>The Anvil</strong></a> &nbsp;&middot;&nbsp;
  <a href="#quick-start"><strong>Quick Start</strong></a> &nbsp;&middot;&nbsp;
  <a href="#architecture"><strong>Architecture</strong></a>
</p>

<p>

  <img src="https://img.shields.io/badge/Security-Hardened-facc15?style=flat-square&labelColor=0f1218" alt="Security Hardened" />
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=node.js&logoColor=white&labelColor=0f1218" alt="Node.js 20+" />
  <img src="https://img.shields.io/badge/Express-4.21-facc15?style=flat-square&logo=express&logoColor=white&labelColor=0f1218" alt="Express 4.21" />
  <img src="https://img.shields.io/badge/PostgreSQL-Neon-4169E1?style=flat-square&logo=postgresql&logoColor=white&labelColor=0f1218" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-Pre--compiled-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white&labelColor=0f1218" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Live-tarianihub.me-eab308?style=flat-square&labelColor=0f1218" alt="Live at tarianihub.me" />
</p>

</div>

---

## Product Tour
<P>Live Code EDitor FOr Free</P>
<img width="1917" height="901" alt="image" src="https://github.com/user-attachments/assets/9ec7ae8c-14e8-4866-bad2-13e4e8fca9ca" />


Real screenshots captured directly from **[tarianihub.me](https://tarianihub.me)**:

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://tarianihub.me/screenshots/01-forge.png" alt="Forge code browser with live production URL banner" />
      <p align="center"><sub><strong>Forges &amp; GitHub Sync</strong> &mdash; Browse files, commits, branches, contributors, and surfaced live deployment links.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="https://tarianihub.me/screenshots/03-shield.png" alt="Tariani Shield security scan graded A+ 100/100" />
      <p align="center"><sub><strong>Tariani Shield</strong> &mdash; Free secret &amp; security scanning on both <em>public and private</em> Forges with masked snippets.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://tarianihub.me/screenshots/02-anvil.png" alt="The Anvil community live app showcase" />
      <p align="center"><sub><strong>The Anvil</strong> &mdash; Launchpad feed where deployed Forges ship with <em>Try Live</em> buttons, filters, and upvotes.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="https://tarianihub.me/screenshots/04-docs.png" alt="Searchable 9-page documentation center" />
      <p align="center"><sub><strong>Documentation Center</strong> &mdash; Built-in 9-page searchable docs covering Git, Shield, Pipelines, Deploy, and Security.</sub></p>
    </td>
  </tr>
</table>

---

## Why Tariani Hub?

Most Git hosts stop at storing code. Tariani Hub combines **source hosting, instant deployment, security scanning, CI validation, and AI code assistance** in one lightweight self-hostable stack designed to run even on free-tier infrastructure.

| Capability | Typical Free Git Host | Tariani Hub |
| --- | --- | --- |
| Real Git Smart HTTP (`clone` / `push`) | Yes | Yes (`git-http-backend` + PAT) |
| Built-in push-to-deploy static &amp; app hosting | Separate service required | **Built-in** (`/apps/<owner>/<repo>/`) |
| Secret scanning on **private** repos | Paid add-on | **Free** (Tariani Shield) |
| Safe zero-execution CI pipelines | External runner / minutes cap | **Built-in** (5 stages + `.tariani/pipeline.yml`) |
| Live product launchpad for deployed apps | None | **The Anvil** (live buttons + upvotes) |
| Cross-fork PRs, inline review &amp; AI bug fixer | Partial / paid AI | **Built-in** (Forge AI via Gemini / NVIDIA) |
| Email OTP signup, Forgot Password &amp; TOTP 2FA | Standard | **Built-in** (Resend HTTP API + recovery codes) |
| Full folder drag-and-drop web upload | Single/limited files | **Recursive folder upload** (skips `node_modules/`, `.git/`) |

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["Clients"]
    Browser["Web UI (Vanilla SPA + static app.css)"]
    GitCLI["Git CLI (Smart HTTP + PAT)"]
  end

  subgraph Core["Tariani Hub Server (server.js)"]
    GitCGI["git-http-backend\n(mounted BEFORE express.json)"]
    API["Express REST API\n(routes/ + auth + PRs + AI)"]
    Libs["Modular Engine (lib/)\nShield · Pipelines · Review\nTOTP · Email OTP · Webhooks"]
    Sandbox["/apps/:owner/:repo/\nOpaque-Origin CSP Sandbox"]
  end

  subgraph Infra["Backing Services (all optional / free-tier friendly)"]
    PG["Neon PostgreSQL\n(users, metadata, PRs, deploys)"]
    S3["Backblaze B2 / Cloudflare R2\n(streamed repo archives & media)"]
    Resend["Resend HTTP API\n(Signup & Reset Email OTP)"]
    AI["Gemini / NVIDIA API\n(Forge AI & 1-Click Bug Fixer)"]
  end

  Browser --> API
  Browser --> Sandbox
  GitCLI --> GitCGI
  GitCGI --> API
  API --> Libs
  API --> PG
  API --> S3
  Libs --> Resend
  API --> AI
```

### Design Principles
- **Zero framework bloat on the frontend** &mdash; Pre-compiled static Tailwind CSS (`public/app.css`, ~28 KB raw / brotli-compressed), `Inter` + `JetBrains Mono` typography, lazy-loaded assets, and zero runtime CDN compiler.
- **Minimal runtime dependencies** &mdash; Only `express`, `pg`, `@neon/config`, and `@neon/env`. Crypto, TOTP, HMAC webhooks, Email OTP, Shield scanning, code review, and streaming SHA-256 uploads are built on native Node.js APIs.
- **Graceful free-tier resilience** &mdash; In-memory TTL caches for Git metadata and activity feeds, `dbCache` with `structuredClone` isolation, auto-healing static deployments on cold restart, and parallel GitHub mirror sync.

---

## Core Capabilities

### Source Hosting &amp; Collaboration
- **Real Git Smart HTTP** (`git clone` / `git push`) using `git-http-backend` with Personal Access Token (PAT) authentication and `post-receive` deployment messages right in the terminal.
- **GitHub Mirror &amp; Import** &mdash; Import public or private GitHub repositories via OAuth, automatically surfacing external production links (`homepage` / Vercel / Netlify / Pages URLs) in the Forge banner, About sidebar, and Deployments view.
- **Cross-Fork Pull Requests** &mdash; Complete `Fork -> Edit -> Contribute banner -> Cross-Fork PR -> Review -> Merge` workflow backed by `GIT_ALTERNATE_OBJECT_DIRECTORIES`. Forkers cannot self-merge into upstream.
- **Issues, Reviews &amp; Inline Comments** &mdash; Labels, formal PR reviews (`Approve`, `Comment`, `Request changes`), line-level comments, commit diffs, stars, watch, releases, languages bar, contributors, ZIP download, and 52-week contribution heatmaps.
- **Folder Drag-and-Drop &amp; Blueprints** &mdash; Recursive folder upload (`webkitGetAsEntry` / `webkitdirectory`) plus 1-click starter blueprints (`portfolio`, `linktree`, `canvas-game`, `docs`, `node-api`).

### Deployments, Pipelines &amp; Security
- **Push-to-Deploy Hosting** &mdash; Static sites publish immediately to `/apps/<owner>/<repo>/`. When enabled in owner/admin mode, build projects (`vite`, React, Vue) run `npm install && npm run build` and managed Node.js apps run on internal ports with start/stop/restart/logs.
- **Forge CI Pipelines** (`.tariani/pipeline.yml`) &mdash; 5 deterministic, zero-execution stages: Repository Hygiene, Secret Shield, Syntax &amp; Bug Validation, Static Asset Readiness, and Deployment Health.
- **Tariani Shield** &mdash; Single-process `git cat-file --batch` scanner detecting AWS, GitHub, Gemini, OpenAI, Stripe, Slack, Supabase keys, private keys, database URIs, and unsafe JS patterns with every matched value masked.
- **Static Code Review &amp; Forge AI** &mdash; Compile-only `vm.Script` JS syntax checks, JSON/HTML linting (never executes untrusted user code), plus Gemini/NVIDIA-backed README drafting, PR summaries, and **1-Click Bug Fixer**.
- **Webhooks** &mdash; HMAC-SHA256 signed event delivery with Discord/Slack auto-formatting and built-in SSRF blocking against loopback, link-local, and private IP ranges.

### Authentication &amp; Accounts
- **Email OTP Signup Verification** &mdash; Mandatory when `RESEND_API_KEY` is configured (`POST /api/auth/register` returns `403` to prevent API bypass). 6-digit `crypto.randomInt` codes, HMAC-SHA256 hashed, 10-min TTL, 60s resend cooldown, 5 sends/hr cap, 5-attempt lockout.
- **Forgot Password via Email OTP** &mdash; Accepts username or email with generic anti-enumeration responses, invalidates all old sessions by rotating `sessionToken`, and preserves TOTP 2FA enforcement (no auto-login cookie after reset).
- **TOTP 2FA + Recovery Codes** &mdash; Standard RFC 6238 authenticator apps plus 8 single-use hashed recovery codes and 5-attempt challenge lockout.
- **GitHub &amp; Google OAuth** &mdash; CSRF-protected OAuth login with optional account linking.

---

## Security Architecture

| Layer | Control |
| --- | --- |
| **HTTP Hardening** | `X-Powered-By` disabled, HSTS (`max-age=31536000; includeSubDomains`), `X-Frame-Options: DENY`, `CSP: frame-ancestors 'none'`, `Permissions-Policy`, `Referrer-Policy: strict-origin-when-cross-origin` |
| **User App Isolation** | `/apps/` static &amp; proxied responses enforce `Content-Security-Policy: sandbox allow-scripts allow-forms allow-popups allow-downloads;` (opaque origin; never combines `allow-scripts` + `allow-same-origin`) |
| **Path &amp; URI Safety** | Strict `path.sep` traversal guards on static file serving (`403`) and malformed URI handling (`400`) |
| **Git Route Isolation** | Smart HTTP Git CGI handler is mounted **strictly before** `express.json()` so raw packfiles stream untouched |
| **Credentials &amp; Secrets** | Salted `scrypt` password hashes, `AES-256-GCM` encryption for stored GitHub OAuth tokens, HMAC-SHA256 hashed OTPs, `crypto.timingSafeEqual` comparisons |
| **Sessions &amp; Cookies** | `HttpOnly`, `SameSite=Lax`, `; Secure` on HTTPS; `sessionToken` rotated on password reset |
| **Rate Limiting** | Sliding-window limiters for API, AI, and strict auth endpoints (`login`, `register`, `forgot-password`, `2fa/verify`) |
| **Code Execution Safety** | Code Review and CI Pipelines never execute user code (compile-only `vm.Script` syntax check). Untrusted multi-user deployments stay static-only unless `ALLOW_BUILD_COMMANDS=true` / `ALLOW_NODE_APPS=true` |
| **SSRF Protection** | Webhook target validation rejects non-HTTP(S) schemes, `localhost`, loopback, link-local (`169.254.169.254`), and private ranges |

> **Security notice for public multi-user deployments:** Keep `ALLOW_BUILD_COMMANDS=false` and `ALLOW_NODE_APPS=false` when `ONLY_ADMIN_CAN_PUSH=false` so untrusted users can only deploy sandboxed static sites. Rotate keys immediately if ever exposed, and set a strong `ADMIN_PASS` + `TOKEN_ENCRYPTION_KEY`.

---

## Quick Start

### Prerequisites
- **Node.js 20+**
- **Git** installed with `git-http-backend` available

### Run Locally

```bash
git clone https://github.com/Aryan772005/Tariani-hub.git
cd Tariani-hub
cp .env.example .env
# Edit .env and set a strong ADMIN_PASS (and optional integrations below)
npm install
npm start
```

Open **`http://localhost:4000`**. Verify server health at **`http://localhost:4000/api/health`**.

### Deploy Your First Project with `git push`

1. Create a Forge in the web UI (e.g. `my-site`).
2. Copy your **Personal Access Token (PAT)** from Account Settings.
3. Push from any local project folder:

```bash
git init
git add .
git commit -m "first deploy"
git branch -M main
git remote add origin http://localhost:4000/<username>/my-site.git
git push -u origin main
```

Paste your PAT when Git prompts for a password. Your project deploys automatically to:

```text
http://localhost:4000/apps/<username>/my-site/
```

---

## Environment Variables

All external integrations are **optional** &mdash; the app runs locally out of the box using `./data/db.json` and local disk storage. Copy `.env.example` to `.env` and configure what you need:

| Group | Variables | Purpose |
| --- | --- | --- |
| **Core** | `PORT`, `DATA_DIR`, `PUBLIC_URL`, `ADMIN_USER`, `ADMIN_PASS`, `ONLY_ADMIN_CAN_PUSH` | Server port, persistent data path, public canonical URL, initial admin credentials, access mode |
| **Database** | `DATABASE_URL` | PostgreSQL connection URL (e.g. Neon) for users, Forges, PRs, issues, deploys &amp; settings |
| **Cloud Storage** | `R2_ENDPOINT` (or `R2_ACCOUNT_ID`), `R2_REGION`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET` | Streamed per-Forge archive backup &amp; restore via Backblaze B2 or Cloudflare R2 *(Supabase fallback also supported)* |
| **Email OTP** | `RESEND_API_KEY`, `MAIL_FROM`, `EMAIL_OTP_SECRET` | Activates mandatory Email OTP signup verification &amp; Forgot Password via Resend HTTP API (`MAIL_FROM` defaults to `Tariani Hub <verify@tarianihub.me>`) |
| **OAuth** | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `TOKEN_ENCRYPTION_KEY` | One-click OAuth sign-in, GitHub repository import, and AES-256-GCM token encryption at rest |
| **Forge AI** | `GEMINI_API_KEY`, `NVIDIA_API_KEY`, `NVIDIA_MODEL` | Optional README drafting, PR summaries, and 1-click bug fixer |
| **Deploy Engine** | `ALLOW_BUILD_COMMANDS`, `ALLOW_NODE_APPS`, `MAX_BUILD_MS` | Controls build scripts and managed Node.js processes for non-admin users |
| **Rate Limits** | `RATE_LIMIT_AUTH_MAX`, `RATE_LIMIT_LOGIN_MAX`, `RATE_LIMIT_API_MAX`, `RATE_LIMIT_AI_MAX` | Per-IP sliding-window request caps |

---

## Testing &amp; CI

Every push and pull request runs automated verification via `.github/workflows/ci.yml` on Node.js 20:

```bash
# 18 syntax, security-invariant, branding, and modular unit checks
npm test

# 5 full end-to-end HTTP integration suites (auth/2FA, blueprint auto-heal,
# CSP sandbox & traversal blocking, cross-fork PR flow, pipelines & SSRF)
npm run test:integration
```

---

## Production Deployment

### Option 1: Docker Compose (VPS)

```bash
cp .env.example .env
# Set strong ADMIN_PASS, TOKEN_ENCRYPTION_KEY, and PUBLIC_URL
docker compose up -d --build
curl http://localhost:4000/api/health
```

Front with Caddy for automatic TLS:

```caddyfile
hub.yourdomain.com {
    reverse_proxy localhost:4000
}
```

### Option 2: Render / Railway (Free-Tier Stack)
The live deployment at **`https://tarianihub.me`** runs cleanly using:
- **App hosting:** Render (auto-deploys from `main` via `Dockerfile` / `render.yaml`)
- **Database:** Neon PostgreSQL (`DATABASE_URL`)
- **Archive storage:** Backblaze B2 S3-compatible bucket (`R2_*`)
- **Email OTP:** Resend (`RESEND_API_KEY` + `MAIL_FROM`) with DKIM/SPF/DMARC DNS records
- **AI:** Gemini API (`GEMINI_API_KEY`)

---

## Repository Structure

```text
tariani-hub/
├── server.js                  # Express app, Smart HTTP Git, Auth, Repos, PRs, Deploy Engine
├── lib/
│   ├── code-review.js         # Compile-only JS syntax check, JSON/HTML & bug analyzer
│   ├── email-otp.js           # Resend HTTP mailer, HMAC OTP hashing & rate-limit tracker
│   ├── pipeline.js            # 5-stage zero-execution CI runner (.tariani/pipeline.yml)
│   ├── scanner.js             # Tariani Shield secret scanner & masking engine
│   ├── templates.js           # 1-click starter project blueprints
│   ├── totp.js                # RFC 6238 TOTP 2FA & single-use recovery codes
│   └── webhooks.js            # SSRF-safe HMAC-SHA256 webhooks (Discord/Slack formatting)
├── routes/
│   ├── news.js                # Daily Tech Pulse live feed route
│   ├── system.js              # /api/health, dynamic /robots.txt & /sitemap.xml
│   └── webhooks.js            # Per-Forge webhook CRUD & test delivery routes
├── public/
│   ├── index.html             # Single-page UI, Documentation Center & landing walkthrough
│   ├── app.css                # Pre-compiled minified Tailwind CSS
│   ├── logo.png               # Tariani Hub brand mark
│   ├── forge-ai-logo.svg      # Forge AI emblem
│   └── screenshots/           # Live product tour captures used on landing page & README
├── scripts/
│   ├── smoke-test.mjs         # Syntax, security invariants & unit tests (18 checks)
│   └── integration-test.mjs   # Full end-to-end HTTP integration tests (5 suites)
├── .github/workflows/ci.yml   # GitHub Actions CI workflow
├── Dockerfile                 # Production container image
├── docker-compose.yml         # Self-hosted VPS stack
├── render.yaml                # Render Blueprint configuration
├── railway.json               # Railway configuration
└── .env.example               # Documented environment variable template
```

---

## Key Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /api/health` | Service status, uptime, Postgres, R2/B2 backup, AI, and Email OTP readiness |
| `GET /api/config` | Public feature flags (`oauth`, `ai`, `emailOtp`) |
| `POST /api/auth/register/send-otp` | Start Email OTP signup (6-digit code via Resend) |
| `POST /api/auth/forgot-password/send-otp` | Anti-enumeration password reset OTP request |
| `POST /api/auth/2fa/verify` | Verify TOTP code or single-use recovery code |
| `GET /robots.txt` &amp; `GET /sitemap.xml` | Dynamic SEO discovery routes |
| `/<owner>/<repo>.git/*` | Git Smart HTTP endpoint (`clone` / `fetch` / `push`) |
| `/apps/<owner>/<repo>/` | Sandboxed live deployment URL |

---

## Contributing &amp; Security Reporting

Pull requests and bug reports are welcome:
1. Fork the repository and create a feature branch.
2. Make sure `npm test` and `npm run test:integration` both pass.
3. Open a pull request describing what changed and how it was tested.

For security vulnerabilities, please **do not** open a public issue with exploit details &mdash; report privately to the maintainer first.

---

## License

No `LICENSE` file is currently committed to this repository. Until a license is added, all rights are reserved by the author (`Aryan772005`).

<div align="center">
  <br />
  <sub>Built by <a href="https://github.com/Aryan772005">Aryan Singh Tariani</a> &middot; Live at <a href="https://tarianihub.me">tarianihub.me</a></sub>
</div>
