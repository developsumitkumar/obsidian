# FinVault — Data Engineering

FinVault is a full-stack fintech wallet whose operational ledger feeds a production-style data platform. This page showcases the data-engineering side: an **Airflow-orchestrated medallion pipeline on Delta Lake**, a **data-quality gate**, a **dbt star schema**, **benchmarks up to 20M rows**, and an **admin console inside the app** that operates all of it.

![Data engineering console](docs/screenshots/data-engineering.png)

**At a glance**

| | |
|---|---|
| Source | PostgreSQL double-entry ledger — 540k+ legs, 1,200 customers (demo data) |
| Orchestration | Apache Airflow 3.3 — 5-task DAG, daily schedule, retries, run-config, one active run |
| Processing | PySpark 4.2 · Delta Lake 4.4 — Bronze → Silver (`MERGE`) → Gold |
| Quality | 17 SQL checks with severity and a blocking gate · 27 dbt tests + 1 warning |
| Warehouse | dbt + DuckDB — star schema with an SCD Type 2 customer dimension |
| Serving | DuckDB reads Delta in place for the admin console |
| Scale | Benchmarked on synthetic ledgers of 1M–20M rows |
| Engineering | 104 backend tests · 23 pipeline tests · CI runs pipeline tests and `dbt parse` |

---

## Architecture

```mermaid
flowchart LR
    subgraph App["FinVault app"]
        PG[(PostgreSQL<br/>ledger, users, wallets,<br/>cards, loans)]
    end
    subgraph Airflow["Airflow DAG · finvault_ledger_pipeline"]
        E[export_from_postgres<br/>incremental, watermark] --> Q{quality_gate<br/>17 SQL checks}
        Q -->|no blocking failures| S[run_bronze_silver_gold<br/>PySpark]
        S --> D[dbt_build<br/>seeds · snapshot · models · tests]
        D --> DD[dbt_docs]
    end
    subgraph Lake["Lakehouse (local · ADLS/Databricks ready)"]
        B[(Bronze<br/>CSV)] --> SV[(Silver<br/>Delta · MERGE)] --> G[(Gold<br/>Delta aggregates)]
    end
    subgraph WH["Warehouse (DuckDB)"]
        F[fct_ledger_entries<br/>fct_transfers] --- DIM[dim_customer SCD2<br/>dim_date · dim_category]
    end
    PG --> E --> B
    S --> SV
    SV --> D --> WH
    PG -. checks .-> Q
    Console["Admin console<br/>/data-engineering"] -->|REST via backend proxy| Airflow
    Console -->|DuckDB| Lake
    Console -->|dbt artifacts + DuckDB| WH
    Console -->|SQL| PG
```

---

## The pipeline

`export_from_postgres → quality_gate → run_bronze_silver_gold → dbt_build → dbt_docs` — daily at 02:00, about a minute end-to-end on the demo data.

| Task | What it does | Why it matters |
|---|---|---|
| `export_from_postgres` | Exports new ledger rows since the last watermark (inclusive boundary) plus customer and wallet snapshots to Bronze | Incremental extraction; late or same-timestamp rows are never skipped |
| `quality_gate` | Runs 17 SQL checks on Postgres and records results; fails the run only on **blocking** checks | Bad data can't reach Silver; known issues are flagged, not fatal |
| `run_bronze_silver_gold` | PySpark cleans and de-duplicates into Silver with **Delta `MERGE`** on `ledger_entry_id`, then rebuilds Gold aggregates | Idempotent, ACID loads with version history |
| `dbt_build` | Seeds → SCD2 snapshot → staging → marts, with dbt tests | Modeled, tested, documented warehouse |
| `dbt_docs` | Regenerates the catalog and lineage | Feeds the console's warehouse panel |

**Correctness guarantees (tested)**

- **Idempotent loads:** re-reading the watermark boundary or retrying a run inserts nothing; source corrections update in place.
- **One run at a time:** `max_active_runs=1` — overlapping runs would clobber the shared local lake (found and fixed during testing).
- **Full refresh on demand:** trigger with `{"full_refresh": true}` to rebuild Silver from scratch.
- **Lineage of runs:** every task receives the Airflow `run_id`, so quality results and run metrics link to the DAG run that produced them.
- **Tests can't touch real data:** an autouse fixture isolates every pipeline test from the real lake.

---

## Data quality

17 checks across five dimensions, each with severity, a blocking flag and failing-row samples:

| Dimension | Checks (blocking in **bold**) |
|---|---|
| Validity | **positive amounts**, **known event types**, no overdrawn balances, card outstanding ≥ 0 |
| Consistency | **direction matches event**, **double-entry transfer legs net to zero**, running-balance continuity, wallet ↔ ledger reconciliation, EMI schedule repays principal |
| Completeness | transfers with one leg, every customer has a wallet, cards have a CVV, statements have a due date |
| Uniqueness | card numbers are unique |
| Timeliness | no future timestamps, no activity before sign-up, ledger is receiving data |

What they found in the demo data — and how it was handled:

- In-app transfers always balance (double entry holds).
- **4,843 running-balance breaks** across 253 wallets and **259 wallets** that don't reconcile to their ledger, plus **221 entries dated before sign-up** — all traced to a seed script that re-dates history without recomputing balances.
- They're **flagged, not blocking**: the blocking/flagged split lets the pipeline keep delivering while reconciliation happens. The same before-sign-up rule runs again in dbt as a warn-level test (both report 221).

