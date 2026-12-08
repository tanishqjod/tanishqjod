# Tanishq Gupta

Founder at [Shyvora Global](https://www.shyvoraglobal.in) · Systems Engineering, FinTech Infrastructure & Applied AI

[shyvoraglobal.in](https://www.shyvoraglobal.in) · [Portfolio](https://v0-tanishqguptaportfolio.vercel.app/) · [Live Terminal](https://shyvora-xau-god-production.up.railway.app/) · [LinkedIn](https://www.linkedin.com/in/tanishqgupta888/) · [tanishq@shyvoraglobal.in](mailto:tanishq@shyvoraglobal.in)

---

### Overview

I build low-latency web platforms, multi-tenant SaaS backends, and algorithmic trading infrastructure. Through **Shyvora Global**, I work with founders and operators across three engagement tracks: Architecture Sprints, end-to-end Product Builds, and ongoing Embedded Systems Partnerships.

Most of my engineering work focuses on predictable performance under load: avoiding GC stalls in real-time feeds, keeping browser compute client-side where data sovereignty matters, enforcing strict database-level tenant isolation, and backing core paths with automated regression tests.

---

### Selected Engineering Work

#### FinTech & Trading Infrastructure
- **[Shyvora XAU God](https://shyvora-xau-god-production.up.railway.app/)** (`TypeScript`, `Node.js`, `WebGPU`, `DuckDB-Wasm`, `PostgreSQL`)
  Real-time XAU/USD orderflow terminal and risk engine streaming Binance L2 depth (`depth20@100ms`, `aggTrade`) and Swissquote BBO feeds at up to 40 ticks/sec. Uses pre-allocated `Float64Array` buffers to eliminate V8 GC pauses (`<25ms` ingestion), custom WebGPU shaders for 60–120 FPS depth heatmaps, in-browser DuckDB-Wasm SQL (`>1M rows/sec`, ~1.5MB RAM), 3-tier atomic POSIX persistence (`fs.renameSync`), and automated `-2.5%` / `-5.0%` / `-7.5%` drawdown circuit breakers (164 automated tests).
- **AurumPro** (`Cloud Run`, `TypeScript`, `Market Structure`)
  Multi-engine XAU/USD decision dashboard combining five strategy modules (SMC, ICT Killzones, SNR, BBMA, momentum) with live price feeds, volume profile, RSI, macro calendar, and execution controls.

#### Multi-Tenant SaaS & Applied AI
- **[FlowWABA](https://github.com/tanishqjod/flow-waba)** (`TypeScript`, `Turbo`, `WhatsApp Cloud API`)
  Multi-tenant WhatsApp Business Cloud platform and AI gateway. Includes a quality-rating circuit breaker (`GREEN`/`YELLOW`/`RED`) to pause campaigns before number bans, an immutable opt-in consent ledger, 30-day volume warming limits, WhatsApp Flows cryptography, and org/workspace RBAC with hashed API keys.
- **[Project Echo](https://github.com/tanishqjod/project-echo)** (`Expo / React Native 52`, `React 18`, `FastAPI`, `PostgreSQL`)
  Multi-tenant cognitive safety and oral history platform enforcing database-kernel isolation via PostgreSQL `FORCE ROW LEVEL SECURITY` keyed to JWT claims (`request.jwt.claims->>'sub'`), paired with async FastAPI model routing and `<5ms` deterministic fallbacks.
- **[clips4money](https://github.com/tanishqjod/clips4money)** (`Python 3.10+`, `FastAPI`)
  Six-agent autonomous live-stream pipeline monitoring Twitch GQL, Kick, and YouTube Live concurrently to cut and format 1080x1920 60fps clips with automated QA gates (88/88 tests passing).

#### Spatial Computing, Tooling & Client Web Platforms
- **Project AuraSpace** (`Python`, `FastAPI`, `trimesh`, `Docker`)
  Ingests Apple RoomPlan LiDAR JSON into watertight 3D meshes via `trimesh` and Delaunay triangulation, with `<5ms` deterministic 2D SAT-OBB collision and solar ray-casting fallbacks. Multi-stage Docker build reduced image size from 2.4GB to 420MB.
- **AetherStream** (`TypeScript` strict) — Self-hosted low-latency game streaming architecture targeting `<16ms` glass-to-glass latency (24/24 tests passing).
- **EximBridge** (`TypeScript`, `React`, `Zod`, `Node 20+`) — Local-first cross-border trade, customs landed-cost, and RBI FEMA realization compliance workbench.
- **[DropRank](https://github.com/tanishqjod/droprank)** (`Node 20+`, `Docker`) — Zero-dependency entity SEO and Knowledge Graph engine with SSRF protection and AES-256-GCM encryption (54 tests passing).
- **VocalForge & [ASSUR](https://github.com/tanishqjod/assur-web)** (`React 19`, `Tone.js`, `Web Audio API`, `Schema.org`) — Browser PWA beat-making studio and flagship artist web platform (7 tests passing).
- **Client Web Delivery:** Shipped production websites and conversion funnels across healthcare (**Vedanvit Fertility**, Rohini), construction and tax advisory (**PTS Infra & Associates**), and beauty/e-commerce, alongside full-cycle Google Ads and Meta Ads acquisition campaigns.

---

### Technical Stack

- **Languages:** TypeScript, Python 3.12, SQL, Go, WGSL (WebGPU), Bash
- **Data & Infrastructure:** PostgreSQL (`RLS`, `pgvector`, `pg.Pool`), DuckDB-Wasm, Redis, Docker, Railway, Cloudflare Workers, Vercel, Cloud Run
- **Frontend & Audio:** React 18/19, Next.js, Expo / React Native, WebSockets, WebGPU, Canvas / Web Audio API

---

### Contact

Available for architecture sprints, remote systems contracts, and custom product engineering.  
Email: [tanishq@shyvoraglobal.in](mailto:tanishq@shyvoraglobal.in) · Web: [shyvoraglobal.in](https://www.shyvoraglobal.in)
