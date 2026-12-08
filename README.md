<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./hero-light.svg" />
    <img src="./hero-dark.svg" alt="Tanishq Gupta — Founder & Systems Architect" width="100%" />
  </picture>

  <p>
    <a href="https://www.shyvoraglobal.in"><b>shyvoraglobal.in</b></a> &nbsp;&middot;&nbsp;
    <a href="https://shyvora-xau-god-production.up.railway.app/"><b>XAU God Terminal</b></a> &nbsp;&middot;&nbsp;
    <a href="https://v0-tanishqguptaportfolio.vercel.app/"><b>Portfolio</b></a> &nbsp;&middot;&nbsp;
    <a href="https://www.linkedin.com/in/tanishqgupta888/"><b>LinkedIn</b></a> &nbsp;&middot;&nbsp;
    <a href="mailto:tanishq@shyvoraglobal.in"><b>tanishq@shyvoraglobal.in</b></a>
  </p>
</div>

---

### Engineering Focus

Founder at **[Shyvora Global](https://www.shyvoraglobal.in)**, working directly with founders and trading operators across **Architecture Sprints**, **Product Builds**, and **Embedded Systems Partnerships**.

My background sits at the intersection of systematic financial markets (Gold, Forex, Crypto), low-latency web/backend systems, and applied AI workflows. I care about keeping critical paths fast and predictable: pre-allocated buffers in hot loops, client-side OLAP where trade data shouldn't leave the browser, strict kernel-level multi-tenancy, and automated regression tests instead of manual checks.

---

### Core Systems & Builds

#### 1. FinTech & Trading Infrastructure
* **[Shyvora XAU God](https://shyvora-xau-god-production.up.railway.app/)** (`TypeScript` · `Node.js` · `WebGPU` · `DuckDB-Wasm` · `PostgreSQL`)  
  Sovereign gold (`XAU/USD`) orderflow terminal and risk governance engine ingesting Binance L2 depth (`depth20@100ms`, `aggTrade`) and Swissquote BBO feeds at up to 40 micro-ticks/sec. Uses pre-allocated `Float64Array` buffers to eliminate V8 GC stalls (`<25ms` telemetry), custom WebGPU shaders for 60–120 FPS depth heatmaps, in-browser DuckDB-Wasm OLAP (`0.2–9.8ms` across 50k+ ticks, ~1.5MB RAM), 3-tier atomic persistence (`fs.renameSync`), and automated `-2.5%` / `-5.0%` / `-7.5%` drawdown circuit breakers (**164 tests passing**).
* **AurumPro** (`Cloud Run` · `TypeScript` · `Market Structure`)  
  Multi-engine `XAU/USD` dashboard combining five strategy modules (SMC, ICT Killzones, SNR, BBMA, momentum) with live price feeds, volume profile, macro calendar, and execution controls.

#### 2. Multi-Tenant SaaS & Applied AI
* **[FlowWABA](https://github.com/tanishqjod/flow-waba)** (`TypeScript` · `Fastify` · `Redis` · `BullMQ` · `PostgreSQL`)  
  Enterprise WhatsApp Business Cloud platform and AI gateway built on Meta's Cloud API. Verifies `X-Hub-Signature-256` webhooks, deduplicates via Redis (`<50ms` ACK), enforces 24-hour session cost guardrails and 30-day number warming, polls quality ratings (`GREEN`/`YELLOW`/`RED`) to auto-freeze campaigns before bans, and isolates org/workspace tenants with hashed API keys (`waba_live_...`).
* **[Project Echo](https://github.com/tanishqjod/project-echo)** (`Expo / React Native 52` · `React 18` · `Python FastAPI` · `PostgreSQL`)  
  Multi-tenant cognitive safety and oral history platform enforcing database-level isolation via `FORCE ROW LEVEL SECURITY` bound to Supabase JWT claims (`request.jwt.claims->>'sub'`), paired with Pydantic v2 FastAPI services, dynamic LLM routing, and `<5ms` deterministic offline fallbacks.
* **[clips4money](https://github.com/tanishqjod/clips4money)** (`Python 3.10+` · `FastAPI`)  
  Six-agent autonomous live-stream pipeline surveying Twitch GQL, Kick, and YouTube Live concurrently to render 1080x1920 60fps clips with automated QA gates (**88/88 tests passing**).
* **Dr. Sage (`sage-bot`)** (`Python` · `asyncio` · `FastAPI` · `SQLite` · `Docker`)  
  Multi-platform conversational bot orchestrating concurrent Telegram, Discord, Stripe, and WhatsApp webhook servers with persistent volume storage and rate-limiter cleanup loops.

#### 3. Spatial Computing, Trade Compliance & Media Tooling
* **Project AuraSpace** (`Python` · `FastAPI` · `trimesh` · `Docker`)  
  Reconstructs Apple RoomPlan LiDAR JSON into watertight 3D meshes (`trimesh`, Delaunay triangulation), backed by `<5ms` deterministic 2D SAT-OBB collision and NOAA solar ray-casting fallbacks. Multi-stage Docker builds reduced image size from **2.4GB to 420MB**.
* **AetherStream** (`TypeScript` strict · `CI`)  
  Self-hosted low-latency game streaming architecture targeting `<16ms` glass-to-glass latency (**24/24 tests passing**, GPL-3.0).
* **EximBridge** (`TypeScript` · `React 19` · `Zod` · `SQLite`)  
  Local-first cross-border trade workbench computing Incoterms 2020 landed costs, cross-document invariants (CI/PL/Shipping Bill), and RBI FEMA realization deadlines (`9M FX`, `12M INR`, `180D` merchanting).
* **[DropRank](https://github.com/tanishqjod/droprank)** (`Node 20+` · `Docker`) & **VocalForge** / **[ASSUR](https://github.com/tanishqjod/assur-web)** (`React 19` · `Tone.js` · `Schema.org`)  
  Zero-dependency Entity SEO & Knowledge Graph engine with SSRF protection and AES-256-GCM encryption (**54 tests passing**), browser-first beat workstation PWA, and flagship artist platform (**7 tests passing**).
* **Commercial Delivery & Growth:** Built production platforms across healthcare (**Vedanvit Fertility**), construction/advisory (**PTS Infra & Associates**), and e-commerce, alongside end-to-end Google Ads and Meta Ads acquisition campaigns.

---

### Architecture & Tooling Matrix

| Layer | Technologies Used in Production |
| :--- | :--- |
| **Languages** | `TypeScript` &nbsp;&middot;&nbsp; `Python 3.12` &nbsp;&middot;&nbsp; `SQL` &nbsp;&middot;&nbsp; `Go` &nbsp;&middot;&nbsp; `WGSL` &nbsp;&middot;&nbsp; `Bash` |
| **Backends & Queues** | `Node.js` &nbsp;&middot;&nbsp; `Fastify` &nbsp;&middot;&nbsp; `FastAPI` &nbsp;&middot;&nbsp; `BullMQ` &nbsp;&middot;&nbsp; `WebSockets` &nbsp;&middot;&nbsp; `Pydantic` |
| **Data & Compute** | `PostgreSQL (RLS, pgvector)` &nbsp;&middot;&nbsp; `DuckDB-Wasm` &nbsp;&middot;&nbsp; `Redis` &nbsp;&middot;&nbsp; `SQLite` &nbsp;&middot;&nbsp; `WebGPU` |
| **Frontend & Audio** | `React 18/19` &nbsp;&middot;&nbsp; `Next.js` &nbsp;&middot;&nbsp; `Expo / React Native` &nbsp;&middot;&nbsp; `Canvas` &nbsp;&middot;&nbsp; `Web Audio / Tone.js` |
| **Infrastructure** | `Docker (multi-stage)` &nbsp;&middot;&nbsp; `Railway` &nbsp;&middot;&nbsp; `Cloudflare Workers` &nbsp;&middot;&nbsp; `Vercel` &nbsp;&middot;&nbsp; `Cloud Run` |

---

### Recent GitHub Snapshot

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-eight-theta.vercel.app/api?username=tanishqjod&show_icons=true&hide_border=true&bg_color=0B0F17&title_color=F8FAFC&text_color=94A3B8&icon_color=10B981&count_private=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-eight-theta.vercel.app/api?username=tanishqjod&show_icons=true&hide_border=true&bg_color=FFFFFF&title_color=0F172A&text_color=475569&icon_color=059669&count_private=true" />
    <img src="https://github-readme-stats-eight-theta.vercel.app/api?username=tanishqjod&show_icons=true&hide_border=true" alt="GitHub Stats" width="49%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=tanishqjod&layout=compact&hide_border=true&bg_color=0B0F17&title_color=F8FAFC&text_color=94A3B8" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=tanishqjod&layout=compact&hide_border=true&bg_color=FFFFFF&title_color=0F172A&text_color=475569" />
    <img src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=tanishqjod&layout=compact&hide_border=true" alt="Top Languages" width="49%" />
  </picture>
</div>
