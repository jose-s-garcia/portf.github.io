# Omnichannel L1-to-L2 Payment Escalation via Slack (Architecture Case Study)

An interactive B2B Solutions Architecture specification comparing two zero-middleware integration architectures between **Freshdesk Omni Pro** (WhatsApp support) and **Slack** for real-time Tier-1 to Tier-2 payment incident escalations.

*(Sanitized portfolio case study — client identity rebranded to **PayFlow** and subdomains anonymized to `demo-support.freshdesk.com`.)*

---

## What This Deliverable Demonstrates

- **Business-Constraint Architecture Trade-Offs:** Side-by-side evaluation of **Option A** (Direct REST API + Freshdesk Webhooks + Slack Deno SDK Custom Steps on paid Slack) vs. **Option B** (Zero-code official *Freshdesk for Slack* app + bridge agent group on Free Slack).
- **Interactive Visual Documentation:** Self-contained responsive HTML page with light/dark theme support, clickable 17-step SVG swimlane diagrams, rule configurations, `curl` unit-testing guides, and an explicit UAT validation & operational risk matrix.
- **Platform Governance:** Covers SLA preservation, rule-conflict prevention (*Pending* and *Customer-Reply Reopen* exclusions), API payload safety, rate-limit risk analysis, and free-tier constraints (90-day retention & 10-app limit).

---

## Files Included

- [`index.html`](./index.html) — Self-contained interactive architecture specification (ready for GitHub Pages).

## Viewing Locally or on GitHub Pages

- **Local:** Open `index.html` directly in any browser (no build step required).
- **GitHub Pages:** Publish this folder (or link it from your main portfolio site) to share a live interactive URL with recruiters and hiring managers.
