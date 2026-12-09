# 📦 Dropship Partner Portal (`dropship-partner-portal`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI/API/CLI previews of the commercial `dropship-partner-portal` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A **Cash-on-Delivery (COD) and prepaid dropshipping financial reconciliation engine, FastAPI REST service, CLI report exporter, and Streamlit Partner Web Cabinet** written in Python. It automates partner margin accounting, in-transit commission holds, customer parcel-refusal shipping penalties, and threshold-gated partner payout statements backed by SQLite.

---

## 🎯 Who It Is For

Designed for **wholesale suppliers, e-commerce distributors, fulfillment operators, and dropshipping partner networks** replacing fragile reconciliation spreadsheets with auditable ledger automation:
- **Wholesale Suppliers & Distributors** managing external dropshippers who sell supplier inventory under independent retail pricing.
- **E-Commerce Operations & Finance Teams** automating COD parcel reconciliation, return shipping penalty deductions, and settlement locking so orders are never double-paid.
- **Dropshipping Affiliates & Storefronts** needing real-time visibility into in-transit hold balances, parcel delivery rates, order-level fee breakdowns, and itemized payout statements.

---

## ✨ Key Features

- **Automated Partner Commission, Hold & Penalty Ledger (`ledger.py` & `models.py`)**:
  - Tracks 5 parcel lifecycle states (`OrderStatus`): `PENDING`, `SHIPPED`, `DELIVERED_PAID`, `RETURNED_REFUSED`, and `CANCELLED`.
  - Computes realized net commission on `DELIVERED_PAID` parcels: `retail_price - wholesale_price - platform_fee` (where default `platform_fee` is `round(retail_price * (PLATFORM_FEE_PCT / 100), 2)`).
  - Deducts configurable return shipping penalties (`-abs(return_penalty)`, defaulting to `DEFAULT_RETURN_PENALTY`) when a customer refuses a parcel (`RETURNED_REFUSED`).
  - Isolates projected commission on `PENDING` and `SHIPPED` parcels as **In-Transit Hold Balance** (`pending_hold_amount`) until carrier resolution.
  - Enforces domain integrity guards: rejects `retail_price < wholesale_price`, unregistered `partner_id` values, cross-partner order ID hijacking, and modifications to already settled orders.
- **Threshold-Gated Payout Statements (`generate_payout_statement`)**:
  - Aggregates unsettled terminal orders (`DELIVERED_PAID` and `RETURNED_REFUSED`) into an itemized `PayoutStatement` (`gross_commissions`, `return_deductions`, `net_payout_amount`, `eligible_for_transfer`).
  - When `net_payout_amount >= MIN_PAYOUT_THRESHOLD` and settlement is triggered (`mark_settled=True` / `settle=true`), atomically updates `settled = 1` in SQLite to prevent duplicate payouts.
- **SQLite Persistence (`DropshipLedger`)**:
  - Zero-configuration relational storage across `partners` (`partner_id`, `name`, `store_name`, `payout_iban_masked`, `tier`) and `orders` (`order_id`, `partner_id`, `sku`, `product_title`, `wholesale_price`, `retail_price`, `platform_fee`, `return_penalty`, `status`, `tracking_code`, `created_at`, `settled`) tables, plus deterministic synthetic seeding (`seed_demo_data()` — 2 demo partners, 7 parcels).
- **FastAPI Partner & Carrier REST Service (`api.py` — `create_app`)**:
  - 7 endpoints with Pydantic v2 validation and built-in OpenAPI 3.1 / Swagger examples:
    - `GET /health` — service health check (`{"status": "ok"}`).
    - `GET /partners` & `POST /partners` — list or register/upsert partner profiles (`PartnerCreateRequest`).
    - `POST /orders` — submit or update unsettled partner orders (`OrderCreateRequest`) with immediate `net_partner_delta` and `pending_hold_amount` calculation.
    - `PATCH /orders/{order_id}/status` — apply carrier tracking & parcel status updates (`OrderStatusUpdateRequest`).
    - `GET /partners/{partner_id}/kpis` — retrieve real-time `PartnerKPIs` (GMV, delivery rate, realized commissions, return penalties, net payable balance, hold balance, payout eligibility).
    - `POST /partners/{partner_id}/payout-statement` — preview (`?settle=false`) or finalize (`?settle=true`) partner payout statements.
