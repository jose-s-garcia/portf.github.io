<!-- Copy and paste this file as README.md inside your jose-s-garcia/jose-s-garcia GitHub profile repository -->

<p align="center">
  <a href="https://jose-s-garcia.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://jose-s-garcia.github.io/assets/github-banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://jose-s-garcia.github.io/assets/github-banner-light.svg" />
      <img alt="Jose Simón García — Founder of NovauTech · Technical Implementation & AI Automation" src="https://jose-s-garcia.github.io/assets/github-banner-light.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://jose-s-garcia.github.io"><img src="https://img.shields.io/badge/Portfolio-jose--s--garcia.github.io-181B20?style=flat-square" alt="Portfolio" /></a>
  <a href="https://novautech.com/"><img src="https://img.shields.io/badge/Founder-NovauTech.com-2A70E0?style=flat-square" alt="NovauTech" /></a>
  <a href="https://jose-s-garcia.github.io/assets/Jose-Simon-Garcia-Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-343B46?style=flat-square" alt="Resume PDF" /></a>
  <a href="https://www.linkedin.com/in/josesgarciac"><img src="https://img.shields.io/badge/LinkedIn-josesgarciac-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  <a href="mailto:jose.s.garcia3400@gmail.com"><img src="https://img.shields.io/badge/Email-jose.s.garcia3400%40gmail.com-181B20?style=flat-square" alt="Email" /></a>
</p>

<br />

### Where Systems Engineering Meets Founder Execution

Most implementation engineers configure tools. Most founders pitch concepts. I bridge both sides:

