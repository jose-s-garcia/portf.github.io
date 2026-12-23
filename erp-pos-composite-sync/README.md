# Cloud ERP → Retail POS Product & Composite Kit Sync

Automated **Make.com** catalog synchronization bridging a **Cloud ERP** (accounting/inventory) and a **Retail POS** via REST APIs and OAuth2—supporting both **simple products** and **composite/kit items with nested sub-components**, bi-directional ID writeback, and defensive error handling.

*(Sanitized portfolio template — all vendor identifiers, personal emails, store UUIDs, connection IDs, and custom field IDs have been anonymized.)*

---

## Business Problem

Retail and SME businesses managing accounting/inventory in a **Cloud ERP** and point-of-sale checkout in a **Retail POS** struggle to keep product catalogs synchronized—especially **composite kits/bundles**, where the POS API requires every child component to exist first and supply a valid `variant_id` before the parent composite item can be created.

---

## Architecture Overview

```mermaid
flowchart LR
    WH["Webhook Trigger\n(item_id)"] --> GETA["Cloud ERP: Get Item"]
    GETA --> CHKL["Retail POS: Lookup Existing ID\n(+ Resume on Not Found)"]
    CHKL -->|Not Yet Synced| CATS["Retail POS: GET /v1.0/categories\n(Cached Once)"]
    CATS --> R1{"Router: Item Type"}

    R1 -->|type == kit| RKIT{"Sequential Kit Router"}
    RKIT -->|"1. Build Child Subitems"| ITER["Iterator (subitems)"]
    ITER --> SUB["Get Subitem + Category\n(+ Resume if Blank)"]
    SUB --> CRSUB["Retail POS POST /v1.0/items\n(Child Component)"]
    CRSUB --> WBSUB["Cloud ERP: Write Back\nSubitem POS ID"]
    WBSUB --> AGG["Text Aggregator ->\nSetVariable(components_json)"]

    RKIT -->|"2. Build Parent Kit"| GETV["GetVariable(components_json)"]
    GETV --> PCAT["Get Parent Category\n(+ Resume if Blank)"]
    PCAT --> CRKIT["Retail POS POST /v1.0/items\n(is_composite: true)"]
    CRKIT --> WBKIT["Cloud ERP: Write Back\nParent POS ID"]

    R1 -->|type == product| SCAT["Get Product Category\n(+ Resume if Blank)"]
    SCAT --> CRPROD["Retail POS POST /v1.0/items\n(Simple Product)"]
    CRPROD --> WBPROD["Cloud ERP: Write Back\nProduct POS ID"]
```

---

## Key Technical Highlights

- **Composite / Kit Parent-Child Orchestration:** Uses a sequential Make Router + `Iterator` + `TextAggregator` + `SetVariable`/`GetVariable` to create every child component first, capture each generated `variant_id`, assemble the `components` array, and create the composite parent item cleanly in one execution cycle.
- **API Call Optimization:** Fetches Retail POS categories (`GET /v1.0/categories`) **once** before routing instead of repeating API calls inside the subitem loop—saving operations and reducing rate-limit pressure.
- **Accurate Bi-Directional ID Writeback:** Stores the created POS UUID back into the ERP's custom field on **each individual subitem** (`{{25.item.id}}`) as well as the parent kit (`{{5.id}}`) for idempotent sync tracking.
- **Defensive Error Resilience:** Uses `Resume` error handlers when checking unsynced POS IDs and querying optional ERP item categories—converting missing categories to valid JSON `null`, escaping quotes in item names/descriptions, and mapping unit types (`UND` → `sold_by_weight: false`).

---

## Files Included

- [`erp-pos-composite-kit-sync.json`](./erp-pos-composite-kit-sync.json) — Sanitized Make.com scenario blueprint template.

## Setup Instructions

1. Import `erp-pos-composite-kit-sync.json` into Make.com (**Create a new scenario → Import Blueprint**) and map the generic `cloud_erp` / `retail_pos` modules to your target connectors.
2. Connect your **Cloud ERP** API account and **Retail POS OAuth2** connection.
3. Replace placeholder `CUSTOM_FIELD_POS_ITEM_ID` with your ERP custom field ID and `00000000-0000-4000-8000-000000000001` with your target POS `store_id`.
4. Trigger via webhook payload `{"item_id": "<erp_item_id>"}`.
