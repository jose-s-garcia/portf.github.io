# monday.com (GraphQL) ↔ Freshdesk Real-Time Logistics Sync

Event-driven **Make.com** automation that synchronizes real-time shipment operations in **monday.com** with customer support tickets in **Freshdesk**, eliminating manual agent updates and keeping customers proactively informed from dispatch through final delivery.

*(Sanitized portfolio template — all client domains, connection IDs, board IDs, and internal identifiers have been anonymized.)*

---

## Business Problem

Logistics operations teams manage shipment status, routing changes, and fleet assignments inside **monday.com**, while customer support teams communicate with customers inside **Freshdesk**. Without real-time synchronization:
- Support agents manually copy-paste shipment statuses and group reassignments between tools.
- Customers open follow-up tickets asking for shipment updates.
- Delivered shipments stay open in Freshdesk, distorting SLA metrics.

---

## Architecture Overview

```mermaid
flowchart LR
    M["monday.com Board\n(Instant Webhook)"] --> GQL["GraphQL Item Fetch\n(name + column text/value)"]
    GQL --> R1{"Main Router\n(Event Type)"}

    R1 -->|move_pulse_into_group| GRP["GET Freshdesk Groups\n(Dynamic Name -> ID Map)"]
    GRP --> UPDG["Update Ticket Group"]
    UPDG --> NOTE["Log Private Internal Note"]

    R1 -->|update_column_value| R2{"Column Router"}
    R2 -->|Estado != Entregado| S1["Customer HTML Reply:\nStatus Update"]
    R2 -->|Tipo de envío| S2["Customer HTML Reply:\nShipping Type Change"]
    R2 -->|Destino| S3["Customer HTML Reply:\nDestination Updated"]
    R2 -->|Group=Destino & Estado=Entregado| S4["Resolve Ticket (status=4)\n+ Delivery Confirmation"]

    R1 -->|create_pulse · Logistics Board| NEW1["Customer HTML Reply:\nFull Shipment Summary"]
    R1 -->|create_pulse · Incidents Board| NEW2["Customer HTML Reply:\nIncident Acknowledgment"]
```

---

## Key Technical Highlights

- **Custom monday.com GraphQL Query:** Queries both `text` and `value` fields on `column_values` so dynamic lookups via Make's `get(map(...))` return clean strings without JSON-escaped quotation marks.
- **Dynamic Group Resolution (Zero Hardcoded IDs):** Queries Freshdesk `GET /api/v2/admin/groups` and dynamically maps the destination monday.com group title to its matching Freshdesk `group_id`.
- **Private Audit Trail:** Logs internal group reassignments as `private: true` notes so internal workflow details and numeric IDs are never exposed to end customers.
- **Duplicate-Notification Guard:** Delivery resolution + email confirmation requires all three conditions (`groupName = "Destino"`, `columnTitle = "Estado"`, and `value = "Entregado"`), preventing duplicate emails on subsequent column edits.
- **Error Resilience:** Includes `Ignore` error handlers on Freshdesk ticket lookups so non-ticket monday.com items never break scenario execution.

---

## Files Included

- [`monday-freshdesk-logistics-sync.json`](./monday-freshdesk-logistics-sync.json) — Importable, sanitized Make.com scenario blueprint.

## Setup Instructions

1. In Make.com, create a new Scenario → click **More (`...`) → Import Blueprint** and upload `monday-freshdesk-logistics-sync.json`.
2. Reconnect your **monday.com** webhook/API connection and **Freshdesk** API connection + Basic Auth keychain.
3. Replace `https://your-subdomain.freshdesk.com` in Module 25 with your Freshdesk domain.
4. Update placeholder column IDs (`col_customer_name`, `col_recipient`, `col_origin`, `col_destination`, `col_vehicle`, `col_weight_kg`, `col_distance`, `col_total_cost`) and incident board ID (`9990000001`) to match your monday.com schema.