---

## Lakehouse on Delta Lake

- **Silver** is loaded with `MERGE`: insert new legs, update corrected ones, ignore re-reads — one atomic commit per load.
- **Every table is versioned.** The console replays each table's `_delta_log` to show its history: every `MERGE` (rows inserted/updated), overwrite and compaction.
- **Compaction** runs when merges leave many small files.
- **DuckDB** reads the current Delta version in place (`delta_scan`) for row counts and previews — no Spark needed to serve.
- The same transforms run on **Azure Databricks**, and outputs can be uploaded to **ADLS Gen2**.

---

## Warehouse (dbt + DuckDB)

| Layer | Models |
|---|---|
| Sources | Silver ledger (Delta), Bronze customers and wallets |
| Seeds | `category_groups` — category → reporting group |
| Staging | `stg_ledger_entries`, `stg_customers` (**emails hashed**), `stg_wallets` |
| Snapshot | `snap_customers` — **SCD Type 2** on KYC status, role and name |
| Intermediate | `int_transfer_legs` — pairs the two legs of every transfer |
| Marts | `fct_ledger_entries`, `fct_transfers`, `dim_customer`, `dim_date`, `dim_category`, `mart_customer_monthly` |

- Facts join to the **customer version that was true at the time** (`created_at` between `valid_from` and `valid_to`).
- **PII never reaches the marts** — emails become a hash and a domain in staging.
- **27 tests** (keys, relationships, accepted values, composite keys, a double-entry singular test) plus one warn-level source-data test.
- Details: [`data-pipeline/dbt/finvault`](data-pipeline/dbt/finvault/README.md).

---

## Benchmarks at scale

Synthetic ledgers (skewed customers, log-normal amounts, paired transfers, correct running balances) of **1M, 5M, 10M and 20M rows**, run through the production code on a separate lake. Full report: [`docs/benchmarks`](docs/benchmarks/README.md).

| At 20M rows (Apple M4, 16 GB) | Result |
|---|---|
| Insert-only `MERGE` vs rewriting Silver | **4.5 s vs 114 s** (25×) |
| Scattered corrections, with vs without **deletion vectors** | **41 s vs 93 s**, 0 files rewritten instead of 16 |
| Customer lookup after Z-ordering by `user_id` | **2 of 178 files** read, 4× faster |
| One-month report on a month-partitioned table | 1 of 24 files read, 1.3× faster |
| 25 tiny merges → `OPTIMIZE` | 416 files → 17 |
| Same aggregation: Spark vs DuckDB | 0.77 s vs **36 ms** |

Honest limits from the same run: at 1M rows a full rewrite is still slightly cheaper than `MERGE`, and the 10M → 20M step shows memory pressure on a 16 GB machine — the point where a cluster takes over.

---

## The admin console (`/data-engineering`)

An admin-only page in the FinVault app that operates the whole platform. The backend proxies Airflow's REST API, so the browser never sees Airflow credentials, and customers get `403` on every endpoint.

| Panel | What an admin can do |
|---|---|
| Status & lineage | See API / Postgres / Airflow health, data freshness, and the pipeline lineage coloured by the latest run |
| Airflow control | Pause/schedule the DAG, run it (optionally full refresh), follow a live task timeline, read task logs, retry a task |
| Data quality | Run the 17 checks, filter by dimension, open failing samples, see the gate status and history |
| Warehouse | Explore the dbt lineage graph, each model's columns, row counts and tests, and preview data |
| Pipeline runs | Duration chart and per-run row counts (Bronze in vs Silver new shows idempotency at a glance) |
| Lakehouse | Bronze/Silver/Gold datasets with sizes and freshness, Delta version history, Gold previews |
| Benchmarks | Findings and charts from the latest benchmark run |

---

## Tech stack

PostgreSQL 15 · Apache Airflow 3.3 · PySpark 4.2 · Delta Lake 4.4 · dbt-core 1.12 + dbt-duckdb · DuckDB · FastAPI · React 19 + TypeScript · Recharts · Azure ADLS Gen2 / Databricks (cloud path) · GitHub Actions

## Run it yourself

Step-by-step for macOS and Windows: **[LOCAL_SETUP.md](LOCAL_SETUP.md)**. Short version, once set up: `make dev`, log in as the admin, open **Data engineering**, and click **Run pipeline**.

## Where things live

| Path | Contents |
|---|---|
| `data-pipeline/airflow_home/dags/finvault_pipeline_dag.py` | The Airflow DAG |
| `data-pipeline/local/` | Export, Spark runner, Delta `MERGE`, run metrics |
| `data-pipeline/common/transforms/` | Bronze, Silver and Gold transforms |
| `data-pipeline/dbt/finvault/` | dbt project |
| `data-pipeline/bench/` | Synthetic data generator, benchmark harness, report |
| `backend/app/services/data_quality.py` | The 17 quality checks (+ `app/cli/data_quality.py`) |
| `backend/app/services/airflow_client.py` | Airflow REST client |
| `backend/app/services/{data_platform,warehouse}.py` | Lake, Delta history, warehouse and benchmark readers |
| `backend/app/api/routes/data_platform.py` | Admin API (`/api/admin/data-platform/*`) |
| `frontend/src/pages/DataEngineering.tsx`, `frontend/src/pages/data/` | The console |
| `docs/benchmarks/` | Benchmark report and raw results |
