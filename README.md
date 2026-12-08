<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090D16,50:0F172A,100:00C896&height=210&section=header&text=Tanishq%20Gupta&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=Founder%20%40%20Shyvora%20Global%20%C2%B7%20Systems%2C%20FinTech%20%26%20Applied%20AI&descAlignY=60&descSize=18&animation=fadeIn" width="100%" />

<a href="https://www.shyvoraglobal.in">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=900&color=00E599&center=true&vCenter=true&multiline=false&width=760&lines=Sub-25ms+Market+Telemetry+%C2%B7+120+FPS+WebGPU+Shaders;In-Browser+DuckDB-Wasm+OLAP+(%3E1M+rows%2Fsec);Multi-Tenant+SaaS+%C2%B7+Postgres+RLS+%C2%B7+Deterministic+AI;Architecture+Sprints+%C2%B7+Full+Product+Builds" alt="Typing SVG" />
</a>

<br/>

[![Website](https://img.shields.io/badge/shyvoraglobal.in-090D16?style=for-the-badge&logo=vercel&logoColor=00E599)](https://www.shyvoraglobal.in)
[![Live Terminal](https://img.shields.io/badge/XAU%20God%20Terminal-090D16?style=for-the-badge&logo=railway&logoColor=00E599)](https://shyvora-xau-god-production.up.railway.app/)
[![Portfolio](https://img.shields.io/badge/Portfolio-090D16?style=for-the-badge&logo=googlechrome&logoColor=38BDF8)](https://v0-tanishqguptaportfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tanishqgupta888/)
[![Email](https://img.shields.io/badge/tanishq%40shyvoraglobal.in-090D16?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:tanishq@shyvoraglobal.in)

</div>

---

### `// SYSTEM SPEC`

```yaml
operator:      Tanishq Gupta (@tanishqjod)
venture:       Shyvora Global (shyvoraglobal.in)
engagements:   Architecture Sprints | End-to-End Product Builds | Embedded Systems Partner
verticals:     FinTech & Trading Infra | Multi-Tenant SaaS | Deterministic AI | Spatial & Web
core_doctrine: Zero-GC hot loops, atomic disk safety, client-side OLAP, strict tenant RLS
```

---

### `// LIVE MICROSTRUCTURE ARCHITECTURE (SHYVORA XAU GOD)`

```mermaid
flowchart LR
    A["Binance L2 + Swissquote BBO<br/>(40 micro-ticks/sec)"] --> B["Pre-Allocated Float64Array<br/>Zero-GC Ring Buffer (&lt;25ms)"]
    B --> C["Drawdown Circuit Breaker<br/>(-2.5% / -5.0% / -7.5%)"]
    B --> D["WebGPU Depth Heatmaps<br/>(60-120 FPS Shaders)"]
    B --> E["DuckDB-Wasm OLAP Worker<br/>(&gt;1M rows/sec · 1.5MB RAM)"]
    B --> F["3-Tier Atomic Storage<br/>(L1 Cache · fs.renameSync · pg.Pool)"]

    style A fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style B fill:#0f172a,stroke:#00e599,color:#f8fafc
    style C fill:#0f172a,stroke:#f43f5e,color:#f8fafc
    style D fill:#0f172a,stroke:#a855f7,color:#f8fafc
    style E fill:#0f172a,stroke:#f59e0b,color:#f8fafc
    style F fill:#0f172a,stroke:#10b981,color:#f8fafc
```

---

### `// DEPLOYED SYSTEMS & REPOSITORIES`

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://shyvora-xau-god-production.up.railway.app/">Shyvora XAU God</a> · FinTech Terminal</h4>
      <ul>
        <li>Streams Binance L2 depth & Swissquote BBO feeds under <code>&lt;25ms</code> via <code>Float64Array</code> ring buffers</li>
        <li>60–120 FPS WebGPU depth heatmaps + in-browser DuckDB-Wasm OLAP (<code>0.2–9.8ms</code> queries)</li>
        <li>L1/L2 atomic <code>fs.renameSync</code> persistence + <b>164 automated tests</b></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/tanishqjod/flow-waba">FlowWABA</a> · WhatsApp AI Gateway</h4>
      <ul>
        <li>TypeScript monorepo on Meta Official WhatsApp Cloud API</li>
        <li>Quality-rating circuit breaker (<code>GREEN/YELLOW/RED</code>), immutable consent ledger, 30-day warming</li>
        <li>Org/Workspace multi-tenancy, RBAC, WhatsApp Flows cryptography & hashed API keys</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/tanishqjod/project-echo">Project Echo</a> · Multi-Tenant AI</h4>
      <ul>
        <li>Expo / React Native 52 client + React 18 console + Python FastAPI backend</li>
        <li>PostgreSQL <code>FORCE ROW LEVEL SECURITY</code> bound to JWT claims (<code>request.jwt.claims-&gt;&gt;'sub'</code>)</li>
        <li>Dynamic LLM routing with <code>&lt;5ms</code> deterministic offline rule fallbacks</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/tanishqjod/clips4money">clips4money 5.0</a> · Autonomous Video Swarm</h4>
      <ul>
        <li>Python 3.10+ & FastAPI 6-agent pipeline scanning Twitch GQL, Kick & YouTube Live</li>
        <li>Automated 1080x1920 60fps clipping, kinetic subtitles & QA auditing gates</li>
        <li><b>88/88 automated tests passing</b> · 100/100 QA gate certification</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><b>More Engineering Builds & Commercial Delivery (AetherStream · AuraSpace · EximBridge · DropRank · AurumPro · Client Platforms)</b></summary>
<br/>

| Project | Domain & Stack | Highlights |
| :--- | :--- | :--- |
| **AurumPro** | FinTech · Cloud Run · Market Structure | 5-engine XAU/USD matrix (SMC, ICT Killzones, SNR, BBMA, momentum) with macro & execution panel |
| **Project AuraSpace** | Spatial Computing · Python · FastAPI · Docker | Apple RoomPlan LiDAR JSON → watertight `trimesh` 3D meshes, `<5ms` SAT-OBB fallback, Docker `2.4GB → 420MB` |
| **AetherStream** | Cloud Gaming · Strict TypeScript | Self-hosted ultra-low-latency streaming targeting `<16ms` glass-to-glass latency (**24/24 tests passing**) |
| **EximBridge** | Trade Compliance · TypeScript · React · Zod | Local-first landed-cost calculator, document matcher & RBI FEMA realization workbench |
| **[DropRank](https://github.com/tanishqjod/droprank)** | Entity SEO · Node 20+ · Docker | Zero runtime dependencies, SSRF & AES-256-GCM security (**54 tests passing**) |
| **VocalForge & [ASSUR](https://github.com/tanishqjod/assur-web)** | Web Audio · React 19 · Tone.js · Schema.org | Browser PWA beat workstation + flagship multi-territory artist web platform (**7 tests passing**) |
| **Commercial Client Builds** | Web · Growth · Google & Meta Ads | Shipped **Vedanvit Fertility** (healthcare), **PTS Infra & Associates** (construction/tax), and e-commerce conversion systems |

</details>

---

### `// TECH STACK`

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,py,go,nodejs,react,nextjs,fastapi,postgres,redis,docker,cloudflare,vercel,linux,git,figma&perline=8&theme=dark" alt="Tech Stack" />

</div>

---

### `// GITHUB TELEMETRY`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=tanishqjod&show_icons=true&theme=tokyonight&hide_border=true&bg_color=090D16&title_color=00E599&icon_color=38BDF8&count_private=true" width="49%" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=tanishqjod&layout=compact&theme=tokyonight&hide_border=true&bg_color=090D16&title_color=00E599" width="49%" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=tanishqjod&theme=tokyonight&hide_border=true&background=090D16&ring=00E599&fire=38BDF8&currStreakLabel=00E599" width="82%" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=tanishqjod&bg_color=090D16&color=94A3B8&line=00E599&point=38BDF8&area=true&hide_border=true" width="96%" />

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090D16,50:0F172A,100:00C896&height=100&section=footer" width="100%" />

</div>
