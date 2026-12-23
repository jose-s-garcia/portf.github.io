# Jose Simón García — Portfolio

**Technical Implementation & AI Automation Specialist · Founder of [NovauTech](https://novautech.com/) · Computer Engineer**

Live portfolio: **[https://jose-s-garcia.github.io](https://jose-s-garcia.github.io)** · Venture: **[https://novautech.com](https://novautech.com)**

I combine **enterprise B2B implementation** (SaaS/ITSM/ERP architecture, Make.com/n8n/Zapier workflow automation, REST/GraphQL APIs, and Anthropic Claude / MCP integrations) with **founder-level product execution**—conceiving, architecting, and shipping full-stack web and offline-first AI mobile products under **NovauTech**.

- **Availability:** Remote (US, EU & LATAM) · UTC-4 (100% US EST overlap)
- **Languages:** English — C1 Advanced ([EF SET 68/100 Verified](https://cert.efset.org/en/DuEkzc)) · Spanish — Native
- **Contact:** [jose.s.garcia3400@gmail.com](mailto:jose.s.garcia3400@gmail.com) · [LinkedIn](https://www.linkedin.com/in/josesgarciac)

---

## Entrepreneurial Venture — [NovauTech](https://novautech.com/)

As the founder and lead engineer behind **[NovauTech](https://novautech.com/)**, I build practical software and AI-powered systems from zero to production—handling product design, full-stack architecture, security hardening, cloud deployment, and real-world testing:

- **[NovauTech Platform & Custom CMS](https://novautech.com/)** *(Private Repo)* — Single-process bilingual (ES/EN) corporate platform (`React 19`, `TypeScript`, `Vite`, `Node 22`, `Express 5` on Railway) featuring a custom `/admin` CMS, `Zod`/`Helmet`/`HttpOnly JWT + bcrypt` security pipeline, magic-byte-verified WebP media engine, and cookie-free daily-hash analytics.
- **NovauEconomics** *(Private Repo)* — Offline-first native Android multi-currency finance app & AI receipt scanner (`Kotlin`, `Jetpack Compose`, `Room SQLite`, `WorkManager`, `CameraX`, `Dagger Hilt`) with multi-part thermal receipt stitching, multi-source FX snapshots (BCV + P2P USDT), a hexagonal Vision-LLM contract (`qwen3-vl` + JSON Schema Structured Outputs), and deterministic `BigDecimal` reconciliation.

---

## Featured Architecture & Engineering Deliverables

| Project | Domain & Architecture | Stack | Deliverable |
| :--- | :--- | :--- | :--- |
| **[Omnichannel L1-to-L2 Payment Escalation via Slack](./freshdesk-slack-escalation/)** | Dual-option zero-middleware B2B Solutions Architecture spec comparing Paid-Slack Deno SDK custom steps vs. Free-Slack official app + bridge group (`PayFlow`) | Freshdesk Omni Pro, WhatsApp, Slack, REST API, Webhooks, Deno SDK | [Live Interactive Spec](https://jose-s-garcia.github.io/freshdesk-slack-escalation/) · [Folder](./freshdesk-slack-escalation/) |
| **[monday.com (GraphQL) ↔ Freshdesk Logistics Sync](./monday-freshdesk-sync/)** | Event-driven Make.com scenario with custom GraphQL lookup, dynamic Freshdesk group mapping (zero hardcoded IDs), private audit notes, and 3-condition delivery guard (`SwiftFreight Logistics`) | Make.com, monday.com GraphQL, Freshdesk REST API, Webhooks | [JSON Blueprint](./monday-freshdesk-sync/monday-freshdesk-logistics-sync.json) · [Docs](./monday-freshdesk-sync/) |
| **[Cloud ERP → Retail POS Simple & Composite Kit Sync](./erp-pos-composite-sync/)** | Webhook-driven ERP-to-POS catalog sync orchestrating nested parent-child composite kits, single-call category caching, bi-directional UUID writeback, and `Resume` error resilience | Make.com, Cloud ERP API, Retail POS API, OAuth2, REST APIs | [JSON Blueprint](./erp-pos-composite-sync/erp-pos-composite-kit-sync.json) · [Docs](./erp-pos-composite-sync/) |
| **[NovauTech Platform & Custom CMS](https://novautech.com/)** *(Private Repo)* | Single-process bilingual ES/EN web platform with hardened `/admin` CMS, WebP media pipeline, and cookie-free analytics | React 19, TypeScript, Vite, Node.js, Express 5, Zod, Helmet, Railway | [Live Site (novautech.com)](https://novautech.com/) |
| **NovauEconomics** *(Private Repo)* | Offline-first native Android multi-currency finance app with multi-part CameraX stitching, WorkManager queue, Vision-LLM extraction, and `BigDecimal` reconciliation | Kotlin, Jetpack Compose, Room, WorkManager, CameraX, Hilt, Vision LLM, BigDecimal | [Architecture Overview](https://jose-s-garcia.github.io/#project-05) |

---

## Repository Structure

```text
.
├── index.html                                    # Minimalist single-page portfolio with interactive architecture diagrams & JSON inspector
├── assets/
│   ├── profile.jpg                               # Portrait
│   ├── github-banner-dark.svg                    # Theme-aware GitHub profile banner (dark)
│   ├── github-banner-light.svg                   # Theme-aware GitHub profile banner (light)
│   └── Jose-Simon-Garcia-Resume.pdf              # Public 1-page resume PDF
├── freshdesk-slack-escalation/
│   ├── index.html                                # Interactive 17-step SVG swimlane architecture spec
│   └── README.md
├── monday-freshdesk-sync/
│   ├── monday-freshdesk-logistics-sync.json      # Importable Make.com blueprint
│   └── README.md
├── erp-pos-composite-sync/
│   ├── erp-pos-composite-kit-sync.json           # Importable Make.com blueprint
│   └── README.md
├── PROFILE_README.md                             # Ready-to-paste README for github.com/jose-s-garcia/jose-s-garcia
├── .nojekyll                                     # Serves static HTML & JSON blueprints verbatim on GitHub Pages
└── README.md
```

---

## Embedding 90-Second Loom Walkthroughs

Each project accordion in [`index.html`](./index.html) includes a reserved 90-second walkthrough slot. Paste any Loom share or embed URL into `LOOM_VIDEOS`:

```js
var LOOM_VIDEOS = {
  freshdeskSlack: "https://www.loom.com/share/YOUR_VIDEO_ID",
  mondayFreshdesk: "https://www.loom.com/share/YOUR_VIDEO_ID",
  erpPosSync: "https://www.loom.com/share/YOUR_VIDEO_ID",
  novauTech: "https://www.loom.com/share/YOUR_VIDEO_ID",
  novauEconomics: "https://www.loom.com/share/YOUR_VIDEO_ID"
};
```

Share URLs are converted automatically into responsive 16:9 embeds on page load.

---

## Privacy & Sanitization

Client deliverables in this repository use sanitized company names (`PayFlow`, `SwiftFreight Logistics`), placeholder domains, and mock IDs/UUIDs with zero real credentials or private personal contact details.
