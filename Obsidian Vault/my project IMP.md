I’ve read the whole pipeline. Here’s the walkthrough, built from your actual code. The line numbers are from the current files.

1. The idea in one sentence
Medallion architecture organises data into three quality layers. Each layer is produced from the one before it:

Layer	Meaning	In FinVault
Bronze	Raw data, as close to the source as possible, plus pipeline metadata	Rows extracted from Postgres ledger_entries
Silver	Cleaned, typed, standardised, deduplicated: “the trustworthy version”	One clean row per ledger entry, with derived columns
Gold	Aggregated, business-ready tables for analytics and dashboards	Monthly spend, category spend, event summary, user summary
Why layer it at all? Each layer has one job. You can re-run any layer from the one below it without touching the source. If a cleaning rule was wrong, rebuild Silver and Gold from Bronze; you never have to re-query the production database.

2. Where it lives in your project
Everything is under data-pipeline/:

Supporting files:

common/config.py: every output path in one place.
common/schemas.py: explicit Spark schemas for Bronze. The pipeline never guesses column types.
common/watermark.py: remembers “how far did we get last time”.
local/verify_ledger_cycle.py and tests/: fixture-based checks (17 tests).
There are two pipelines that share the same pattern:

Wallet ledger (the main one): ledger_silver.py, ledger_gold.py.
Legacy transactions (from the CSV import feature): silver.py, gold.py.
Lead with the ledger in interviews.

3. How each step works
Step 0: Extract (Postgres → Bronze), export_operational.py
A SQL query joins ledger_entries with users and wallets, so each row carries user_email and wallet_currency (lines ~40–60).
Incremental loading:
On the first run there’s no watermark, so it pulls the full table.
On later runs it uses WHERE le.created_at > :since (line 92), where :since is the latest created_at from the previous run, stored in local/output/_state/watermarks.json.
It writes ledger_entries.csv with an extracted_at timestamp. It always writes a file, even an empty one, so the next stage never re-processes last run’s rows (the comment around line 175 explains this).
Users and wallets are exported as full snapshots (“dimension” exports).
Step 1: Bronze, bronze.py
Spark reads the CSV using the explicit schema, then enrich_bronze_metadata() adds:

_pipeline_layer = "bronze"
_ingested_at = when it was extracted
That’s deliberately all it does: Bronze doesn’t change the data; it only adds metadata about where the data came from and when. On Databricks it also adds _run_id.

Step 2: Silver, ledger_silver.py
transform_ledger_to_silver():

Filter to valid entry_type values (DEBIT/CREDIT in either case), then standardise to upper case.
Cast money to decimal(14,2). Never use floats for money: 0.1 + 0.2 ≠ 0.3 in floating point.
Default missing categories to UNCATEGORIZED; fill null descriptions and currency.
Derive columns:
event_date and year_month, for grouping.
spend_amount: the absolute amount for debits, 0 for credits.
processed_at.
Deduplicate with a window function: row_number() over partitionBy("ledger_entry_id").orderBy(created_at) keeps the first row per ID.
Select an explicit column list. This is the contract for everyone downstream.
In run_pipeline.py (run_ledger_pipeline, line ~99), the new rows are appended to the existing Silver Parquet. Silver therefore grows into full history while each run only processes new rows.

Step 3: Gold, ledger_gold.py
The pipeline reads the entire Silver table back in and rebuilds four tables from scratch:

Gold table	Grain (one row per…)	Used for
ledger_monthly_spending	user × month	Mirrors the app’s GET /api/ledger/monthly
ledger_category_spending	user × category × month	Mirrors GET /api/ledger/category
ledger_event_summary	event type × entry type	Volume and value per kind of event
ledger_user_summary	user	Entry count, total spend, total income
This strategy is “incremental source, full recompute for Gold” (it’s named in the code comment). Gold is small and must be correct across all history, so rebuilding it is simpler and safer than updating it piece by piece.

A strong interview point: Gold deliberately mirrors the app’s API endpoints, so you can reconcile the pipeline against the live app. The same user’s monthly spend should match in both.

Step 4: Orchestration, finvault_pipeline_dag.py
Two tasks: export_from_postgres >> run_bronze_silver_gold, scheduled 0 2 * * * (daily at 2 AM).
retries=2 with a 30-second delay.
An on_failure_callback writes to pipeline_failures.log once retries are exhausted. It’s a stand-in for Slack or email alerts.
Airflow decides when and in what order things run; the logic lives in plain Python modules. That keeps the logic testable outside Airflow.
Step 5: Cloud path
Storage: --upload-azure pushes the outputs to ADLS Gen2 under a run_id folder, with a manifest of row counts.
Databricks: pipeline.py runs the same transform functions but writes Delta tables.
Delta adds ACID transactions, time travel and MERGE.
A job definition lives in databricks/jobs/medallion_pipeline.json.
The legacy transactions pipeline (worth one sentence)
silver.py deduplicates on a business key: account_id + transaction_date + amount + normalized_merchant. That catches the same purchase imported twice from two CSV files even though their IDs differ. Gold builds monthly, category, merchant, daily-metrics and account-summary tables.

4. Scope: what it is and isn’t
Be accurate about this; interviewers respect precision.

