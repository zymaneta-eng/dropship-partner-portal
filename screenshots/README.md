# Screenshots

### Automated Test Suite Summary (`pytest -q`)

![Automated pytest suite output showing 8 passed tests](01_tests.png)

### Streamlit Partner Cabinet: After New Order Submission (`ORD-9099`)

![Streamlit Partner Web Cabinet after adding shipped order ORD-9099, updating In-Transit Hold to $52.12 alongside the Payout Statement Preview](02_dash1_action.png)

### Streamlit Partner Cabinet: Overview (KPIs, Order Ledger & Sidebar Intake Form)

![Streamlit Partner Web Cabinet viewport showing 5 KPI scorecards, Order Reconciliation Ledger table, and sidebar controls](02_dash1_overview.png)

### Streamlit Partner Cabinet: Full-Page View (Complete Ledger & Payout Statement JSON)

![Full-page capture of the Streamlit Partner Web Cabinet including complete Payout Statement Preview JSON](02_dash1_overview_full.png)

### FastAPI Swagger UI: `POST /orders` Execution & HTTP 200 Response

![FastAPI Swagger UI executing POST /orders for ORD-EXAMPLE-1 and returning computed platform_fee and pending_hold_amount](03_api_call1_post-orders.png)

### FastAPI Swagger UI: `POST /partners` Execution & HTTP 200 Response

![FastAPI Swagger UI executing POST /partners to register partner PRT-201 with HTTP 200 JSON response](03_api_call2_post-partners.png)

### FastAPI OpenAPI 3.1 Documentation (`/docs`)

![FastAPI Swagger UI overview listing all 7 REST endpoints and request/response schemas](03_api_docs.png)

### CLI Help & Available Options (`--help`)

![CLI help output showing --db, --demo, --out-csv, and --out-json options](04_cli_1.png)