- **CLI Reconciliation Exporter (`cli.py`)**:
  - Exports order-level reconciliation tables to CSV (`export_reconciliation_csv`) and partner KPI + statement previews to JSON (`export_summary_json`).
- **Interactive Streamlit Partner Web Cabinet (`dashboard.py`)**:
  - Sidebar partner account selector, one-click demo data reset/reload, and **Submit New Dropship Order** intake form.
  - Main view with 5 real-time KPI scorecards (`Net Payable Balance`, `In-Transit Hold`, `Delivery Rate`, `Return Penalties`, `Payout Status`), full **Order Reconciliation Ledger** table, and live **Payout Statement Preview** JSON inspector.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Clients["Inputs & Integrations"]
        PRT["Partner Storefront\n(POST /partners, POST /orders)"]
        CAR["Carrier Webhook / Ops\n(PATCH /orders/{order_id}/status)"]
        CLI_IN["CLI Runner\n(cli.py --demo)"]
    end

    subgraph Core["Reconciliation Core (src/dropship_partner_portal)"]
        API["FastAPI Service\n(api.py :: create_app)"]
        CFG["PortalSettings\n(config.py / .env)"]
        LDG["DropshipLedger\n(ledger.py)"]
        MDL["Domain Models\n(Partner, DropshipOrder,\nPartnerKPIs, PayoutStatement)"]
    end

    subgraph StorageAndUI["Persistence & Outputs"]
        DB[("SQLite Ledger DB\n(partners & orders tables)")]
        EXP["Reconciliation Exports\n(CSV & JSON)"]
        ST["Streamlit Partner Cabinet\n(dashboard.py)"]
    end

    PRT --> API
    CAR --> API
    API --> LDG
    CLI_IN --> LDG
    CFG --> LDG
    LDG --> MDL
    LDG --> DB
    LDG --> EXP
    DB --> ST
    ST --> LDG
```

---

## 🔄 Order Reconciliation & Payout Data Flow

```mermaid
sequenceDiagram
    participant P as Partner / Storefront
    participant A as FastAPI (api.py)
    participant L as DropshipLedger (ledger.py)
    participant DB as SQLite (partners, orders)
    participant C as Carrier Status Update

    P->>A: POST /orders (wholesale_price, retail_price, status=SHIPPED)
    A->>L: create_order(...)
    L->>L: Validate retail_price >= wholesale_price & partner exists
    L->>DB: Upsert order (settled=0, pending_hold_amount > 0)
    A-->>P: Order JSON (net_partner_delta=0.0, pending_hold_amount)

    C->>A: PATCH /orders/{order_id}/status (DELIVERED_PAID or RETURNED_REFUSED)
    A->>L: update_order_status(order_id, new_status, tracking_code)
    L->>DB: UPDATE orders SET status, tracking_code
    A-->>C: Updated Order JSON (realized commission or -return_penalty)

    P->>A: POST /partners/{partner_id}/payout-statement?settle=true
    A->>L: generate_payout_statement(partner_id, mark_settled=True)
    L->>DB: Load unsettled terminal orders
    L->>DB: If net_payout_amount >= MIN_PAYOUT_THRESHOLD, UPDATE orders SET settled=1
    A-->>P: PayoutStatement JSON (statement_id, settled_order_ids, net_payout_amount)
```

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs the `src/` package so `dropship_partner_portal` is importable
cp .env.example .env
```

### 2. Run the CLI Demo & Export Reconciliation Reports

