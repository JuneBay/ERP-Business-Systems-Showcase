# ERP & Business Systems — Showcase

Custom ERP, purchase/settlement automation, and lossless data integration for small and mid-sized businesses.

This is a **capability showcase**. The production systems built for clients are private — here I describe the patterns and link to sanitised live demos you can actually try.

## What I build

**1 · Custom web ERP** — end-to-end **inbound → inventory → sales → settlement**, with SKU-master management and barcode/code numbering. For businesses whose workflow doesn't fit an off-the-shelf package.

**2 · Purchase & settlement automation agent** — a conversational AI agent for month-end close: aggregating purchase data, drafting supplier emails, reconciling records, and generating reports. Built on **function-calling with a rule-based fallback**, so it still works without an API key (Mock mode).

**3 · Lossless system-to-system sync** — reliable data transfer between commerce platforms and accounting/ERP systems: duplicate-blocking, a permanent failure ledger, one-click retry, and Excel export.

## Try the live demos

| Demo | Link |
|---|---|
| **Purchase-Automation AI Agent** | https://agent.macrobay.kr |
| **Inventory Ledger** | https://ledger.macrobay.kr |

*Both are sanitised public demos — no real client data.*

## Architecture patterns

- **Staging-table integrity** — the agent writes only to a staging table → a human approves → a single transactional batch commit (with rollback). Automation never touches production data unreviewed.
- **Lossless failure ledger** — every failed record is persisted with its original payload and reason, deduplicated by a unique key, exportable to Excel, and retryable in one click. Nothing is silently dropped.
- **Function-calling agent + rule-based fallback** — tools are selected by intent, with deterministic rules as a safety net, so the system degrades gracefully.

## Stack

Python · FastAPI · MSSQL / PostgreSQL / SQLite · OpenAI Function Calling · openpyxl (Excel) · python-pptx (reports) · APScheduler · Railway / Render

---

*Client implementations are confidential. This showcase generalises the capability; specifics — client systems, data, and internal tooling — are intentionally omitted.*