Is:
A batch pipeline, run daily.
PySpark in local mode, a single machine using all its cores.
With a cloud-ready variant (ADLS, Databricks, Delta).
Reading one source table (plus two dimension snapshots), with schema contracts, incremental extraction, an orchestrator, and fixture-based tests.
Isn’t (yet):
Not streaming or change data capture.
No dimensional model (star schema) or dbt.
No data-quality checks inside the pipeline.
Cards, loans, splits and tickets aren’t extracted.
The app doesn’t consume Gold; Insights computes in the browser.
Data volume: demo scale. Don’t call it “big data”. Say: “Spark was chosen so the same code runs unchanged on a Databricks cluster when volume grows.”
5. Weaknesses I found
Know these before an interviewer finds them; they’re also great “what I’d improve” answers.

The watermark boundary.
created_at > since can skip rows: another row with the same timestamp, or a transaction that committed late with an earlier created_at.
Fix: re-read a small overlap window (e.g. >= since − 5 min) and deduplicate. Or use change data capture (CDC) from the database log.
Silver isn’t idempotent.
Silver appends, and deduplication is only within a run.
If the Spark task fails after appending and Airflow retries it, or the watermark is reset, duplicates land in Silver and inflate Gold.
Fix: a Delta MERGE on ledger_entry_id (an upsert), so re-runs are harmless.
latest_balance_after is wrong. It uses max(balance_after), which is the highest balance ever, not the latest. Fix: take the value from the row with the latest created_at, using a window or max_by.
VALID_EVENT_TYPES is defined but never used, and it’s stale (it’s missing LOAN_EMI and LOAN_DISBURSEMENT). New event types flow through without being validated.
Local Bronze isn’t kept as history. Each run overwrites the CSV with just the new rows. True Bronze is append-only and partitioned by ingest date, so you can replay it.
The local and Databricks variants differ.
Locally, Silver appends; on Databricks every layer is overwritten from the uploaded Bronze.
Users and wallets are exported but never used in Spark.
LEFT JOIN wallets would duplicate rows if a user ever had two wallets.
6. How to explain it in an interview
The 30-second version:

“FinVault’s app writes every money movement as double-entry ledger rows in Postgres. I built a medallion pipeline in PySpark.

Every night, Airflow extracts new ledger rows incrementally, using a watermark, into Bronze, stamped with ingestion metadata.
Silver enforces a schema, casts money to decimal, standardises categories, derives date fields and deduplicates on the entry ID.
Gold aggregates spending by user, month, category and event type, deliberately mirroring the app’s API, so I can reconcile the pipeline against production numbers.
It runs locally on Parquet, and the same transform functions run on Databricks with Delta tables in Azure Data Lake.”
The 2-minute version: walk the diagram in section 2, then add the design decisions:

Pure transform functions. Each takes a DataFrame and returns a DataFrame, so they’re unit-tested with small fixtures and reused unchanged by the local runner and the Databricks notebook.
Explicit schemas. No schema inference, so bad source data fails loudly instead of silently becoming strings.
Incremental in, full recompute out. Extraction is incremental; Gold is rebuilt because it’s small and correctness across history matters more than speed.
The orchestrator stays thin. Airflow only schedules and retries; the logic lives in Python modules.
Likely questions, with your answers:

“Why medallion?” Separation of concerns and replay. If a Silver rule is wrong, rebuild from Bronze without touching production. Each layer has a different consumer: Bronze for auditing, Silver for engineers, Gold for business users.
“Why Spark for small data?” Portability. The same code scales on Databricks. Locally it’s local[*] with shuffle.partitions=4, tuned for one machine.
“How is it incremental?” A watermark on created_at. Then volunteer weakness 1 and its fix; that shows maturity.
“What happens if the job fails halfway?” Airflow retries twice and then alerts. Be honest that a retry after the Silver append can duplicate rows, and say you’d make it idempotent with Delta MERGE.
“How do you test it?” There are 17 pytest tests with Spark fixtures:
Silver deduplication and normalisation.
Gold output shape.
A full fixture cycle through verify_ledger_cycle.
“How would you handle late-arriving data?” An overlap window plus idempotent MERGE, or CDC from the Postgres write-ahead log via Debezium.
“Why decimal?” Money must be exact; floating-point rounding errors compound in sums.
“Parquet vs Delta?” Parquet is just files. Delta adds a transaction log: ACID writes, MERGE, time travel and schema enforcement. That’s why the cloud path uses Delta, and why moving local to Delta is next on the list.
“How would you scale it?”
Partition Silver by event_date.
Use Delta with Z-ordering on user_id.
Run on Databricks job clusters.
Move from batch to CDC streaming for the freshest data.
Close with the roadmap. Say: “Next I’m making Silver idempotent with Delta MERGE, adding ledger reconciliation checks (every reference ID’s legs sum to zero), and modeling a star schema in dbt.” Interviewers like hearing that you know exactly what’s missing.

Shall I save this as a study guide, say docs/interview/medallion-pipeline.md? I can also start fixing weaknesses 1–4, which would let you say “fixed it” instead of “would fix it”.

![[Pasted image 20261009090601.png]]

![[Pasted image 20261009105400.png]]