```bash
python -m dropship_partner_portal.cli --demo --out-csv data/order_reconciliation.csv --out-json data/partner_payouts.json
```

CLI options supported by `dropship_partner_portal.cli`:
- `--db DB` — path to SQLite ledger database (default: `data/dropship_portal.db`).
- `--demo` — seed synthetic partners (`PRT-101`, `PRT-102`) and 7 dropshipping orders (`ORD-9001`..`ORD-9007`) before running exports.
- `--out-csv OUT_CSV` — output CSV path for the order-level reconciliation ledger (default: `data/order_reconciliation.csv`).
- `--out-json OUT_JSON` — output JSON path for partner KPIs and payout statement previews (default: `data/partner_payouts.json`).

### 3. Start the FastAPI REST Service & Swagger UI

```bash
uvicorn dropship_partner_portal.api:create_app --factory --reload --port 8000
```

Open `http://127.0.0.1:8000/docs` to explore interactive OpenAPI 3.1 documentation and pre-filled request examples. If the database is empty on startup, `create_app()` automatically seeds demo partners and orders so Swagger examples work out of the box.

### 4. Launch the Streamlit Partner Web Cabinet

```bash
streamlit run src/dropship_partner_portal/dashboard.py
```

---

## ⚙️ Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `DROPSHIP_DB_PATH` | `data/dropship_portal.db` | SQLite database file path for partner profiles and order ledger. |
| `PLATFORM_FEE_PCT` | `2.5` | Platform processing fee calculated as a percentage of `retail_price`. |
| `DEFAULT_RETURN_PENALTY` | `6.50` | Default return shipping penalty (`USD`) deducted from partner balance on `RETURNED_REFUSED` parcels. |
| `MIN_PAYOUT_THRESHOLD` | `25.00` | Minimum net payable balance (`USD`) required for a partner payout statement to be eligible for settlement transfer. |

---

## 🖥 Sample CLI Output

```text
$ python -m dropship_partner_portal.cli --demo --out-csv data/order_reconciliation.csv --out-json data/partner_payouts.json
[OK] Exported order reconciliation CSV -> data/order_reconciliation.csv
[OK] Exported partner payout summary JSON -> data/partner_payouts.json
 - PRT-101 (ApexOutdoor Store): Delivered=2, Returned=1, DeliveryRate=66.7%, NetPayable=$31.42, Hold=$35.02
 - PRT-102 (NovaLiving Catalog): Delivered=2, Returned=0, DeliveryRate=100.0%, NetPayable=$32.80, Hold=$14.22
```

---

## 🧪 Running Tests & Linter

The automated test suite (`tests/test_ledger_and_api.py`, 8 tests) verifies commission & return-penalty math, threshold-gated payout settlement locking, margin and partner-ownership guards, CLI exports, FastAPI error handling, demo reseeding, and fresh-start Swagger examples:

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Roadmap

- **Push-Based Carrier Updates**: Carrier tracking transitions are pushed via `PATCH /orders/{order_id}/status`, CLI, or the Streamlit cabinet; scheduled background polling adapters for regional postal and courier APIs can be integrated on top of `DropshipLedger.update_order_status()`.
- **Single-Currency Ledger**: All wholesale prices, retail prices, fees, penalties, and payout thresholds are currently denominated in a single base currency (`USD`).

---

## 🖼️ User Interface & System Preview

*Captured directly from the Streamlit Partner Web Cabinet, FastAPI Swagger UI, CLI runner, and automated pytest suite.*

![Streamlit Partner Web Cabinet overview: KPI scorecards, order reconciliation ledger, and sidebar order intake form](screenshots/02_dash1_overview.png)

![FastAPI OpenAPI 3.1 Swagger UI listing all 7 partner, order, KPI, and payout endpoints](screenshots/03_api_docs.png)

![Automated pytest suite output: 8 tests passing](screenshots/01_tests.png)

All screenshots (8): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