- **Entrepreneur & Product Builder — [NovauTech](https://novautech.com/):** Founder and lead engineer behind **NovauTech**, where I design, ship, and operate full-stack web platforms and offline-first AI mobile products from zero to production.
- **Enterprise B2B Implementation & AI Automation:** 3+ years delivering production SaaS/ITSM/ERP architectures (`Freshworks`, `monday.com`, `Odoo`, `Make.com`, `n8n`, `Anthropic Claude / MCP`, `REST & GraphQL APIs`) for remote teams across the **US, Spain, and LATAM**.
- **Constraint-Driven Architecture:** I optimize for real business constraints—eliminating paid middleware when native automation wins, cutting N+2 API call bloat, and designing deterministic validation around non-deterministic AI models.

---

### Venture Spotlight — Building at [NovauTech](https://novautech.com/)

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://novautech.com/">01 · NovauTech Platform & Custom CMS</a> <sup><code>LIVE</code></sup></h4>
      <p>Single-process bilingual (ES/EN) corporate platform engineered to eliminate CORS overhead, external auth SaaS, and cookie banners.</p>
      <ul>
        <li><strong>Single-Process Runtime:</strong> Node 22 + Express 5 serving the compiled React 19 + Vite SPA and REST API from one Railway process.</li>
        <li><strong>Hardened <code>/admin</code> CMS:</strong> <code>Zod</code> schemas, <code>Helmet</code>, rate limiting, <code>HttpOnly SameSite=Strict</code> JWT + bcrypt, Markdown news, and Lead CSV export.</li>
        <li><strong>Media & Privacy Engines:</strong> Magic-byte-verified WebP pipeline (rejects unsafe SVG, reference-locked deletes) + cookie-free daily-hash analytics (zero IPs).</li>
      </ul>
      <p><code>React 19</code> <code>TypeScript</code> <code>Express 5</code> <code>Zod</code> <code>Railway</code></p>
      <p><a href="https://novautech.com/"><strong>Visit novautech.com ↗</strong></a> · <a href="https://jose-s-garcia.github.io/#project-04">Architecture Diagram</a></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://jose-s-garcia.github.io/#project-05">02 · NovauEconomics (AI Receipt Scanner)</a> <sup><code>PRIVATE</code></sup></h4>
      <p>Offline-first native Android multi-currency finance app engineered for unstable networks and multi-rate economies.</p>
      <ul>
        <li><strong>Queue-First Resilience:</strong> Multi-part CameraX thermal receipt stitching (<code>+ Parte ≤5</code>, <code>&lt;300KB</code>) persisted to Room SQLite with frozen multi-source FX snapshots (BCV + 6 P2P USDT median).</li>
        <li><strong>Hexagonal Vision-LLM Port:</strong> Async <code>WorkManager</code> (<code>@HiltWorker</code>, exponential backoff) calling <code>qwen3-vl</code> via strict JSON Schema Structured Outputs (<code>temp=0</code>).</li>
        <li><strong>Deterministic Math:</strong> Pure Kotlin <code>BigDecimal</code> post-processor enforcing <code>|items + tax − tot| ≤ 0.02</code> with <code>21/21</code> JVM + <code>MockWebServer</code> tests.</li>
      </ul>
      <p><code>Kotlin</code> <code>Jetpack Compose</code> <code>Room</code> <code>WorkManager</code> <code>Vision LLM</code> <code>BigDecimal</code></p>
      <p><a href="https://jose-s-garcia.github.io/#project-05"><strong>Inspect Architecture ↗</strong></a></p>
    </td>
  </tr>
</table>

---

### Enterprise B2B Architectures & Automation Blueprints

> Live interactive diagrams, setup walkthroughs, and importable JSON blueprints available at **[jose-s-garcia.github.io](https://jose-s-garcia.github.io)**.

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4><a href="https://jose-s-garcia.github.io/freshdesk-slack-escalation/">PayFlow Escalation Spec</a></h4>
      <p><strong>Zero-Middleware L1 → L2</strong></p>
      <p>Dual-option Solutions Architecture comparing Paid-Slack Deno SDK custom steps against a Free-Slack official app + bridge group with deterministic <code>L2-OK</code> return loops.</p>
      <p><code>Freshdesk Omni</code> <code>WhatsApp</code> <code>Slack</code> <code>Deno SDK</code></p>
      <p><a href="https://jose-s-garcia.github.io/freshdesk-slack-escalation/"><strong>Open Live Spec →</strong></a></p>
    </td>
    <td width="33.3%" valign="top">
      <h4><a href="https://github.com/jose-s-garcia/jose-s-garcia.github.io/tree/main/monday-freshdesk-sync">SwiftFreight Logistics Sync</a></h4>
      <p><strong>GraphQL ↔ REST Event Hub</strong></p>
      <p>Real-time Make.com scenario enriching <code>monday.com</code> webhooks via GraphQL, mapping Freshdesk groups dynamically (zero hardcoded IDs), and enforcing a 3-condition delivery guard.</p>
      <p><code>Make.com</code> <code>GraphQL</code> <code>Freshdesk API</code> <code>Webhooks</code></p>
      <p><a href="https://github.com/jose-s-garcia/jose-s-garcia.github.io/blob/main/monday-freshdesk-sync/monday-freshdesk-logistics-sync.json"><strong>View JSON Blueprint →</strong></a></p>
    </td>
    <td width="33.3%" valign="top">
      <h4><a href="https://github.com/jose-s-garcia/jose-s-garcia.github.io/tree/main/erp-pos-composite-sync">ERP → POS Composite Sync</a></h4>
      <p><strong>Sequential Parent-Child Kits</strong></p>
      <p>OAuth2 catalog orchestrator caching categories once pre-router, building child SKUs sequentially before assembling parent composite kits, and writing POS UUIDs back to the ERP.</p>
      <p><code>Make.com</code> <code>OAuth2</code> <code>REST APIs</code> <code>ERP / POS</code></p>
      <p><a href="https://github.com/jose-s-garcia/jose-s-garcia.github.io/blob/main/erp-pos-composite-sync/erp-pos-composite-kit-sync.json"><strong>View JSON Blueprint →</strong></a></p>
    </td>
  </tr>
</table>

<details>
<summary><strong>Peek under the hood — System Topology Snapshots</strong></summary>

```text
[01 · PayFlow]     WhatsApp → L1 (Escalated) → Rule 1 Bridge Group → Slack #l2-payments (Free)
                                                                            │
                   L1 /retry (Resolved) ← Rule 2 Auto-Return ← L2 Reply ("L2-OK")

[02 · SwiftFreight] monday.com Hook → GraphQL { text, value } → Make.com Router
                       ├─ Group Moved    → GET /admin/groups + Private Audit Note
                       ├─ Column Updated → Filtered Customer HTML Replies
                       ├─ Destino+Deliv  → 3-Guard Resolve (status=4, zero dupes)
                       └─ Item Created   → 8-Col Logistics Summary / Incident Ack

[03 · ERP → POS]   ERP Hook → POS Dedupe (Resume 404) → 1× Category Cache (OAuth2)
                       ├─ type="kit"     → P1: Child Loop + Writeback + SetVar → P2: POST Parent Kit + Writeback
                       └─ type="product" → Normalize + POST Simple Item + ERP UUID Writeback

[05 · NovauEcon]   [Android: CameraX + FX Engine → Room SQLite Queue]
                       ──(WorkManager · HTTPS)──▶ [AIExtractionPort (qwen3-vl · Schema)]
                       ◀──(BigDecimal |sum−tot| ≤ 0.02)── [Compose Review → Atomic Commit]
```

</details>

---

### Technical Stack & Verified Credentials

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>Core Engineering & Automation Stack</h4>
      <p><strong>AI & Workflow Orchestration</strong><br />
      Make.com · n8n · Zapier · Anthropic Claude API · Model Context Protocol (MCP) · OpenAI API · Vision-LLM Structured Outputs · REST & GraphQL APIs · Webhooks</p>
      <p><strong>Enterprise SaaS, ITSM, CRM & ERP</strong><br />
      Freshservice · Freshdesk Omnichannel · Freshsales · Halo ITSM · monday.com · Odoo ERP · Vtiger CRM · NinjaOne · Jira · ClickUp · Amazon Seller Central</p>
      <p><strong>Full-Stack, Mobile & Cloud</strong><br />
      TypeScript · React 19 · Node.js (Express 5) · Python · Kotlin · Jetpack Compose · Room SQLite · SQL / NoSQL · Neo4j · AWS · Google Cloud · Railway · Power BI</p>
    </td>
    <td width="45%" valign="top">
      <h4>Credentials & Recognition</h4>
      <ul>
        <li><strong>Anthropic AI Certifications (4)</strong><br />Model Context Protocol (MCP) · Claude with the Anthropic API · Claude Code in Action · Agent Skills</li>
        <li><strong>Verified English — C1 Advanced</strong><br /><a href="https://cert.efset.org/en/DuEkzc">EF SET 68/100 Verified ↗</a> · Native Spanish</li>
        <li><strong>B.S. in Computer Engineering</strong><br />Universidad Valle del Momboy (2023–2026)</li>
        <li><strong>Robotics Leadership</strong><br />1st Place Winner (2024) & Lead Organizer (2023), UVM Robotics Championship</li>
      </ul>
    </td>
  </tr>
</table>

---

<p align="center">
  <strong>Open to remote Technical Implementation, AI Automation & Solutions Engineering roles — and B2B partnerships via <a href="https://novautech.com/">NovauTech</a>.</strong><br />
  <sub>UTC-4 (100% US EST Overlap · EU Afternoon Overlap) · Dedicated Fiber + UPS Backup</sub>
</p>

<p align="center">
  <a href="https://jose-s-garcia.github.io">Portfolio</a> ·
  <a href="https://novautech.com/">NovauTech</a> ·
  <a href="https://jose-s-garcia.github.io/assets/Jose-Simon-Garcia-Resume.pdf">Resume PDF</a> ·
  <a href="https://www.linkedin.com/in/josesgarciac">LinkedIn</a> ·
  <a href="mailto:jose.s.garcia3400@gmail.com">jose.s.garcia3400@gmail.com</a>
</p>
