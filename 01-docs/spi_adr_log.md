# Architecture Decision Records — SPI (Spain Public Indicators)

**Solution / stack:** Microsoft Fabric · Lakehouse · Warehouse · Dataflows Gen2 · Notebooks (PySpark / Python) · Power BI (Import, ADR-020)
**Project:** SPI — public-data analytics platform (Spain indicators)
**Status:** Living document — maintained through Phase 5 development

---

## Purpose and governance

The Phase 0–4 documents are frozen. They record the state of the design at the close of
each phase and are not edited retroactively. Decisions that arise during Phase 5
development — refinements, corrections, and deliberate deviations from the frozen
specification — are recorded here instead, so the specification and the reasoning remain
separately traceable.

Each record follows a MADR-lite structure: context, decision, alternatives considered,
and consequences. A record is `Accepted` once ratified and implemented; superseded
records are marked and cross-referenced, never deleted. Object names, code, and paths
appear in `monospace` exactly as they exist in the system. Facts without a source of
truth are marked `[TBC: …]` and listed in the delivery note.

| ADR | Title | Status | Primarily affects |
|-----|-------|--------|-------------------|
| 001 | Local Python scripts scoped to Bronze-equivalent ingestion | Accepted | Validation strategy, Sprints 5–6 |
| 002 | Derived measures as DAX time-intelligence, not materialized fact rows | Accepted | Gold model, semantic model |
| 003 | INE base index only in the star; official variations retained in Bronze | Accepted | Silver logic, DAX measures |
| 004 | `VARCHAR` over `NVARCHAR` for all persisted Warehouse columns | Accepted | Gold DDL |
| 005 | Last run ordered by start_time | Accepted | Source ingestion |
| 006 | Capacity region and SKU decision | Accepted | Capacity strategy |
| 007 | Bronze ingestion orchestration | Accepted | Bronze pipeline |
| 008 | Warehouse collation: case-sensitive (reversed by addendum 2026-12-30) | Accepted | Gold layer |
| 009 | Logging: target, write mechanisms and status model | Accepted | Infrastructure |
| 010 | Gold load strategy for Dataflow sources: seeded dimensions, delete-by-source + append | Accepted | Gold fact load, Sprint 7 pipeline |
| 011 | Single workspace: no separate PROD environment | Superseded by 021 | Environment strategy |
| 012 | Bronze notebooks on the Fabric Python runtime | Accepted | Bronze notebooks, Sprint 5 |
| 013 | Construction Bronze stores the raw XLS grid | Accepted | Construction Bronze notebook, Sprint 6 Silver |
| 014 | Gold load for Energy, Construction and Tax as a T-SQL stored procedure | Accepted | Gold fact load, Sprint 6 |
| 015 | Silver period completeness and source anomalies | Accepted | Silver notebooks, Gold validation, report |
| 016 | Construction Silver: layout parsing and vocabulary | Accepted | Construction Silver notebook, Gold dimensions |
| 017 | Tax Silver: additive concepts and regional scope | Accepted | Tax Silver notebook, Gold dimensions, report |
| 018 | Layer orchestration: layer pipelines invoke the per-source pipelines | Accepted | Layer and master pipelines, log gate, Sprint 7 |
| 019 | Paid Fabric capacity in Sweden Central | Accepted | Capacity strategy, Sprint 8 rebuild |
| 020 | Power BI semantic model in Import mode, saved as PBIP | Accepted | Semantic model, report |
| 021 | Dev/Test/Prod workspaces on a single F2 capacity | Accepted | Environment strategy, CI/CD |

---

## ADR-001 — Local Python scripts scoped to Bronze-equivalent ingestion

**Status:** Accepted · 2026-07-01 · Sprint 3

**Context.** Sprints 1–2 produced local Python scripts (`pandas`, `openpyxl`, `xlrd`,
`requests`) to de-risk the five sources before cloud development, together with Parquet
snapshots of their output. The scripts implement ingestion, error control, logging, and
metadata only; they perform no transformation. The medallion layer that these prototypes
and snapshots represent must be fixed, because it determines how they are used downstream.

**Decision.** The local scripts are prototypes of the Bronze notebooks. Their Parquet
snapshots are Bronze extraction baselines, not Silver baselines. The mapping is
deliberate: local scope (ingest, control, log, metadata; no business logic) is exactly
the Bronze definition.

**Alternatives considered.**
- Treat the local output as a Silver baseline. Rejected: it would require transforming
  twice — once in local `pandas`, once in cloud PySpark — which does not port 1:1 across
  the two APIs and blurs the Bronze/Silver boundary.
- Skip local validation. Rejected: the expensive risk is source-specific and structural
  (merged cells in the XLS, crosstab unpivot in the XLSX, API pagination, encoding). It
  is cheaper to resolve locally than mixed with cloud runtime and compute cost.

**Consequences.**
- Sprint 5 reconciliation (Bronze notebook output vs. local Parquet) is apples-to-apples.
- Silver has no local baseline. Silver validation in Sprint 6 runs against source totals,
  geographic-filter cardinality (three regions), and spot-checks — not against Parquet.
  Recorded here so it is planned rather than improvised.
- The frozen `phase5_dev_plan.md` describes the local step as producing "the expected
  transformation result" and "column transformations applied". That wording no longer
  matches the scripts' scope. The correction lives in this record; the phase document is
  not edited. `[TBC: align the repository README / dev-plan summary to "Bronze extraction
  baseline" at its next revision.]`

**Addendum — 2026-10-03: Reconciliation results.**
- **Energy (2026-09-30).** 457 rows in Fabric against 448 locally. All 36 region-year
  groups from 2014 to 2025 match exactly on row count and value sum. 2026 has more months
  in Fabric (local Parquet ingested 2026-06-20).
- **Construction.** See ADR-013, validation 2026-10-01 (+4 rows per file).
- **Tax.** See ADR-013, validation 2026-10-03 (+3 months).

**Conclusion.** The local baselines are older than the live sources, so reconciliation
compares structure and overlapping periods, not total row counts.

---

## ADR-002 — Derived measures as DAX time-intelligence, not materialized fact rows

**Status:** Accepted · 2026-07-01 · Sprint 3

**Context.** Phase 4 §4 models the four derived measures (YoY, MoM, YTD, QTD) as
additional fact rows selected through a `spi_dim_measure` dimension. This pattern was
carried over from the author's on-premise production system for the Comunidad de Murcia
(Microsoft stack, 80+ sources), where the same five measures are always required per
source. The same per-source requirement holds in SPI: the final Power BI report needs the
five measures for each of the five sources.

**Decision.** In SPI the derived measures are implemented as DAX time-intelligence over
`spi_dim_calendar` and `indicator_value`. `spi_dim_measure` and `fact.measure_key` are
removed; the fact stores only the base index. The per-source requirement is met by DAX:
the four derivations are defined once and apply uniformly to any source the report
filters, so all five measures remain available for every source without being stored.

**Alternatives considered.**
- Keep materialization, as in Murcia. This is the correct choice *for Murcia* and is
  retained there. Its justification is multi-surface consumption: the same measures are
  served to Power BI **and** to a web/API layer, so precomputing them in the fact makes
  them tool-agnostic and guarantees an identical YoY across every consumer; at 80+
  governed sources the case is stronger still. That driver does not exist in SPI. Gold is
  consumed by a single surface — Power BI via Direct Lake — with no web or API over Gold.
  With the driver removed, only the costs of materialization remain: a fact multiplied ×5
  (dead weight against Direct Lake's columnar paging); calculation logic baked into ETL
  (a change to the YTD definition would force pipeline edits and a backfill instead of a
  measure edit); and the aggregation risk of summing across measure types. Rejected for
  SPI on that basis.

**Consequences.**
- Fact grain drops from five dimensions to four. Implemented in
  `03-src/warehouse/spi_gold_ddl.sql`.
- `indicator_value` becomes `NOT NULL`. The `NULL` allowance in the frozen DDL existed
  only for derived-measure rows, which no longer exist; a base-index row without a value
  is not meaningful (a missing period is simply an absent row).
- DAX implementation note: standard time-intelligence expects a contiguous date table.
  `spi_dim_calendar` is monthly, so it gains a `date` column (first day of the month)
  marked as the model's date table. See ADR-003 for the non-additivity constraint on
  these measures.
- Portfolio rationale: the decision is documented with the Murcia-versus-SPI contrast
  because the contrast *is* the justification. Knowing both patterns and selecting per
  context is the distinction being demonstrated. This is intentional.

---

## ADR-003 — INE base index only in the star; official variations retained in Bronze

**Status:** Accepted · 2026-07-01 · Sprint 3

**Context.** The INE files (IPC, IPI) ship four measures per series: the base index plus
three official variations. The other three sources (Energy, Construction, Tax) ship a
single value. A uniform grain across the five sources requires a single base measure
(see ADR-002).

**Decision.** Silver isolates the base-index row; only it reaches the star schema. The
three official INE variations are not discarded: Bronze retains them (Bronze stores
source data as received), and they serve as a reconciliation baseline — the
DAX-computed derivations are validated against INE's official published figures.

**Alternatives considered.**
- Load all four INE measures. Rejected: it reintroduces the heterogeneity ADR-002
  removes — one measure stored as data for INE, computed as DAX for the rest — a
  two-mechanism model that a reviewer would question.
- Discard the variations entirely. Rejected: they are free, authoritative validation
  data from the issuing institution.

**Consequences.**
- The Silver filter is row-based, not column-based: the four measures arrive stacked,
  distinguished by a series-metadata column. Post-filter cardinality check:
  `silver_rows = periods × regions × 1`.
- Non-additivity constraint. An index is not additive, so `DATESYTD` / `TOTALYTD` with
  SUM semantics produce incorrect results. The derivations are ratios
  (`variation = index_t / index_(t-n) − 1`) and INE's specific accumulations
  (year-to-date compares the current month against December of the prior year). Each DAX
  measure states this semantics explicitly. This constraint applies to all five sources,
  not only INE.
- The Bronze-vs-official reconciliation is itself a portfolio artifact: it shows computed
  logic checked against the source authority rather than trusted blindly.
  `[TBC: record the reconciliation outcome once Silver and Gold are built in Sprint 6.]`

**Addendum — 2026-10-17: CPI reconciliation against INE.** The report's annual
rate (`YoY %`, computed from the base index, ADR-002) was compared with INE's
published annual CPI rate for Nacional, *Índice general*, January–September
2026, at one decimal. All nine months match (2.3% in January to 4.9% in
September). This closes the `[TBC]` above for IPC. The other sources have no
official rate to compare against in the same form.

---

## ADR-004 — `VARCHAR` over `NVARCHAR` for all persisted Warehouse columns

**Status:** Accepted · 2026-07-01 · Sprint 3

**Context.** Phase 4 §4 writes the Gold DDL entirely in `NVARCHAR`. Fabric Warehouse does
not support `NVARCHAR` for persisted table columns.

**Decision.** All persisted string columns use `VARCHAR` under the Warehouse default
collation `Latin1_General_100_BIN2_UTF8` (UTF-8), which stores Unicode natively — for
example `Cataluña` in `region_name`. Implemented in
`03-src/warehouse/spi_gold_ddl.sql`.

**Evidence.** Microsoft Learn — *Data types in Fabric Data Warehouse*: `nvarchar`,
`nchar`, and `ntext` are unsupported for persisted objects; `varchar` with a UTF-8
collation is the supported Unicode string type.

**Alternatives considered.** None viable: `NVARCHAR` is unsupported for persisted
Warehouse tables. The frozen Phase 4 §4 DDL would fail at `CREATE TABLE` as written.

**Consequences.**
- Mechanical `NVARCHAR(n) → VARCHAR(n)` across the four dimensions and the fact table.
- No behavioral change for Unicode content under the UTF-8 collation.
- Reserved-word column names (`[year]`, `[month]`, `[quarter]`) are bracketed defensively.
- Related Fabric constraints applied in the same DDL, for completeness: `PRIMARY KEY` and
  `FOREIGN KEY` are declared `NONCLUSTERED … NOT ENFORCED` (Fabric does not enforce
  constraints; they document the model and enable Power BI relationship detection); and
  `IDENTITY` is not used (surrogate keys are assigned via seed inserts for fixed
  dimensions and programmatically for `spi_dim_calendar` and `spi_dim_indicator`).

---

## ADR-005 — Latest-run identification ordered by start_time

**Status:** Accepted · 2026-07-01 · Sprint 3

**Context.** Phase 4 §10.4 selects the latest run with `MAX(run_id)`, but
`run_id` is a GUID `STRING`. GUIDs are not monotonic, so `MAX(run_id)`
returns an arbitrary run, not the most recent one.

**Decision.** The latest run is the `run_id` of the row with the maximum
`start_time`. No schema change: `start_time` already exists.

**Alternatives considered.** Add a monotonic `run_seq` or a run-level
`run_started_at` column. Rejected for portfolio scope: `start_time` already
orders runs reliably without widening the table.

**Consequences.** The §10.4 diagnostic queries are corrected in
`03-src/lakehouse/spi_log_table_ddl.sql`. No impact on the helper, which
updates by `(run_id, pipeline_name)`.

---

## Pending — not yet ratified

- **Source seed values.** `spi_dim_source` is seeded with `update_frequency = 'Monthly'`
  for all five sources and `source_url = NULL`. `[TBC: confirm official source URLs for
  the final source catalog.]`

---

## ADR-006 — Fabric capacity: trial F4 in North Europe

**Date:** 2026-08-22
**Status:** Accepted

### Context

Fabric trial capacity became available after the 90-day tenant age
restriction lapsed. Activation offers a one-time region choice that
cannot be changed afterwards: relocating a workspace to a different
region requires deleting all non-Power BI Fabric items first.

Tenant home region is Spain Central (Madrid). Spain Central was not
offered in the trial capacity region dropdown. The dialog pre-selected
Australia East, which is neither the home region nor a viable choice
from Spain.

The Azure SQL Database source is hosted in North Europe.

Trial capacity was provisioned at F4 (4 CUs). No resize option is
exposed for this tenant.

Capacity: `Trial-20260821T221247Z-…` (full identifier in `99-private/`)
Activated 2026-08-21, expires 2026-10-20.

### Decision

Deploy trial capacity in **North Europe**, accepting a split between
tenant home region (Spain Central) and capacity region (North Europe).

### Rationale

- Co-locates compute with the Azure SQL source, avoiding cross-region
  transfer on the highest-volume ingestion path.
- North Europe supports all Fabric workloads required by SPI.
- EU data residency is maintained for Spanish public sector data.
- Latency from Barcelona (~35-45 ms) is acceptable for development.

### Consequences

- Multi-geo configuration: tenant-level storage remains in Spain
  Central; SPI workspace content resides in North Europe. Items
  requiring availability in both regions (e.g. Fabric SQL Database)
  are excluded from scope. Warehouse is used instead.
- F4 provides 8 Spark vCores. Ingestion of the five sources must be
  sequenced rather than parallelised. See ADR-007 (orchestration order).
- Default Medium starter pool sessions exceed the available vCores;
  Spark autoscale must be pinned to 1 node.
- All Fabric items must be reproducible from the repository so that
  capacity lapse costs time, not work. F2 pay-as-you-go identified
  as fallback.

### Notes

Warehouse and SQL analytics endpoint CU consumption calculations
changed in August 2026. Cost baselines must be measured on this
capacity, not taken from external sources.

### Addendum — 2026-08-31: Azure SQL access model

Phase 4 §8.3 specifies least privilege (CREATE USER FROM EXTERNAL
PROVIDER + GRANT SELECT on the staging table). Not implemented: the
Fabric identity is already the Entra admin of spi-sqlserver-gb and
holds full access by default. The project operates with a single
identity; creating a second principal solely to demonstrate least
privilege was judged out of scope. In a client engagement, Fabric
would authenticate as a dedicated service principal with SELECT on
the source table only.

### Addendum — 2026-10-16: paid capacity in Sweden Central

This ADR stands for the trial capacity. The paid capacity is in Sweden
Central, not North Europe: the North Europe quota was rejected. The
workspace is rebuilt there after the trial. See ADR-019.

---

## ADR-007 — Bronze ingestion orchestration: order, dependencies and logging

**Date:** 2026-08-24
**Status:** Accepted

### Context

`spi_pl_bronze` ingests five independent public data sources into the
Bronze layer. No source depends on the output of any other. The pipeline
must therefore decide execution order, failure semantics between
sources, and how each source records its outcome.

Capacity is F4 (see ADR-006), providing 8 Spark vCores with autoscale
pinned to a single node. The three notebook activities contend for this
resource; the two Copy Activities do not consume Spark.

Phase 1 catalogues the sources in ascending order of ingestion
complexity. Phase 2 specifies the Bronze ingestion tool per source.

### Decision

**Execution order** (linear chain, complexity-ascending):

| # | Source | Bronze ingestion tool | Format |
|---|--------------|------------------------------|-------------------|
| 1 | IPC (INE) | Pipeline — Copy Activity | CSV (HTTP) |
| 2 | IPI (INE) | Pipeline — Copy Activity | Azure SQL |
| 3 | Energy (REE) | Notebook (Python) | REST API / JSON |
| 4 | Construction | Notebook (Python) | 4 × legacy XLS |
| 5 | Tax (AEAT) | Notebook (Python) | XLSX, multi-sheet |
| 6 | Log gate | Lookup + If Condition + Fail | — |

**Dependency semantics:**

- Activities 1→5 are chained **On completion**. A failure in one source
  does not prevent subsequent sources from attempting ingestion.
- Layer transitions in `spi_pl_master` (Bronze → Silver → Gold) remain
  **On success**. Transforming un-ingested data is worse than not
  running.

**Logging:**

- Sources 3–5 (notebooks) log their own outcome via `spi_logging.py`.
- Sources 1–2 (Copy Activities) cannot execute Python. Each is followed
  by a **Script activity** issuing T-SQL against the log table.
- Activity 6 reads the log for the current run and **fails the pipeline
  deliberately** if any source reported failure.

### Rationale

- **Complexity-ascending order enables fail-fast.** Configuration
  problems with the workspace, capacity or Lakehouse surface while
  ingesting a plain CSV, not while debugging merged cells in `xlrd`.
- **On completion reflects the domain.** The sources are genuinely
  independent; a REE API outage should not block Tax ingestion.
- **Activity 6 is required, not optional.** With every activity chained
  on completion, a pipeline whose third source failed reports
  *Succeeded*. Green pipeline with missing data is a silent failure.
  The log gate restores truthful run status while preserving partial
  execution.
- **Script activities keep logging co-located with the source.** Each
  source records its own outcome at the moment it occurs, consistent
  with notebook behaviour. The alternative — deriving sources 1–2
  outcomes from pipeline expressions inside activity 6 — produces no
  record at all if the pipeline dies before reaching it.

### Alternatives considered

**Parallel execution of activities 1 and 2.** IPC and IPI are Copy
Activities and do not contend for Spark vCores, so they could run
concurrently. Deferred: expected saving is under one minute, while
cold Spark session startup across three sequential notebooks is the
dominant cost on F4. Revisit after the step-8 baseline measurement
quantifies actual runtimes. Spark session reuse across notebook
activities is the higher-value optimisation to investigate at that
point.

### Consequences

- Pipeline contains 8 activities: 2 Copy + 2 Script + 3 Notebook +
  1 log gate (gate expands to Lookup, If Condition, Fail).
- Partial ingestion is a supported outcome. Downstream Silver
  processing must tolerate a Bronze table being stale rather than
  assuming all five refreshed together.
- The log table becomes load-bearing: it is the only record of what
  actually ran. Its DDL is already committed
  (`spi_log_table_ddl.sql`).
- Three sequential cold Spark sessions per run. Accepted for now,
  measured at step 8.

### Addendum — 2026-08-26: measured baseline

The rationale above assumed cold Spark session startup was the dominant
runtime cost. Measurement contradicts this: session attach was ~5 seconds
on the Starter pool, not minutes. That argument for deferring parallel
execution of activities 1 and 2 does not hold.

A stronger constraint was measured in its place. A single Spark session
consumed 1,375.95 CU-seconds over 343.98 seconds of session lifetime —
4.0 CU per second, the full FTL4 allocation, held continuously for as
long as the session is alive regardless of whether it is computing.

Consequences for this ADR:

- Sequential execution of activities 3–5 is not a prudential choice but
  a capacity constraint: two concurrent Spark sessions would require
  8 CU against an available 4.
- High concurrency mode is enabled at workspace level, allowing notebook
  activities within a pipeline to share one session. Whether this applies
  to the three Bronze notebooks is unverified and should be tested at
  step 8; if it works, the three notebooks cost one session rather than
  three.
- Deferral of parallel execution for activities 1 and 2 stands, but on
  the grounds of measuring before optimising rather than on session
  startup cost.
- Warehouse operations consumed 3,011 CU-seconds during DDL execution,
  more than the notebook session. Warehouse activity is not negligible
  on this capacity.

Decision unchanged.

### Addendum — 2026-08-28: constraint restated after first pipeline run

The 2026-08-26 addendum established that a Spark session consumes
4.0 CU/second. First end-to-end pipeline execution (IPC Bronze
ingestion, 331,520 rows) allows the constraint to be stated precisely.

Measured, full day of activity including DDL work, interactive queries
and the pipeline run:

| Item | CU-seconds |
|-------------------|------------|
| spi_warehouse | 1,694.93 |
| spi_lakehouse | 198.64 |
| **Total** | **1,893.58** |

Daily capacity budget at FTL4: 4 CU x 86,400 s = 345,600 CU-seconds.
Consumption represents 0.55% of one day. Average utilisation 0.38%,
peak 1.18%, zero throttling and zero rejections.

**The constraint is instantaneous concurrency, not daily volume.**
Two concurrent Spark sessions each require the full 4 CU at the same
moment and cannot coexist. Total consumption over a day is negligible;
the full five-source pipeline is expected to remain within a few
percent of the daily budget and could run many times per day without
approaching the ceiling.

Sequential execution of activities 3-5 therefore stands, but the
justification is the instantaneous CU ceiling — not capacity scarcity.
The earlier framing ("capacity is tight") is inaccurate and should not
be used in defense of this decision.

Note: item-level figures are daily aggregates and include interactive
development queries. Per-activity attribution requires the Operations
tab or TimePoint drill-through; not isolated at time of writing.

Decision unchanged.

### Addendum — 2026-10-13: log gate rationale restated

The Rationale says that with every activity chained On completion, a
pipeline whose source failed reports *Succeeded*. The validations
contradict this. In ADR-009 (2026-09-30 and 2026-10-06), a failed
Notebook activity followed by a Script activity chained On completion
left the pipeline **Failed**, although the Script activity succeeded.

The gate is still required, for two reasons:

- **Completeness.** A source that logged nothing (its Script activity
  did not run or failed) leaves no `failed` row. Only a count of the
  sources logged against the sources expected detects it.
- **One clear failure message.** The gate fails the run with one
  message naming the failed sources, instead of leaving the reader to
  find them in the monitoring view.

Decision unchanged. Implemented per ADR-018.

### Addendum — 2026-10-13 (second): standalone runs only

The previous addendum's statement holds for standalone runs only. When
invoked by a parent, a child pipeline whose Notebook activity failed and
whose On-completion Script activity succeeded reported *Succeeded*
(ADR-018, Validation 2026-10-13).

The gate is therefore needed for failure detection as well as for
completeness. This restores the original rationale: with every activity
chained On completion, a source failure does not turn the run red on
its own.

Decision unchanged.

## ADR-008 — Warehouse collation: case-insensitive

**Date:** 2026-08-26
**Status:** Accepted

### Context

Fabric Warehouse defaults to `Latin1_General_100_BIN2_UTF8`, a binary
case-sensitive collation. This differs from SQL Server and Azure SQL
Database, where case-insensitive collations are the conventional
default.

Collation is fixed at warehouse creation and cannot be altered
afterwards. Changing it requires creating a new warehouse and
migrating all objects and data.

SPI conforms geographic and indicator attributes across five
independent Spanish public data sources (INE, REE, MITMA, AEAT), each
with its own capitalisation conventions for region names and category
labels.

### Decision

Set the workspace collation to
`Latin1_General_100_CI_AS_KS_WS_SC_UTF8` before creating
`spi_warehouse`, so the warehouse inherits it at creation.

Case-insensitive, accent-sensitive.

### Rationale

- **Cross-source conformance.** Under a case-sensitive collation,
  `'Cataluña'` and `'CATALUÑA'` are distinct values. Every
  capitalisation inconsistency between sources becomes a silently
  failed join in the Gold layer — a data quality defect that produces
  no error, only missing rows.
- **Accent sensitivity retained.** The `AS` component means `'Cataluña'`
  and `'Cataluna'` remain distinct. This is intended: the objective is
  normalising case, not stripping diacritics from Spanish place names.
- **Consistency with the author's SQL Server background** and with the
  conventions of the Azure SQL source system, reducing the risk of
  case-related defects introduced by habit.
- **Object name resilience.** `dbo.spi_dim_region` and
  `dbo.Spi_Dim_Region` resolve identically, removing a class of
  avoidable errors across DDL, notebooks, Dataflows and DAX.

### Alternatives considered

**Accept the `BIN2_UTF8` default.** Binary collation offers more
efficient string filtering and sorting over Parquet. Rejected: the
performance advantage is irrelevant at SPI's data volumes (fact table
estimated ~360,000 rows before the ADR-002 measure reduction), while
the join-correctness risk is material and manifests silently.

### Consequences

- Slightly less efficient string comparison in the Warehouse. Not
  measurable at this scale.
- **Applies to the Warehouse only.** Spark string comparisons in the
  Lakehouse remain case-sensitive regardless of this setting.
  Case normalisation of dimension attributes therefore still belongs
  in the Silver layer; this collation is a safety net for the Gold
  join, not a substitute for cleansing.
- Irreversible for `spi_warehouse`. Any future warehouse created in
  this workspace inherits the same collation unless the workspace
  setting is changed first.
- The PROD warehouse created in Sprint 8 must be created in a
  workspace with the same collation setting, or DEV and PROD will
  diverge in join behaviour. Verify before creating PROD.

### Addendum — 2026-12-30: case-sensitive, the Fabric default

**Reverses the Decision above.** The rest of the record is kept as
written.

**Finding.** `spi_warehouse` in Dev is `Latin1_General_100_BIN2_UTF8`,
case-sensitive, and so is the SQL analytics endpoint of `spi_lakehouse`
(`sys.databases`, 2026-12-30). Both were created on 2026-10-21, in the
rebuild on F2 (ADR-019). The workspace collation setting is at the Fabric
default, and `rebuild_checklist.md` did not list it, so it was most likely
missed. The repository kept describing a case-insensitive Warehouse.

**Decision.** Use the Fabric default, `Latin1_General_100_BIN2_UTF8`, in
Dev, Test and Prod. The existing Warehouse is not recreated.

**Why the original reason no longer holds.** The risk was a difference in
capitalisation dropping rows with no error. A missing key now stops the
load instead:

- `dbo.spi_sp_gold_load` throws on a null key before it touches the fact
  (ADR-014).
- The IPC and IPI Gold dataflows resolve their text keys in M, not in the
  Warehouse, so its collation does not affect them. The fact's key columns
  are `NOT NULL`, so an unresolved key cannot be stored.
- Join values are copied from the source data, not retyped (ADR-010).

The Warehouse has been case-sensitive since 2026-10-21, and the validation
of 2026-12-30 found Gold equal to Silver and no orphan keys (ADR-018).

**Alternatives considered.**

- **Recreate the Dev Warehouse as case-insensitive.** Rejected: it gets a
  new ID, which appears in 17 files under `03-src/`, besides the dataflow
  destinations and the Power BI source, for no gain in the data.
- **Case-insensitive in Test and Prod only.** Rejected: the same query
  could work in one environment and fail in another.

**Consequences.**

- Object and column names must be written with their exact capitalisation
  in T-SQL.
- Test and Prod need no change: both workspaces are at the default
  (checked 2026-12-30).
- Partly answers "Warehouse collation" in ADR-021, "To verify before
  promoting anything": source and targets now share the default. The
  collation of each deployed Warehouse is still checked before its first
  load.

## ADR-009 — Logging: target, write mechanisms and status model

**Date:** 2026-08-27
**Status:** Accepted

### Context

ADR-007 specifies a Script activity issuing T-SQL after each Copy
Activity, and a log gate that reads the log table to determine whether
the pipeline should fail. Phase 4 §2.3.3 places the logging table in
`spi_lakehouse`.

These are incompatible. A Lakehouse's SQL analytics endpoint is
read-only; T-SQL cannot INSERT into a Lakehouse Delta table. One of
the two specifications has to move.

The Spark connector for Fabric Data Warehouse supports writes from
PySpark on Runtime 1.3, but writes in two phases — staging the
DataFrame to intermediate storage, then COPY INTO the target table.

### Decision

The log table is `spi_warehouse.dbo.spi_log_pipeline_execution`.

Write paths by execution context:

| Component | Mechanism |
|-----------------------------|--------------------------------------------|
| Copy Activities (IPC, IPI) | Script activity → T-SQL INSERT/UPDATE |
| Notebooks (Energy, Constr., Tax) | `notebookutils.data.connect_to_artifact()` |
| Log gate | Lookup + If Condition + Fail |

**Status model — two-phase.** Each step INSERTs with
`status = 'running'` on entry, then UPDATEs to `success` or `failed`
on exit. `run_id` is the master pipeline GUID (`@pipeline().RunId`),
propagated to all children, correlating every row from one execution.

### Rationale

- **Single log target.** One table, queried by one log gate. Splitting
  the log across Lakehouse and Warehouse would require the gate to
  read from two places and reconcile them.
- **Each write path is native to its context.** Script activities
  already speak T-SQL. Notebooks get a direct SQL connection without
  leaving Python.
- **`synapsesql()` rejected for logging.** Two-phase staging plus
  COPY INTO is disproportionate for single-row inserts. It remains
  the correct choice for bulk DataFrame writes if Gold loading needs
  one.
- **Two-phase status gives execution visibility.** An orphaned
  `running` row is diagnostic evidence: the step started and died
  without exiting cleanly. A single insert-on-completion design
  cannot distinguish "crashed" from "never started".

### Alternatives considered

**Log table in Lakehouse, Notebook activity for Copy Activity
logging.** Rejected. A Spark session consumes 4.0 CU/second — the
full FTL4 allocation (see ADR-007 addendum). Starting a session to
write two log rows is not justifiable.

**Single INSERT at completion.** Simpler and halves the round trips,
but loses in-flight visibility and cannot distinguish a crash from a
step that never ran. Rejected.

### Consequences

- **Supersedes Phase 4 §2.3.3** regarding log table location. The
  Lakehouse continues to hold Bronze and Silver Delta tables.
- `spi_logging.py` retains the interface specified in Phase 4 §10;
  only its internals change from a Delta write to a Warehouse
  connection.
- **The log gate must treat `running` as a failure state.** Otherwise
  a crashed notebook leaves a row that is neither `success` nor
  `failed`, and the gate passes it silently — reintroducing exactly
  the green-pipeline/missing-data problem ADR-007 exists to prevent.
- Every logging call is two round trips against the Warehouse.
  Warehouse operations are not free on FTL4 (~3,011 CU-s observed
  during DDL execution); the cost of ~20 log writes per run should be
  measured at step 8.
- Notebook write path depends on `notebookutils.data` being available
  in Runtime 1.3, and on its authentication behaviour under
  pipeline-triggered execution rather than interactive sessions.
  Unverified at time of writing.

### Notes — Fabric Warehouse T-SQL findings

Encountered while implementing the log table DDL:

- `TIMESTAMP` is not a date/time type in T-SQL; it is a deprecated
  synonym for `ROWVERSION`, and only one is permitted per table.
  Use `DATETIME2(6)` — Fabric caps datetime2 precision at 6 digits,
  not SQL Server's 7.
- `VARCHAR` without an explicit length silently defaults to
  `VARCHAR(1)`. Lengths must always be stated explicitly.

### Amendment — 2026-08-28: asymmetric status model

The original decision specified two-phase logging (INSERT 'running',
then UPDATE) uniformly across all sources. Implementation of the IPC
Copy Activity established that this is not appropriate for
pipeline-native activities.

**Revised decision.**

| Component | Status model |
|------------------------|--------------------------------------|
| Copy Activities | Single-phase: one INSERT after completion |
| Notebooks | Two-phase: INSERT 'running', UPDATE on exit |

**Rationale — failure mode, not convenience.**

A notebook controls its own error handling and can update its row to
'failed' via try/except. What it cannot catch is a hard termination:
session loss, out-of-memory, capacity throttling. The orphaned
'running' row is the only evidence such a failure occurred.

A Copy Activity cannot self-report. The pipeline logs on its behalf
via a Script activity chained On completion, reading
`activity('cp_<source>').Status`. A pre-insert would only record that
the preceding Script ran — information already visible in the
monitoring view.

The gate's completeness check (`sources_logged < 5`) already covers
the residual case: a Copy Activity failing without its Script
executing produces no log row, which fails the pipeline. The
'running' row is therefore redundant for correctness in this path and
diagnostically least useful where it is cheapest to omit.

**Implementation note.** Pipeline parameter defaults must be literals,
so `run_id` cannot default to `@pipeline().RunId`. Both the Script
activities and the log gate use:

    @{if(empty(pipeline().parameters.run_id),
         pipeline().RunId,
         pipeline().parameters.run_id)}

Standalone runs log their own RunId; runs invoked by `spi_pl_master`
log the master's, preserving correlation across child pipelines.

### Addendum — 2026-09-09: notebook write mechanism invalid

The decision specifies notebooks writing log rows via
`notebookutils.data.connect_to_artifact()`. That method does not exist
in Runtime 1.3, and no equivalent exists elsewhere in `notebookutils`
(see `lessons-learned.md`).

The Copy Activity path (Script activity → T-SQL) is unaffected and
remains valid. The notebook path requires a replacement mechanism.
Candidates: the Spark connector `synapsesql()` (rejected in the original
decision as disproportionate for single-row writes, but functional), or
relocating notebook logging outside the notebook — a Script activity
after each Notebook activity, reading the notebook's exit value.

Deferred to Sprint 5, where the first Bronze notebook provides a real
consumer to design against.

### Addendum — 2026-09-30: notebook logging resolved

**Decision.** Notebooks do not write log rows. Each Notebook activity is
followed by a Script activity, chained **On completion**, that writes
the log row with T-SQL. This is the same mechanism the Copy Activities
already use.

**Status model — now uniform single-phase.** The two-phase model for
notebooks (2026-08-28 amendment) existed because a notebook cannot
record its own hard termination. An external observer can: if the
session dies, the Notebook activity reports `Failed`, and the Script
activity still runs and records it. The `running` row is no longer
needed. All components log one row, after completion.

**Notebook contract.**

| Outcome | Notebook behaviour | Script activity reads |
|---|---|---|
| Success | `notebookutils.notebook.exit(json.dumps({...}))` with `rows_written` | `activity('nb_…').output.result.exitValue` |
| Failure | Raises. Never catches and exits cleanly | `activity('nb_…').Status`, `activity('nb_…').error.message` |

`notebookutils.notebook.exit()` is called outside any `try/except`,
because a broad `except Exception` can swallow it.

**Alternatives rejected.**

- **`synapsesql()`.** It appends DataFrames through staging plus COPY
  INTO. It cannot UPDATE, so it cannot implement the status model, and
  it pays the staging cost for a single row. It also requires a Spark
  session (see ADR-012).
- **Notebook self-logging through a direct SQL connection.** It is
  functional in principle, but it adds a second write path with
  unverified authentication under pipeline execution, while the Script
  path is already proven in Sprint 4.

**Consequences.**

- One log write mechanism for every component: Copy Activities,
  notebooks, and the Dataflows from Sprint 7 (ADR-010).
- `spi_logging.py` has no consumer. It is retired in a separate change.
- Interactive notebook runs do not log. This is intended: the log table
  records orchestrated runs.
- The gate's rule "treat `running` as failure" becomes unreachable, but
  it is kept as a defensive check.
- Supersedes the notebook row of the original decision table and the
  2026-08-28 asymmetric model.

### Validation — 2026-09-30

`spi_pl_bronze_energy`, run standalone.

| Run | Notebook activity | Script activity | Pipeline | Log `status` | `rows_processed` | `error_message` |
|---|---|---|---|---|---|---|
| Success | Succeeded | Succeeded | Succeeded | `success` | 457 | NULL |
| Failure (`START_YEAR = 'abc'`) | Failed | Succeeded | Failed | `failed` | NULL | Contains the `TypeError` |

The failure was forced with a base parameter of the wrong type (see
`lessons-learned.md`, Data Pipelines). In both runs the Script activity
ran On completion and recorded the outcome — the behaviour the
2026-09-30 addendum depends on.

### Validation — 2026-10-06: Silver pipelines

`spi_pl_silver_energy`, `spi_pl_silver_construction` and
`spi_pl_silver_tax`, each run standalone, three runs in order.

| Pipeline | Run | Notebook activity | Script activity | Pipeline | Log `status` | `rows_processed` | `error_message` |
|---|---|---|---|---|---|---|---|
| `spi_pl_silver_energy` | Success | Succeeded | Succeeded | Succeeded | `success` | 457 | NULL |
| `spi_pl_silver_energy` | Failure (source table renamed) | Failed | Succeeded | Failed | `failed` | NULL | Contains the `TableNotFoundError` |
| `spi_pl_silver_energy` | Success (rerun) | Succeeded | Succeeded | Succeeded | `success` | 457 | NULL |
| `spi_pl_silver_construction` | Success | Succeeded | Succeeded | Succeeded | `success` | 1338 | NULL |
| `spi_pl_silver_construction` | Failure (source table renamed) | Failed | Succeeded | Failed | `failed` | NULL | Contains the `TableNotFoundError` |
| `spi_pl_silver_construction` | Success (rerun) | Succeeded | Succeeded | Succeeded | `success` | 1338 | NULL |
| `spi_pl_silver_tax` | Success | Succeeded | Succeeded | Succeeded | `success` | 3540 | NULL |
| `spi_pl_silver_tax` | Failure (source table renamed) | Failed | Succeeded | Failed | `failed` | NULL | Contains the `TableNotFoundError` |
| `spi_pl_silver_tax` | Success (rerun) | Succeeded | Succeeded | Succeeded | `success` | 3540 | NULL |

The Silver notebooks have no parameters cell, so the wrong-type base
parameter used on 2026-09-30 is not available. The failure was forced
by a temporary change to the source table name in the notebook. The
change was reverted, and the success rerun confirms the revert. In
every run the Script activity ran On completion and recorded the
outcome.

## ADR-010 — Gold load strategy for Dataflow sources: seeded dimensions, delete-by-source + append

**Date:** 2026-09-28
**Status:** Accepted

### Context

All five sources converge into a single fact table,
`dbo.spi_fact_indicators`. IPC and IPI reach Gold through Dataflows
Gen2 (`spi_df_gold_ipc`, `spi_df_gold_ipi`); the other three sources
will reach it through a notebook in Sprint 6.

Three platform facts shape the load design:

- A Dataflow Gen2 destination offers only **Append** or **Replace**.
  Replace truncates the entire destination table, not the rows the
  dataflow produced.
- Fabric Warehouse constraints are declared `NOT ENFORCED`. Nothing in
  the Warehouse prevents duplicate rows on the fact's composite key.
- Phase 4 §6.3 specifies Append without addressing reruns, and Phase 4
  §6.1 specifies seeded dimensions without defining how keys are
  resolved.

### Decision

**1. Fact load: delete this source's rows, then Append.**

```sql
DELETE FROM dbo.spi_fact_indicators WHERE source_key = <n>;
```

followed by the source's Gold dataflow in Append mode. Each source owns
only its own rows. Reruns are idempotent, and a load of one source
never touches another.

**2. Dimensions are seeded, not derived from source data.**
`spi_df_gold_dimensions` defines region, source and indicator rows as
literal lists (Enter Data), and generates `spi_dim_calendar` in M from
2000-01 to December of the current year. Keys are assigned explicitly,
so rebuilding a dimension never changes an existing key.

**3. Fact keys are resolved by lookup, never by parsing source codes.**
Gold dataflows merge Silver against each dimension (Left outer) and take
the surrogate key from the match. `calendar_key` is computed as
`year * 100 + month`; `source_key` is a per-source constant.

**4. Silver speaks the dimension vocabulary.** Mapping source labels to
canonical dimension values (`13 Madrid, Comunidad de` → `Madrid`,
`Total Nacional` → `Nacional`) is each source's Silver responsibility.
Silver keeps source values otherwise intact; no codes are invented to
support a lookup technique.

**5. Indicator grain.** The natural key of `spi_dim_indicator` is
`(indicator_category, domain)`. IPC keeps all 14 ECOICOP groups
(`indicator_key` 1–14), not only the general index. IPI continues from
key 15. Keys are drawn from a single sequence across all sources.

### Rationale

- **Replace rejected.** It truncates the whole shared table: running
  any one source's Gold dataflow would erase all other sources.
- **Append alone rejected.** Not idempotent. Every rerun duplicates the
  source's rows, and the Warehouse will not stop it.
- **MERGE rejected.** Not available as a Dataflow destination mode, and
  unnecessary: each run reloads the source's full history, which also
  picks up revisions INE publishes to previous months.
- **Left outer join for lookups.** An unmatched value surfaces as a null
  key that validation detects. An inner join would drop the row
  silently. This caught a real defect: the hand-typed dimension row for
  ECOICOP group 04 contained a double space and failed to match the
  Silver value. INE's own label was correct.
- **Keeping all ECOICOP groups.** The category breakdown is the main
  analytical value of IPC (what drives inflation). The cost is modest:
  14 dimension rows instead of 1, and no schema change.

### Alternatives considered

**Keep only `Índice general` for IPC.** Simpler grain, consistent with
the single-series sources. Rejected: removes the most useful IPC
analysis.

**Derive keys from source codes** (the `13` in `13 Madrid, Comunidad
de`). Rejected: some labels carry no code (`Índice general`,
`Nacional`), it couples fact keys to one source's coding scheme, and
failures are silent.

### Consequences

- **Deferred to Sprint 7.** The `DELETE … WHERE source_key` step and
  Dataflow logging both require a pipeline around the dataflow. They
  will be implemented as Script activities in `spi_pl_gold` and
  `spi_pl_silver` (S7A-2, S7A-3). Until then, the DELETE is run
  manually before each Gold refresh.
- **Single owner of `spi_dim_indicator`.** Phase 4 §5 specifies
  `upsert_indicator_dim()` inside the Gold notebook. That would create a
  second writer for the dimension. Indicator rows for Energy,
  Construction and Tax are added to `spi_df_gold_dimensions` instead;
  the notebook only looks keys up. Revisit in Sprint 6.
- Hand-typed dimension values are a defect surface of their own. Any
  value that serves as a join key must be copied from the source data,
  not retyped.
- `spi_dim_calendar.is_current_year` is computed at refresh time and is
  only correct after the dimension dataflow runs in the new year.
- Supersedes Phase 4 §6.3 (Append without rerun handling) and Phase 4 §5
  `upsert_indicator_dim()`.

### Validation — 2026-09-28

| Source | Fact rows | Silver rows | Null keys | Duplicate composite keys |
|---|---|---|---|---|
| IPC (1) | 12,390 | 12,390 | 0 | 0 |
| IPI (2) | 8,379 | 8,379 | 0 | 0 |

IPC: 3 regions × 14 ECOICOP groups × 295 months (2002-01 to 2026-07).

### Addendum — 2026-10-04: indicator ownership resolved

The Sprint 6 revisit in the Consequences is closed by ADR-014.
`spi_df_gold_dimensions` remains the single owner of
`spi_dim_indicator`. `dbo.spi_sp_gold_load` only resolves keys by
`LEFT JOIN`; it never writes to the dimension.

Decision unchanged.

### Addendum — 2026-10-06: domain rule and keys 22–29

**Rule for all five sources.** `spi_dim_indicator.domain` equals
`spi_dim_source.source_domain` of the indicator's source. IPC and IPI
already follow it (`Consumer Prices`, `Industrial Production`). One
vocabulary serves both dimensions, and `domain` stays part of the
natural key `(indicator_category, domain)` (Decision 5).

**Keys 22–29 added** to `spi_df_gold_dimensions`, continuing the single
sequence. `indicator_category` is copied from the constants in the
Silver notebooks, not retyped.

| Keys | Source | `domain` | `indicator_category` | `unit_of_measure` |
|---|---|---|---|---|
| 22 | Energy | `Energy` | `Demanda eléctrica` (ADR-015, 2026-10-06 addendum) | `MWh` |
| 23–24 | Construction | `Construction` | the two table categories (ADR-016) | `Thousand EUR` |
| 25–29 | Tax | `Tax Revenue` | four net taxes and `Resto Ingresos netos` (ADR-017) | `Thousand EUR` |

`indicator_name` follows `<source> - <indicator_category>`; frequency
`Monthly`.

**Correction to Decision 2.** `spi_dim_source` is not defined in
`spi_df_gold_dimensions`. It is seeded by the `INSERT` statements in
`03-src/warehouse/spi_gold_ddl.sql`. The dataflow loads
`spi_dim_region`, `spi_dim_calendar` and `spi_dim_indicator` only.
`spi_dim_region` is seeded twice (the DDL `INSERT` and the dataflow,
Replace); the dataflow is the owner and every refresh overwrites the
table, so the DDL `INSERT` is the initial seed only and region rows are
changed in the dataflow.

### Addendum — 2026-10-15: calendar starts in 1975

**Finding.** In the `spi_pl_gold` success run `cbec05e6-…`, 2,100 IPI
fact rows have a `calendar_key` with no row in `spi_dim_calendar`:
1975-01 to 1999-12, 7 series × 300 months. The calendar starts at
2000-01 (Decision 2), and IPI history starts in 1975.

**Why it loaded without error.** The IPC and IPI Gold dataflows compute
`calendar_key` as `year * 100 + month` (Decision 3) instead of looking
it up, so a period outside the calendar loads with a valid-looking key
and no matching row. The 2026-09-28 validation checked null keys, and a
computed key is never null. `dbo.spi_sp_gold_load` looks the key up and
throws on a miss, so Energy, Construction and Tax cannot load this way.

**Decision.** Extend the calendar: `StartYear = 1975` in
`spi_df_gold_dimensions`. The calendar runs from 1975-01 to December of
the current year.

**Correction to Decision 2.** Read "1975-01 to December of the current
year" for "2000-01 to December of the current year".

**Consequences.**

- 300 calendar rows added. Existing keys do not change: `calendar_key`
  is `year * 100 + month`, so extending the range renumbers nothing
  (Decision 2).
- No fact reload is needed. The 2,100 rows already carry the right
  keys; they match once the dimension dataflow is refreshed.
- The computed key in the IPC and IPI Gold dataflows is unchanged. A
  period outside the calendar still loads without error. Detection
  moves to validation: an orphan-calendar-key check (fact rows with no
  matching calendar row) is added to the master-run validation checks.

**Verified 2026-10-15**, after refreshing `spi_df_gold_dimensions`:
`spi_dim_calendar` runs from 197501 to 202612, 624 rows (52 years ×
12). 0 fact rows without a calendar row, for all five sources.

## ADR-011 — Single workspace: no separate PROD environment

**Date:** 2026-09-29
**Status:** Accepted

### Context

Phase 2 §10 and Phase 4 §2.3.2 and §12 specify two workspaces:
`spi-spain-indicators-dev` (last 24 periods, active development) and
`spi-spain-indicators-prod` (full history, portfolio surface), with
artifacts promoted through a Fabric Deployment Pipeline and deployment
rules per environment.

The v1.1 replan (`phase5_dev_plan.md` §2.1) leaves ~84 h for an
estimated 92–132 h of remaining work before the trial expires
(~2026-10-20). Two further facts emerged during Sprint 4:

- Every Dataflow Gen2 hardcodes the DEV `workspaceId` and
  `lakehouseId` in its M code. Promotion would require confirming that
  deployment rules can rebind them, or editing each dataflow in PROD.
- The dataflows already load full history (IPC 2002–2026). The
  `data_scope = last_24_periods` parameter that justified a lighter DEV
  environment was never needed and is not implemented.

### Decision

Keep a single workspace, `spi-spain-indicators-dev`. At the end of
development it is reassigned to a paid F capacity in North Europe,
loaded with full history, and paused by default. No PROD workspace, no
Deployment Pipeline, no deployment rules.

The workspace keeps its current name. Renaming it would change the
names referenced in pipeline JSON and documentation for no functional
gain.

### Rationale

- **Saves ~8–10 h** (S8-1 to S8-4 of the v1.0 plan) inside a window
  that no longer has buffer.
- **Removes a risk instead of managing it.** Rebinding hardcoded
  workspace and lakehouse IDs across environments is unverified; not
  promoting means it never has to work.
- **Portfolio value is unchanged.** A reviewer sees one working
  environment with full history. The environment split demonstrated a
  practice, but not a capability the portfolio depends on.

### Alternatives considered

**Keep DEV→PROD as specified.** Demonstrates Deployment Pipelines, a
real enterprise practice. Rejected for the time cost and the unverified
ID-rebinding risk, both concentrated in the final week before expiry.

**Create PROD manually by rebuilding the items.** Rejected: duplicated
effort with no promotion mechanism to show.

### Consequences

- **Supersedes** Phase 2 §10, Phase 4 §2.3.2 and Phase 4 §12, and the
  `environment` and `data_scope` pipeline parameters of Phase 4 §7.6.
- The `-dev` suffix on the workspace name no longer implies a PROD
  counterpart. The README should say so.
- Deployment Pipelines are not demonstrated. In a client engagement
  they would be the default; this ADR is the answer when asked why.
- The capacity move (S8-1, S8-2) must complete before trial expiry.
  See the checkpoints in `phase5_dev_plan.md` §2.1.

### Addendum — 2026-10-16: rebuild, not reassignment

The single-workspace decision stands. The paid capacity is in Sweden
Central (ADR-019), and a workspace cannot move across regions, so the
workspace is rebuilt from the repository after the trial instead of
being reassigned. The capacity move no longer has to complete before
trial expiry. See ADR-019.

### Addendum — 2026-12-29: superseded by ADR-021

Both reasons for this decision have expired: there is no trial deadline,
and the ID-rebinding problem has a documented answer to test. SPI now has
Dev, Test and Prod workspaces. See ADR-021.

## ADR-012 — Bronze notebooks on the Fabric Python runtime

**Date:** 2026-09-30
**Status:** Accepted

### Context

Fabric notebooks run on one of two runtimes. **PySpark** starts a Spark
session. **Python** runs a single-node container with pandas and no
Spark.

ADR-007 and Phase 2 specify the three Bronze notebooks as
"Notebook (Python)". `phase5_dev_plan.md` §3 (Sprint 5) describes them
as "PySpark in place of pandas". The two documents disagree.

The Bronze inputs are small: one REST API, four legacy XLS files, and
one XLSX. The local validation scripts (ADR-001) are pandas. A Spark
session takes the full FTL4 allocation (4 CU) for its whole lifetime
(ADR-007 addendum, 2026-08-26).

### Decision

The three Bronze notebooks (`spi_nb_bronze_energy`,
`spi_nb_bronze_construction`, `spi_nb_bronze_tax`) run on the **Python**
runtime. They use pandas, and they write Delta tables with the
`deltalake` library. The runtime for the Silver and Gold notebooks is
decided in Sprint 6.

### Rationale

- **Right-sized compute.** Spark is for distributed workloads. These
  inputs fit in memory by orders of magnitude.
- **No contention for the Spark ceiling.** The Bronze chain does not
  hold the 4 CU that a Spark session takes.
- **A near 1:1 port.** The only runtime change is the write: Parquet
  becomes Delta. The ADR-001 reconciliation becomes pandas against
  pandas, which is stricter than planned.
- **Consistent with ADR-007**, which already specified Python.

### Alternatives considered

**PySpark, as in the dev plan.** Rejected. It requires rewriting proven
pandas logic in a second API, and it pays the full session cost for no
benefit at this volume.

### Consequences

- Supersedes the "PySpark in place of pandas" wording in
  `phase5_dev_plan.md` §3 (Sprint 5).
- The High Concurrency question (whether notebooks share one Spark
  session) no longer applies to Bronze.
- **Unverified until the first run of `spi_nb_bronze_energy`:** the
  Delta write path from the Python runtime, and its CU consumption.
  Record both as an addendum.
- The availability of `xlrd` and `openpyxl` in the Python runtime is
  verified per notebook, at its first run.

### Addendum — 2026-10-01: verified at first run

The two points the Consequences left unverified until the first run of
`spi_nb_bronze_energy` are now resolved.

**Delta write path.** Delta write from the Python runtime works, but
not through the mounted path `/lakehouse/default/Tables/...`, which
fails because the mount does not support the rename a Delta commit
needs. It works through the OneLake `abfss://` URL with a bearer token
(see `lessons-learned.md`, Python notebooks).

**CU consumption.** Measured in the Capacity Metrics app (14-day item
view): `spi_nb_bronze_energy` consumed 1,410 CU-s over 996 s of
runtime, aggregated across all runs on 2026-09-30. That is ≈1.4 CU/s,
against 4.0 CU/s for a Spark session (ADR-007 addendum, 2026-08-26).
The figure includes interactive development runs and the forced-failure
run; per-run attribution was not isolated. The rate (CU per second of
runtime), not the total, is the comparable figure. Rationale confirmed.

**Libraries.** The REE notebook needed no extra libraries. `xlrd` and
`openpyxl` are still to be verified with the Construction and Tax
notebooks.

Decision unchanged.

### Addendum — 2026-10-01: xlrd

`xlrd` is not included in the Fabric Python runtime (`ModuleNotFoundError`).
It is installed with an inline `%pip install xlrd==2.0.1` in the first code
cell of `spi_nb_bronze_construction`. This works in both interactive and
pipeline runs (verified with `spi_pl_bronze_construction`). No Fabric
Environment is needed. `openpyxl` is still to be verified with the Tax
notebook.

CU measured in the Capacity Metrics app: `spi_nb_bronze_construction`
consumed 525 CU-s over 382 s of runtime (14-day item view, including the
failed first run and interactive runs). That is ≈1.4 CU/s, the same rate
as `spi_nb_bronze_energy`.

### Addendum — 2026-10-03: openpyxl

`openpyxl` is included in the Fabric Python runtime. `spi_nb_bronze_tax`
imported it at its first run with no `%pip install`.

All library checks listed in the Consequences are now closed: the REE
notebook needed no extra libraries, `xlrd` needs an inline `%pip`
(2026-10-01 addendum), and `openpyxl` needs nothing.

CU measured in the Capacity Metrics app: `spi_nb_bronze_tax` consumed 366 CU-s
over 202 s of runtime (14-day item view). That is ≈1.8 CU/s, higher than
Energy and Construction (≈1.4 CU/s). Cause not identified.

Decision unchanged.

### Addendum — 2026-10-04: Silver runtime

The Decision left the runtime for Silver and Gold to Sprint 6. This
closes it for Silver.

The three Silver notebooks (Energy, Construction, Tax) run on the
**Python** runtime, for the same reasons as Bronze: the inputs are the
Bronze tables, small by orders of magnitude, and a Spark session would
hold 4 CU for no benefit.

Gold has no notebook. It is covered by ADR-014.

Decision unchanged.

## ADR-013 — Construction Bronze stores the raw XLS grid

**Date:** 2026-10-01
**Status:** Accepted

### Context

Phase 3 defines `spi_bronze_construction_raw` in long format: one row
per value, with `region_name`, `period_raw`, `indicator_category` and
`indicator_value_raw` already derived. That design puts the parsing of
the XLS layout (header rows, region blocks, period labels) inside the
Bronze notebook.

The local validation script `cons_bronze_load.py` (Sprint 2, ADR-001)
does not do this. It stores each sheet as received: every cell as a
string, in positional columns `col_01` … `col_NN`, plus lineage columns.

Inspection of the four source files shows that the layout is not
uniform:

| File | Rows | Columns | Grid offset |
|---|---|---|---|
| `01401400.XLS` | 243 | 12 | none |
| `01401600.XLS` | 244 | 14 | shifted one row down and one column right |
| `01402600.XLS` | 243 | 12 | none |
| `01402800.XLS` | 243 | 13 | none |

No file has merged cells (`merged_cells` is empty in all four).

### Decision

Bronze follows the local script. `spi_bronze_construction_raw` holds
the raw grid of all four files, appended into one table. Missing
positional columns are null. Parsing the layout into long format moves
to the Silver notebook (Sprint 6).

### Rationale

- **Bronze is data as received.** A layout parser is business logic.
  If MITMA changes the layout, a raw Bronze keeps loading, and only
  Silver needs fixing. The raw data is never lost.
- **The offset file proves the point.** `01401600.XLS` differs from the
  other three. Handling that is a transformation rule, and it belongs
  with the other transformation rules in Silver.
- **Consistent with ADR-001.** The local script is the Bronze
  implementation; its output is the reconciliation baseline.

### Alternatives considered

**Long format in Bronze, as in Phase 3.** Rejected. It mixes parsing
logic into ingestion, and a layout change would stop Bronze loading
entirely.

### Consequences

- Supersedes the Bronze column list of Phase 3 (Source 4) and the
  `parse_xls_sheet()` / `derive_metadata()` scope of Phase 4 §5.3.
- Sprint 6 Silver takes on the layout parsing: header rows, region
  blocks, period labels, the per-file offset, and subtotal rows.
- Phase 3's assumption of merged cells does not hold for the current
  files. No forward-fill is needed.

### Validation — 2026-10-01

| File | Rows (Fabric) | Rows (Sprint 2 baseline) | Columns |
|---|---|---|---|
| `01401400.XLS` | 247 | 243 | 12 |
| `01401600.XLS` | 248 | 244 | 14 |
| `01402600.XLS` | 247 | 243 | 12 |
| `01402800.XLS` | 247 | 243 | 13 |
| **Total** | **989** | **973** | |

Each file has exactly 4 more rows than the baseline, because MITMA has
published new data since Sprint 2. Column counts match. Missing positional
columns are real nulls, not the text `"nan"`, verified with `COUNT(col_13)`
and `COUNT(col_14)` per file. Pipeline log row: `success`, 989.

The year label is sparse, so Silver still needs a forward-fill for it. This
is unrelated to merged cells.

### Addendum — 2026-10-03: same approach for Tax

Phase 3 (Source 5) and Phase 4 §5.4 specify `spi_bronze_tax_raw` with
column names taken from the sheet's header row. The local validation
script `tax_bronze_load.py` does not do this: like Construction, it
stores positional columns `col_01` … `col_76`, and the header row is
kept as the first data row.

**Decision.** Tax follows the local script, as Construction does.

**Rationale.**

- **The header names are not valid column names as they are.** They
  contain spaces, dots, parentheses and accents (`D.E. Andalucía`,
  `Servicios Centrales (Participación CC.AA.)`). Delta tables without
  column mapping reject spaces and parentheses in column names. Using
  them would mean renaming them in Bronze, which is a transformation.
- **Nothing is lost.** The header row is stored as received, as the
  first row. Silver reads the column meanings from it.
- **One Bronze pattern for both spreadsheet sources.** Both store raw
  positional string columns plus lineage. Layout logic lives in Silver.

**Inspection of the source (local copy, 2026-10-03).**

| Item | Value |
|---|---|
| Workbook | 6 sheets, ~10.6 MB (Phase 3 estimated ~6 MB) |
| Sheet in scope | `datos_delegaciones` |
| Columns | 76: `Ejercicio`, `Mes`, `Concepto`, `Total`, then 72 offices |
| Data rows | 10,485 = 45 concepts × 233 months (2007-01 to 2026-05) |
| Trailing empty rows | 1,127 (the sheet's used range is larger than the data) |
| Total rows read | 11,613 (header + data + empty) |

**Consequences.**

- Supersedes "Column names from the sheet header row" in Phase 3
  (Source 5) and the `to_dataframe()` description in Phase 4 §5.4.
- Silver Tax takes on: promoting the header row, dropping the trailing
  empty rows, selecting the `Total`, `D.E. Madrid` and `D.E. Cataluña`
  columns, and the unpivot.
- Reconciliation rule for future loads: data rows = 45 × number of
  months. It stays valid as AEAT publishes new months.

### Validation — 2026-10-03 (Tax)

Fabric loaded 11,613 rows and 78 columns (76 positional plus 2 lineage)
into `spi_bronze_tax_raw`. A structural query returned:

| Item | Fabric (2026-10-03) | Local copy (2026-10-03 addendum) |
|---|---|---|
| Header rows | 1 | 1 |
| Months | 236 (2007-01 to 2026-08) | 233 (2007-01 to 2026-05) |
| Concepts | 45 | 45 |
| Data rows | 10,620 = 236 × 45 | 10,485 = 233 × 45 |
| Empty rows | 992 | 1,127 |
| **Total rows** | **11,613** | **11,613** |

AEAT has published three more months since the local copy. New months
fill the sheet's trailing empty rows, so the total row count stays the
same. The valid check for Tax is data rows = 45 × months, not the
total. Pipeline log row: `success`, 11613.

### Addendum — 2026-10-03: Schema changes

The Rationale above states that if MITMA changes the layout, "a raw
Bronze keeps loading". This needs refining. Two kinds of layout change
behave differently:

- **Same number of columns** (rows shifted, columns reordered, labels
  changed). Bronze absorbs it: every cell is a string in a positional
  column, so the write succeeds. Silver must catch it, because the
  positions no longer mean what Silver expects.
- **Different number of columns.** `write_deltalake(mode="overwrite")`
  fails. Overwrite refuses a schema change unless
  `schema_mode="overwrite"` is set, and the Bronze notebooks do not set
  it. This is the expected behaviour of the `deltalake` library; it has
  not yet been tested here.

This is intended. The load fails loudly instead of landing a different
shape. `schema_mode="overwrite"` is deliberately not set.

For Construction, the table width is that of the widest of the four
files (currently 14, from `01401600.XLS`). A change in a narrower file's
column count only changes how many columns are null; it does not change
the table schema and does not fail the load.

### Addendum — 2026-10-06: corrections from the Silver inspection

Inspecting the four files for Silver (ADR-016) found two facts in this
record wrong, and one missing.

- **Merged cells exist.** The Context states that `merged_cells` is
  empty in all four files. It is empty only because xlrd fills it when
  the workbook is opened with `formatting_info=True`; the inspection
  used the default. With that flag, every file has merged cells: the
  title rows, the year column of the annual and variation rows, and the
  year cell of each monthly block (one merge across the 12 month rows).
- **The year needs a forward-fill.** The Consequences bullet "No
  forward-fill is needed" is superseded. The year appears only on the
  first month row of each year block, because that cell is merged
  across the block. The 2026-10-01 validation already noted the sparse
  year; it is a direct consequence of the merges, not unrelated to them.
- **Four files, two tables.** The files are not one file per region.
  They are two tables, each split into a main file and a continuation
  file that holds further region columns for the same rows:

  | Table | Contracting body | Main | Continuation |
  |---|---|---|---|
  | 8 | Estado y Seguridad Social | `01401400.XLS` | `01401600.XLS` |
  | 9 | Entes Territoriales | `01402600.XLS` | `01402800.XLS` |

The Decision is unchanged. Layout parsing is specified in ADR-016.

### Addendum — 2026-11-30: MITMA source URL move

**Context.** MITMA moved the four files to a new host. The old base URL
returns 503, so `spi_nb_bronze_construction` failed at
`raise_for_status()`. New pattern:
`https://cdn.transportes.gob.es/estadistica/BoletinOnline/<id>.xls`,
with the extension in lowercase.

**Decision.** `file_id` stays as it is (`01401400.XLS`, …). The new
base goes in `URL_BASE`, and the download URL lowercases the ID:
`f"{URL_BASE}{file_id.lower()}"`. The same change is made in the local
loader `cons_bronze_load.py`.

**Rationale.**

- `file_id` is the dataset's identity; the URL spelling is a detail of
  the host. Keeping them apart limits the change to where the URL is
  built.
- `_source_file` keeps its values. Silver's `split_files` rejects
  unknown names, so renaming the IDs would have required a coordinated
  change to Silver.
- The filenames recorded in this ADR, ADR-016 and `lessons-learned.md`
  stay valid.

**Alternative considered.** Rename `file_id` to `.xls` in Bronze, the
loader and Silver together. Rejected: wider change, rewrites the stored
`_source_file` values, and leaves this log's filenames out of date.

**Verified.** The layout is unchanged (`lessons-learned.md`,
Construction). Local test against the new host: 985 Bronze rows,
`_source_file` unchanged, Silver guards passed, 1,350 rows to 2026-09.
In Fabric: `spi_pl_master` validation of 2026-11-30 (ADR-018).

## ADR-014 — Gold load for Energy, Construction and Tax as a T-SQL stored procedure

**Date:** 2026-10-04
**Status:** Accepted

### Context

Phase 4 §5 and `phase5_dev_plan.md` §3 (Sprint 6) specify a Gold
notebook, `spi_nb_gold_load`, that loads `spi_fact_indicators` from the
Silver tables of Energy, Construction and Tax.

The Silver tables live in `spi_lakehouse`. The fact and dimension tables
live in `spi_warehouse`. The load moves data from a Lakehouse into a
Warehouse. A notebook writes to the Warehouse through a connector (see
Alternatives). The Warehouse can read Lakehouse tables directly in
T-SQL, by cross-database query.

ADR-010 sets the Gold load pattern for the Dataflow sources:
delete-by-source, then append, with keys resolved by lookup. The same
rules apply to the three notebook sources.

### Decision

A stored procedure, `dbo.spi_sp_gold_load` in `spi_warehouse`, replaces
the notebook `spi_nb_gold_load`. It runs one transaction:

1. `DELETE FROM dbo.spi_fact_indicators WHERE source_key IN (3, 4, 5)`.
2. `INSERT … SELECT` from the three Silver tables in `spi_lakehouse`, by
   cross-database query.

Fact keys are resolved by `LEFT JOIN` to the dimensions (ADR-010 §3).
The procedure is versioned as `03-src/warehouse/spi_sp_gold_load.sql`.

### Rationale

- **Native engine for the move.** Lakehouse → Warehouse is a query
  inside the Warehouse engine. No connector, no staging.
- **Atomic delete and insert.** Both run in one transaction. If the
  INSERT fails, the DELETE rolls back and the previous rows stay. This
  is stronger than the Dataflow pattern of ADR-010, where the DELETE and
  the append are separate steps.
- **No Spark session.** Nothing holds the 4 CU a Spark session takes
  (ADR-007).
- **Lookups are JOINs.** Key resolution is plain set-based SQL against
  the dimensions.
- **No data through a notebook.** Rows never leave the SQL engine.

### Alternatives considered

**PySpark notebook with `synapsesql()`.** The Spark connector writes to
the Warehouse through staging and `COPY INTO`. Rejected: it cannot run
the DELETE, and it pays 4 CU/s for a Spark session.

**Python notebook with `connect_to_artifact()`.** Rejected: unverified
on this runtime, and it would insert rows one by one through ODBC.

### Consequences

- Supersedes the Gold notebook in Phase 4 §5 and in
  `phase5_dev_plan.md` §3 (Sprint 6) and S7A-3. Where those name the
  Gold notebook, read `dbo.spi_sp_gold_load`.
- Called from `spi_pl_gold` by a Script or Stored procedure activity.
  Logged per ADR-009.
- Ownership of `spi_dim_indicator` is unchanged (ADR-010). Indicator
  rows for Energy, Construction and Tax are added in
  `spi_df_gold_dimensions`. The procedure only looks keys up.
- **Unverified until the first run:**
  - (a) Cross-database query from `spi_warehouse` to `spi_lakehouse`.
  - (b) SQL analytics endpoint lag after Silver writes. The procedure
    reads Silver through the endpoint, which may not yet see the latest
    Delta commit. Mitigation: call the Refresh SQL endpoint metadata
    REST API after Silver, before the procedure.

  Record both as an addendum.

### Addendum — 2026-10-06: unverified point (a) verified

`spi_warehouse` reads the Silver tables in `spi_lakehouse` by three-part
name (`spi_lakehouse.dbo.<table>`). Evidence:

- A `UNION` over the three Silver tables returned the 8 indicator
  categories.
- A `LEFT JOIN` of that result to `spi_dim_indicator` returned 0
  unmatched rows.

Point (b), SQL analytics endpoint lag after Silver writes, stays open.

### Validation — 2026-10-07

`dbo.spi_sp_gold_load`, run from the `spi_warehouse` query editor.

| Run | Result | `rows_deleted` | `rows_inserted` | Fact rows, keys 3 / 4 / 5 | Fact rows, keys 1 / 2 |
|---|---|---|---|---|---|
| Baseline (before creating the procedure) | — | — | — | 0 / 0 / 0 | 12,390 / 8,379 |
| EXEC 1 | Succeeded | 0 | 5,335 | 457 / 1,338 / 3,540 | 12,390 / 8,379 |
| EXEC 2 | Succeeded | 5,335 | 5,335 | 457 / 1,338 / 3,540 | 12,390 / 8,379 |
| Failure (indicator_key 22 suffixed `_x`) | Msg 50001 | — | — | Unchanged | Unchanged |
| Final EXEC (after undo) | Succeeded | Not recorded | Not recorded | Not recorded | Not recorded |

Checks after EXEC 1:

- Fact rows per source (keys 3, 4, 5) equal the Silver row counts.
- IPC and IPI row counts (keys 1, 2) unchanged.
- No duplicate `(indicator_key, region_key, calendar_key, source_key)`
  across the fact.
- Spot check, one row per source, read back from the fact through the
  dimensions: fact value equals the Silver value at 4 decimals.

EXEC 2 deleted and re-inserted the same 5,335 rows with all counts
unchanged: the load is idempotent.

The failure was forced by appending `_x` to `indicator_category` of
`indicator_key` 22 (Energy). The null-key check (2a) threw 50001 with 457
null `indicator_key` (every Energy row) and no other null keys. The THROW
comes before the transaction, and the fact was unchanged. The change was
undone by refreshing `spi_df_gold_dimensions`, the owner of the dimension
(ADR-010), and the final EXEC succeeded.

**Not exercised:** ROLLBACK after an error inside the transaction (after
the DELETE, before the COMMIT). The atomicity in the Rationale relies on
documented Fabric Warehouse transaction behaviour, not on a test.

Point (b), SQL analytics endpoint lag after Silver writes, stays open
for Sprint 7 (`spi_pl_gold`).

### Addendum — 2026-10-15: point (b) closed

**Mitigation built.** `spi_nb_gold_refresh_sql_endpoint` (Python
runtime, ADR-012) calls the Fabric REST API
`POST /v1/workspaces/{workspaceId}/sqlEndpoints/{sqlEndpointId}/refreshMetadata`
for the three Silver tables the procedure reads, waits for the
long-running operation, and raises if any table reports `Failure` or is
missing from the result. The workspace and SQL endpoint IDs are resolved
at runtime. `NotRun` is not a failure. In `spi_pl_gold` it runs after
the IPC and IPI steps and before `scr_gold_load` (ADR-018, addendum
2026-10-15).

**First run, 2026-10-15 15:49 UTC.** All three Silver tables returned
`NotRun`, with last successful syncs on 2026-10-14 between 17:56:23Z
and 18:01:33Z, right after the Silver writes. `NotRun` therefore means
the table was already in sync: the endpoint had caught up on its own
before the refresh was called. The table names came back without the
`dbo.` prefix (`spi_lakehouse` has no schemas).

**Point (b) closed.** The endpoint is refreshed before every procedure
run, and a failed refresh marks the three Gold log rows `failed`, which
fails the Gold gate (ADR-018, addendum 2026-10-15). The procedure's
empty-source check (step 2d) stays as a second guard.

## ADR-015 — Silver period completeness and source anomalies

**Date:** 2026-10-04
**Status:** Accepted

### Context

Building the Silver notebooks raised three questions about what Silver
and Gold publish.

- **Partial periods.** The REE API returns the current month as a
  running total, not a complete month. The other four publishers (INE
  for IPC and IPI, MITMA, AEAT) release complete months with a lag.
- **Uneven period coverage.** Sources and regions do not all end at the
  same month. Construction is the source where a gap between regions
  can appear.
- **A break in the source data.** Madrid energy demand drops about 25×
  from 2026-02: about 2.9M MWh in January 2026, about 107k MWh in the
  months after. The break is in the REE source, not in SPI code. Its
  cause is unknown.

### Decision

**1. Silver publishes complete periods only.** The rule applies to all
sources. It is implemented in Energy only: Silver drops every period
greater than or equal to the month of `_ingestion_timestamp`. The other
four sources need no code for it.

**2. No period alignment across regions in Gold.** Gold keeps every
valid period. A validation query reports the maximum period per source ×
region. Alignment at report level, if needed, is a DAX measure
(ADR-002).

**3. Source anomalies are kept as received.** Silver does not exclude or
rescale the Madrid series. The report carries a note on the Madrid
energy series from February 2026.

### Rationale

- **A partial month is not a value.** A running total compared with
  complete months reads as a fall in demand. Dropping it is safer than
  publishing it with a caveat.
- **YAGNI for the other sources.** Their publishers release complete
  months only. Code for a case that does not occur is untested code.
- **Gold holds facts, not presentation choices.** Trimming Gold to a
  common period discards valid data to solve a display question. DAX
  can solve it without loss (ADR-002).
- **Silver does not correct the source.** The Madrid break is in REE's
  data. Excluding or rescaling it would invent values SPI cannot
  justify. A note keeps the data honest and the reader informed.

### Alternatives considered

**Keep the partial month with an `is_partial` flag.** Rejected: every
consumer would have to filter on it, and one that forgets shows a false
drop.

**Trim Gold to the common maximum period.** Rejected: it drops valid
periods from every source because of one lagging region.

**Exclude Madrid from 2026-02 in Silver.** Rejected: it hides a real
source value and leaves a hole in the series.

**Rescale Madrid.** Rejected: the cause is unknown, so any factor is a
guess.

### Consequences

- The Energy cutoff is correct only because `_ingestion_timestamp` is
  the time of the REE API call.
- If a publisher other than REE starts releasing partial months, the
  rule needs code for that source.
- Gold validation gains a max-period query per source × region. A gap
  is reported, not fixed.
- The report (Sprint 7) needs a note on the Madrid energy series from
  February 2026.
- See `lessons-learned.md`, Source data, Energy (REE).

### Addendum — 2026-10-04: Energy national scope

**Context.** The Energy "Nacional" series is requested with
`geo_limit = peninsular` (`geo_ids` 8741, Phase 3 Source 3). It
excludes Baleares, Canarias, Ceuta and Melilla.

**Decision.** Silver maps it to the canonical region `Nacional`, the
value copied from `spi_dim_region` (ADR-010 §4). The gap is documented,
not corrected. This is the same pattern as Decision 3: source data as
received.

**Alternatives considered.**

- **Request national data from the API.** Rejected: tested by the
  author, not available for `Demanda real`.
- **Add a `Peninsular` row to `spi_dim_region`.** Rejected: Energy would
  disappear from every `Nacional` view.

**Consequences.**

- The report carries a note, "Energy national = peninsular system",
  next to the Madrid note (Sprint 7).
- Cross-source comparisons at national level are approximate for
  Energy.

### Addendum — 2026-10-06: Energy indicator category

Phase 3 (Source 3) names the Energy indicator `Demanda real`. Energy
Silver writes `indicator_category = 'Demanda eléctrica'` (constant
`INDICATOR_CATEGORY` in `spi_nb_silver_energy`). The `spi_dim_indicator`
row copies that value, not the Phase 3 name (ADR-010). Where Phase 3
says `Demanda real` as the category, read `Demanda eléctrica`.

The REE series requested is unchanged. The 2026-10-04 addendum's
reference to `Demanda real` names the REE series, not the category.

## ADR-016 — Construction Silver: layout parsing and vocabulary

**Date:** 2026-10-06
**Status:** Accepted

### Context

ADR-013 moved the parsing of the MITMA layout from Bronze to Silver.
`spi_bronze_construction_raw` holds the raw grid of four files as
positional string columns. Inspection of the grid for Silver found:

- **Two tables, each split in two files** (ADR-013, 2026-10-06
  addendum). Table 8 is Estado y Seguridad Social (`01401400.XLS` main,
  `01401600.XLS` continuation). Table 9 is Entes Territoriales
  (`01402600.XLS` main, `01402800.XLS` continuation). Main and
  continuation share rows and periods and split the region columns
  between them.
- **One layout after the offset.** With one column and one row removed
  from `01401600.XLS`, all four files have the same row structure:
  title rows, annual totals for the last five complete years, three
  variation rows (`V.anual(1)`, `V.acumulado(1)`, `V.interanual(1)`),
  then the monthly block, newest first, then a source line and
  footnotes.
- **No region names in the file.** The column header is an image. No
  cell names a region.
- **One series per file.** Every file is `TOTAL CONSTRUCCIÓN / MILES DE
  EUROS`. There is no Edificación / Obra civil split. The contracting
  body is the only other dimension, and it comes from the table.
- **`-` in value cells.** It marks months with no tenders.

### Decision

**1. Region mapping by position.** Verified by the author against the
MITMA header image on 2026-10-06. Positions are after the offset of
`01401600.XLS` is removed.

| File | Column | Region (`spi_dim_region`) |
|---|---|---|
| Main (`01401400`, `01402600`) | `col_03` (TOTAL) | `Nacional` |
| Main (`01401400`, `01402600`) | `col_12` | `Cataluña` |
| Continuation (`01401600`, `01402800`) | `col_06` | `Madrid` |

`col_06` of the continuation is raw `col_07` in `01401600.XLS` and raw
`col_06` in `01402800.XLS`. TOTAL includes the "NO REGIONAL" column, so
`Nacional` is the full national figure.

**2. `-` is 0, not null.** It means no tenders in the month, which is a
value. A blank or null cell in the monthly block is not expected and
raises.

**3. Monthly rows only.** Silver keeps the rows whose month column holds
one of the 12 month labels (`ene.` … `dic.`). Annual rows, variation
rows and footnotes have no month label and are excluded by the same
rule. The year is forward-filled within the kept rows.

**4. Indicator category built in Silver.** Silver writes
`indicator_category` as:

- `Total construcción - Estado y Seguridad Social` (table 8)
- `Total construcción - Entes Territoriales` (table 9)

This supersedes the concatenation in Gold of Phase 3 (Source 4) and
Phase 4 §5.6.

**5. Guards.** Silver raises, and writes nothing, when:

- **Totals identity.** Per table and (year, month), main `col_03` does
  not equal the sum of the 20 region columns across main and
  continuation, within 0.5. A period present in only one of the two
  files also raises.
- **Annual check.** For a year with an annual row, its 12 monthly values
  do not equal the annual row in a kept column, within 0.5. A year with
  an annual row and fewer than 12 months also raises.
- **Month sequence.** Within a file, the kept months do not run
  backwards one month at a time with no gap.

### Rationale

- **Position is the only key the file offers.** With no readable
  header, a mapping by position is the only option. The guards make it
  safe: a column moved by MITMA breaks the totals identity or the
  annual check, so a shift fails the run instead of loading the wrong
  region.
- **`-` is a real zero.** The totals identity holds with `-` as 0 on
  every monthly row of both tables. A null would read as missing data
  and change averages and counts in the report.
- **One rule for all four files.** Selecting by month label needs no
  row numbers, so it absorbs the `01401600.XLS` row offset and future
  months without per-file code.
- **The category is a Silver fact.** The contracting body is known only
  from which file a row came from. Silver has that context; Gold
  should receive a finished value it only looks up (ADR-014).
- **Two checks that the source supplies.** The file carries its own
  totals and annual sums. Checking against them costs a few lines and
  catches parsing errors that a row count cannot.

### Alternatives considered

**Map regions by header text.** Not possible: the header is an image.

**`-` as null.** Rejected. It contradicts the meaning of the mark and
breaks the totals identity.

**Select rows by row number.** Rejected. Row numbers move with every
new month and differ in `01401600.XLS`.

**Build the category in Gold, as in Phase 4 §5.6.** Rejected. Gold
would need to know which file a row came from, which Silver drops.

### Consequences

- `spi_df_gold_dimensions` needs two `spi_dim_indicator` rows with the
  categories of Decision 4, copied from Silver output, not retyped
  (ADR-010). The Gold procedure only looks them up (ADR-014).
- Silver output: 3 regions × 2 categories × the number of months.
- MITMA revises past months between releases. Silver overwrites, so
  each run carries the latest revision; a Gold comparison against an
  earlier load can differ on past months.
- The mapping holds only while MITMA keeps the column order. A
  reordering that keeps the sums intact (two regions swapped) passes
  the guards. It needs a fresh check against the header image.
- Bronze stores no row order. Silver depends on read order and guards
  it with the month-sequence check. A `_row_number` column in Bronze
  would remove the dependency.
- See `lessons-learned.md`, Source data, Construction (MITMA).

## ADR-017 — Tax Silver: additive concepts and regional scope

**Date:** 2026-10-06
**Status:** Accepted

### Context

`spi_bronze_tax_raw` holds the sheet `datos_delegaciones` as received
(ADR-013, 2026-10-03 addendum): a header row, one row per (Ejercicio,
Mes, Concepto), and one column per office. Inspection for Silver found:

- **45 concepts in a hierarchy.** Grand total, chapters (CAP.I, CAP.II,
  CAP.III), taxes, and sub-items, each as net, gross and refunds. Net
  equals gross minus refunds, and the grand total equals the sum of the
  three chapters, exactly. The chapters contain taxes that are not
  listed as concepts, so the listed taxes do not add up to their
  chapter.
- **`Total` is not the sum of the regions.** `Total` equals
  `Delegaciones` + `Servicios Centrales`, exactly, in every row.
  `Delegaciones` equals the 17 D.E. plus Ceuta and Melilla. `Servicios
  Centrales` belongs to no D.E.
- **Two side columns.** `Servicios Centrales (Participación CC.AA.)`
  and `(Participación CC.LL.)` are outside `Total`: adding them breaks
  the identity above.
- **Negative values.** Net values are negative in months where refunds
  exceed receipts.
- **Units.** Thousand EUR, stated in the summary sheets
  (`cuadro_conceptos`, `cuadro_delegaciones`, `gráfico_evolución`), not
  on `datos_delegaciones`.

### Decision

**1. Net concepts only, all additive.** Silver keeps five categories:

| `indicator_category` | Source |
|---|---|
| `IRPF Ingresos netos` | Concept row, label copied from the source |
| `IVA Ingresos netos` | Concept row, label copied from the source |
| `I.SOCIEDADES Ingresos netos` | Concept row, label copied from the source |
| `II.EE. Ingresos netos` | Concept row, label copied from the source |
| `Resto Ingresos netos` | Computed in Silver: `Total Ingresos netos` minus the four |

`Total Ingresos netos` itself is not stored. It is the SUM of the five
categories in DAX. Every Tax fact row is additive. This supersedes the
concept mapping of Phase 3 (Source 5).

**2. Regional scope.**

| Region (`spi_dim_region`) | Column |
|---|---|
| `Nacional` | `Total` (= `Delegaciones` + `Servicios Centrales`) |
| `Madrid` | `D.E. Madrid` |
| `Cataluña` | `D.E. Cataluña` |

Regional figures are what the regional delegation collects. Large
companies are collected centrally, in `Servicios Centrales`, and appear
only in `Nacional`. The workbook shows that `Servicios Centrales` sits
outside every D.E.; that it holds the large companies is the author's
reading of the source. The report carries a note (Sprint 7). The two
Participación columns are outside `Total` and are ignored.

**3. Values as received.** Negative values are genuine (refunds above
receipts) and are kept. No null, zero or negative filter. Units are
thousand EUR.

**4. Header by content.** Silver finds the header row as the one row
with `col_01 = 'Ejercicio'` and maps columns by label; zero or several
such rows raise. Bronze stores no row order (ADR-016, Consequences).

### Rationale

- **No double counting.** With all levels stored side by side, any SUM
  across categories counts the same euro two or three times. Five
  disjoint categories that add up to the total make every SUM correct.
- **Resto closes the total.** The four taxes are the ones a reader
  looks for. Resto carries everything else, including the unlisted
  taxes of CAP.I and CAP.II and all of CAP.III, so nothing is lost.
- **Nacional is the national figure.** `Total` is what AEAT publishes
  as the national total. `Delegaciones` alone would drop central
  collection from every national view.
- **Silver does not reassign the source.** `Servicios Centrales` is
  not part of D.E. Madrid in the source. Moving it would invent a
  regional figure AEAT does not publish.
- **Labels by content.** Header labels are stable text; positions move
  if AEAT adds an office.

### Alternatives considered

**All 45 concepts.** Rejected: mixes levels, and every SUM across
categories double counts.

**Total and the four taxes stored side by side.** Rejected: the fact
would hold a non-additive row; every measure would need to exclude it.

**Nacional = `Delegaciones`.** Rejected: drops central collection, so
the national figure would not match AEAT's.

**`Servicios Centrales` assigned to Madrid.** Rejected: not what the
source says, and it would inflate Madrid with national large-company
receipts.

### Consequences

- `spi_df_gold_dimensions` needs five `spi_dim_indicator` rows with the
  categories of Decision 1, copied from Silver output, not retyped
  (ADR-010).
- Silver output: 5 categories × 3 regions × the number of months.
- `Resto Ingresos netos` is the one category label built in SPI; the
  other four are source text.
- `Resto` can be negative, like any net value.
- The report (Sprint 7) needs two notes: regional figures exclude
  centrally collected large companies; units are thousand EUR.
- Silver guards: `Total` = `Delegaciones` + `Servicios Centrales` and
  `D.E. Cataluña` = its four provinces on every row; `Total Ingresos
  netos` = CAP.I + CAP.II + CAP.III net per period for the three kept
  columns.
- See `lessons-learned.md`, Source data, Tax (AEAT).

## ADR-018 — Layer orchestration: layer pipelines invoke the per-source pipelines

**Date:** 2026-10-13
**Status:** Accepted

### Context

ADR-007 specifies `spi_pl_bronze` as one pipeline holding the Bronze
activities directly: 2 Copy + 2 Script + 3 Notebook + the log gate.
`phase5_dev_plan.md` S7A-1 to S7A-3 describe the layer pipelines the
same way, as orchestrating notebooks and dataflows.

Sprints 4–6 built something else: one pipeline per source and layer,
each with its own Script-activity logging (ADR-009). Eight exist:
`spi_pl_bronze_<source>` for the five sources, and
`spi_pl_silver_<source>` for Energy, Construction and Tax. Each declares
a `run_id` parameter and logs with the `run_id` fallback expression
(ADR-009, 2026-08-28 amendment). All are validated standalone.

The layer pipelines have to be built on one of the two models.

### Decision

**1. Layer pipelines invoke the per-source pipelines.** `spi_pl_bronze`,
`spi_pl_silver` and `spi_pl_gold` each run one **Invoke pipeline
(Legacy)** activity per source, with **Wait on completion** on, chained
**On completion** (ADR-007), then the log gate.

**2. `spi_pl_master` invokes the three layer pipelines**, chained
**On success** (ADR-007).

**3. One `run_id` per master run.** Every layer pipeline declares a
`run_id` parameter and passes to each child:

    @{if(empty(pipeline().parameters.run_id),
         pipeline().RunId,
         pipeline().parameters.run_id)}

A child pipeline receives its own `RunId`, not the parent's
(`lessons-learned.md`, Data Pipelines), so the ID has to be passed
down explicitly. A master run therefore logs one `run_id`. A layer
pipeline run standalone logs its own.

**4. Legacy Invoke, not the current one.** The Legacy activity calls a
pipeline in the same workspace and needs no connection. The current
Invoke pipeline activity needs one, and an OAuth connection holds a
delegated user token that expires (`lessons-learned.md`,
Authentication and connections).

**5. Log gate per layer.** After the last Invoke, each layer pipeline
runs a Lookup on `spi_log_pipeline_execution` for the current `run_id`
and the layer. A Fail activity fails the run, with a message listing the
source names (`STRING_AGG`), if:

- any row has `status` `failed` or `running` (`running` is a defensive
  check, ADR-009, 2026-09-30 addendum); or
- fewer sources logged than expected.

Expected sources: 5 for `spi_pl_bronze`; 5 for `spi_pl_silver` (IPC
and IPI through their new per-source pipelines). `spi_pl_gold` is
decided when it is built (see Consequences).

### Rationale

- **Logging stays in one place per source.** Each per-source pipeline
  already logs its own outcome. The layer pipeline adds orchestration
  and the gate, nothing else.
- **Per-source pipelines stay useful.** They remain the unit of
  standalone runs, reruns and failure testing, as in the ADR-009
  validations.
- **No connection to expire.** The Legacy activity runs without one,
  so the orchestration has no dependency on a user token.
- **Gate value restated** in the ADR-007 addendum, 2026-10-13:
  completeness, and one failure message naming the failed sources.

### Alternatives considered

**Notebooks and dataflows called directly from the layer pipeline**
(the ADR-007 model). Rejected: every source's Script logging would be
duplicated in the layer pipeline, and the per-source pipelines would
become dead code.

**The current Invoke pipeline activity.** Rejected: it needs a
connection, and an OAuth connection expires.

### Consequences

- **Supersedes** the activity list in ADR-007 Consequences
  ("8 activities") and the descriptions of `phase5_dev_plan.md` S7A-1
  to S7A-3.
- Per-source pipelines stay runnable standalone.
- IPC and IPI Silver and Gold get per-source pipelines in this sprint,
  wrapping their dataflows. The deferred `DELETE … WHERE source_key`
  step and dataflow logging (ADR-010) go there.
- **Decided when `spi_pl_gold` is built:** Gold logging granularity
  (the procedure loads three sources in one call) and whether the
  dimension dataflow is refreshed. The gate's expected source count
  for Gold follows from the first.
- **Known gap.** `error_message` is `VARCHAR(4000)`, and no existing
  Script activity truncates it. An error longer than that could make
  the log INSERT fail. New Script activities use `LEFT(..., 4000)`.
- **Unverified until the first run:** a failed child pipeline fails
  the Legacy Invoke activity when Wait on completion is on. Record
  as an addendum.

### Validation — 2026-10-13: spi_pl_bronze

`spi_pl_bronze`, run standalone, four runs in order.

| Run | Run ID | Child activities | `inv_bronze_energy` | Gate Lookup (logged / failed / sources) | `fail_gate_bronze` | Pipeline |
|---|---|---|---|---|---|---|
| Success | `afa8b4a5-…` | All Succeeded | Succeeded | 5 / 0 / none | Not run | Succeeded |
| Failure (`START_YEAR = 'abc'` in `spi_pl_bronze_energy`) | `386a8476-…` | `nb_bronze_energy` Failed; its Script logged `failed` | Succeeded | 5 / 1 / energy | Ran | Failed |
| Success (rerun) | `e70fd25c-f7ef-41e1-a143-c99327b5d612` | All Succeeded | Succeeded | 5 / 0 / none | Not run | Succeeded |
| Success (corrected gate query) | `1a95da3a-bb6c-4113-8216-ac28bcff6691` | All Succeeded | Succeeded | 5 / 0 / none | Not run | Succeeded |

- **Success run.** Five `bronze` log rows, all carrying the parent's
  `run_id`: the pass-through of Decision 3 works.
- **Failure run.** The child pipeline run (`76dfed14-…`) reported
  **Succeeded**, so `inv_bronze_energy` did too. The gate failed the run
  with `Bronze gate failed. Sources logged: 5/5. Failed: energy`.
- **Gate query corrected after the rerun.** `failed_count` is now
  wrapped in `COALESCE(..., 0)`. Without it, a run with no log rows
  returns `NULL`, and `if_gate_bronze` fails on an expression error
  instead of raising `GATE_BRONZE`. The first three runs used the
  original query; the fourth used the corrected one. The corrected
  query was also verified in the Warehouse:

  | `run_id` | sources_logged / failed_count / failed_sources |
  |---|---|
  | The success rerun's | 5 / 0 / none |
  | One with no log rows | 0 / 0 / none |

**The unverified point in Consequences is closed, with the opposite
answer.** When invoked, a child pipeline whose Notebook activity fails
but whose On-completion Script activity succeeds reports *Succeeded*,
and so does the Invoke activity. This differs from the standalone runs
in ADR-009 (2026-09-30, 2026-10-06), where the same pipelines reported
*Failed*. Cause not determined.

**Consequence.** In this design, pipeline status is not a failure
signal. The log and the gate are. A source failure surfaces only
through the log row its Script activity writes and the layer gate that
reads it.

### Validation — 2026-10-14: spi_pl_silver

`spi_pl_silver`, run standalone, one run:
`1fb430a2-e277-44ad-b88e-dd853b9808ec`. Every activity Succeeded:
the five Invoke activities, `lkp_gate_silver`, and `if_gate_silver`
(`fail_gate_silver` not run).

Five `silver` log rows, all carrying the parent's `run_id`.

| Source | `rows_processed` |
|---|---|
| tax | 3540 |
| construction | 1338 |
| energy | 457 |
| ipc | NULL |
| ipi | NULL |

IPC and IPI are `NULL` by design (addendum below).

**Forced failure not repeated.** The gate is the same pattern as
Bronze, which was validated against a forced failure on 2026-10-13:
same query apart from the layer, same condition, same Fail activity.

### Addendum — 2026-10-14: Silver dataflow steps log no row count

`spi_pl_silver_ipc` and `spi_pl_silver_ipi` wrap their dataflows in a
Dataflow activity (`df_silver_ipc`, `df_silver_ipi`) followed by an
On-completion Script activity. The Dataflow activity output exposes
only `jobInstanceId`, `rootActivityId` and `executionDuration`. It has
no row count.

**Decision 2026-10-14:** `rows_processed` is `NULL` for Silver dataflow
steps. Counting the Silver table from the Script activity was
rejected: the count is cross-database (Warehouse to the Lakehouse SQL
analytics endpoint) and could read a stale Silver table (ADR-014,
point b).

**Unverified:** that a failed Dataflow activity exposes
`Error.message`. If it does not, the Script activity fails, no log row
is written, and the Silver gate fails on completeness
(`sources_logged < 5`) rather than on `failed_count`. The failure is
still caught, without its message.

Both Dataflow activities have `executeMashupQueriesOnly: true`. Run
`1fb430a2` still wrote the Silver tables: the dataflow refresh details
in Monitor show `WriteToDataDestination` Succeeded, IPC 12,432 rows
written, IPI 8,379 rows written. Row counts are visible in Monitor but
not in the activity output, so `rows_processed` stays `NULL`.

### Addendum — 2026-10-15: `spi_pl_gold` is flat

**Deviation from Decision 1.** `spi_pl_gold` has no per-source
pipelines. It holds the activities directly, chained **On completion**,
then the log gate:

    scr_delete_gold_ipc → df_gold_ipc → scr_log_gold_ipc
    → scr_delete_gold_ipi → df_gold_ipi → scr_log_gold_ipi
    → nb_gold_refresh_sql_endpoint → scr_gold_load → scr_log_gold_proc
    → lkp_gate_gold → if_gate_gold [True: fail_gate_gold, GATE_GOLD]

`dbo.spi_sp_gold_load` loads Energy, Construction and Tax in one call
(ADR-014), so those three sources have no per-source Gold step to wrap.
The `DELETE … WHERE source_key` deferred by ADR-010 runs here, as a
Script activity before each IPC and IPI Gold dataflow. `spi_pl_gold`
declares `run_id` and uses the Decision 3 fallback.

**Logging granularity: 5 rows** (closes the first point left open in
Consequences). One row per source, all written by `spi_pl_gold`:

| Row(s) | Written by | `rows_processed` |
|---|---|---|
| `ipc`, `ipi` | `scr_log_gold_ipc`, `scr_log_gold_ipi` | `NULL` (addendum 2026-10-14) |
| `energy`, `construction`, `tax` | `scr_log_gold_proc`, three rows with one status | Per source, from the procedure's result row |

The gate expects 5 sources.

**Dimension dataflow not refreshed** by `spi_pl_gold` (closes the
second point). `spi_df_gold_dimensions` is refreshed outside the
pipelines. Consequence: `spi_dim_calendar` ends in December
of the year of its last refresh (ADR-010, addendum 2026-10-15).

**Combined status.** A log row is `success` only if both activities
behind it succeeded:

| Row(s) | Activities |
|---|---|
| `ipc` / `ipi` | The source's DELETE and its Gold dataflow |
| `energy`, `construction`, `tax` | `nb_gold_refresh_sql_endpoint` and `scr_gold_load` |

The error message is the first failed activity's, prefixed `DELETE: `
or `SQL endpoint refresh: `. A failed dataflow or procedure is reported
without a prefix, as in the Silver log rows. All links stay On
completion: On success would skip every later activity, the gate
included.

**Accepted risks.** Both follow from On completion; in both, the log
row is `failed` and the gate fails the run.

- **A failed DELETE** does not stop the dataflow, whose Append then
  duplicates that source's fact rows until the next run. The next run
  removes them (delete-by-source is idempotent, ADR-010).
- **A failed SQL endpoint refresh** does not stop the procedure, which
  may then load from stale Silver (ADR-014, point (b)).

### Validation — 2026-10-15: `spi_pl_gold`

`spi_pl_gold`, run standalone, three runs in order.

| Run | Run ID | Result |
|---|---|---|
| Success | `cbec05e6-1fcf-490f-95ee-3312b2701c08` | Gold = Silver for all five sources |
| Rerun | `9958d92e-4312-43b8-9ae6-975acccfd151` | Identical counts, 0 duplicate fact keys: idempotent |
| Forced failure | `1118f094-4365-4588-88a0-e8697ee4fc1b` | `GATE_GOLD` raised, pipeline Failed, Gold unchanged |

Fact rows per source after the success run, equal to Silver:

| IPC (1) | IPI (2) | Energy (3) | Construction (4) | Tax (5) |
|---|---|---|---|---|
| 12,432 | 8,379 | 457 | 1,338 | 3,540 |

The success run also surfaced 2,100 IPI fact rows with no calendar row
(1975-01 to 1999-12). Resolved by extending the calendar (ADR-010,
addendum 2026-10-15).

**Forced failure.** The ADR-014 method: `indicator_category` of
`indicator_key` 22 (Energy) suffixed with `_x`.

- `scr_gold_load` Failed. `scr_log_gold_proc` Succeeded and wrote three
  `failed` rows (energy, construction, tax) carrying the 50001 message,
  with `rows_processed` `NULL`.
- The `ipc` and `ipi` rows were `success`.
- `fail_gate_gold` raised `GATE_GOLD`:
  `Gold gate failed. Sources logged: 5/5. Failed: energy, construction, tax`.
  The pipeline reported Failed.
- Gold was unchanged: the procedure throws before its transaction.
- Indicator 22 was restored by refreshing `spi_df_gold_dimensions`.

**Verified by these runs.**

- The null-safe `rows_processed` expression does not error when
  `scr_gold_load` failed and has no result set (`scr_log_gold_proc`
  Succeeded in the forced failure).
- `rows_processed` for the procedure rows reads the result row
  correctly (`output.resultSets[0].rows[0].<column>`): the success run
  logged energy 457, construction 1,338, tax 3,540, and the rerun
  logged the same values.
- The Gold Dataflow activities write their destination with
  `executeMashupQueriesOnly: true`, as the Silver ones do (addendum
  2026-10-14): IPC and IPI Gold equal Silver.

**Not exercised:** a failed DELETE, a failed dataflow, a failed SQL
endpoint refresh. Their status expressions follow the same pattern as
the procedure's, which the forced failure exercised. Whether a failed
Dataflow activity exposes `Error.message` remains open (addendum
2026-10-14).

### Validation — 2026-10-16: `spi_pl_master`

`spi_pl_master`, two runs in order.

| Run | Run ID | Result |
|---|---|---|
| Success | `5f3707cf-e919-43ad-918f-844cffd065a2` | Succeeded in 24 min |
| Forced failure (`START_YEAR = 'abc'` in `spi_pl_bronze_energy`) | `6128ce4a-6fae-4231-b0c1-088e5991a8f9` | `inv_bronze` Failed, master Failed |

**Success run.** Bronze 9m57s, Silver 7m52s, Gold 6m22s. 15 log rows, all
carrying the master's `run_id`, all `success`: one `run_id` across the three
layers (Decision 3). All six checks in `spi_validation_checks.sql` healthy.
Gold equals Silver for all five sources:

| IPC (1) | IPI (2) | Energy (3) | Construction (4) | Tax (5) |
|---|---|---|---|---|
| 12,474 | 8,484 | 457 | 1,338 | 3,540 |

IPI max period: 202608. The IPC and IPI counts differ from the 2026-10-15
validation (12,432 / 8,379):

- IPI: the staging source was refreshed before the run.
  `ipi_bronze_load.py` in `url` mode reloaded `staging_ipi_raw` from INE's
  direct download (`csv_bdsc`, table 60272): 312,480 rows, latest period
  2026M08 (was 2026M06). The download is the same format as the manual
  export (`lessons-learned.md`, INE encoding).
- IPC: +42 rows, one new INE period (42 series × 1 month).
  `MAX(calendar_key)` for `source_key` 1 is 202609 (202608 on 2026-10-15);
  `spi_pl_bronze_ipc` copies INE's CSV on every run.

**Forced failure.** `nb_bronze_energy` failed and its Script activity logged
`failed`. `fail_gate_bronze` failed `spi_pl_bronze`, `inv_bronze` reported
Failed, `inv_silver` and `inv_gold` did not run, and the master reported
Failed. Only 5 `bronze` log rows were written for the run (energy `failed`).
`START_YEAR` restored afterwards.

**A layer gate failure reaches the master.** When a layer pipeline ends
Failed through its Fail activity, the master's Legacy Invoke activity reports
Failed, and the On-success links stop the chain. This differs from the
2026-10-13 finding, where a per-source pipeline whose Script activity
succeeded after a failed Notebook reported Succeeded to its parent. The
master needs no gate of its own: the layer gates are the failure signal.

### Validation — 2026-11-30: `spi_pl_master` (v1.1 Step 0 refresh)

Data refresh before v1.1, on F2 `spifabricswc`. Preconditions: IPI
staging reloaded from INE (`ipi_bronze_load.py`, 312,984 rows, latest
period 2026M09). Construction URLs moved (ADR-013, addendum
2026-11-30).

| Run | Run ID | Result |
|---|---|---|
| Success | `2f611e02-ac08-407c-a1bd-b40272be61f0` | Succeeded in ~20 min |

Bronze 10m32s, Silver 5m19s, Gold 4m12s. All validation checks healthy:
Gold equals Silver for all five sources, no rows from the anomaly
checks, calendar 197501–202612 (624 rows) as expected.

| Source | 2026-10-16 | 2026-11-30 | Δ | Max period |
|---|---|---|---|---|
| IPC (1) | 12,474 | 12,516 | +42 | 202610 |
| IPI (2) | 8,484 | 8,505 | +21 | 202609 |
| Energy (3) | 457 | 458 | +1 | 202610 |
| Construction (4) | 1,338 | 1,350 | +12 | 202609 |
| Tax (5) | 3,540 | 3,570 | +30 | 202610 |

Every source advanced by exactly one period. Construction Gold includes
MITMA's revisions of past months (ADR-016, Consequences).

**Not done:** Power BI refresh. Power BI Desktop is Windows-only;
deferred to a later F2 session.

**Open:** `spi_dim_calendar` ends at 202612. The IPC and IPI Gold
dataflows compute `calendar_key` without a lookup, so a 2027 period
would load with no calendar row and no error. Decision deferred to
after v1.1: calendar horizon (static vs rolling), plus an orphan-key
check in `spi_validation_checks.sql`.

### Addendum — 2026-12-30: `spi_pl_gold` refreshes the dimensions

Closes the **Open** point of the 2026-11-30 validation (calendar horizon)
and replaces "Dimension dataflow not refreshed" and "The gate expects 5
sources" in the 2026-10-15 addendum, for Gold only.

**Problem.** `spi_df_gold_dimensions` already generates the calendar up to
December of the current year, but no pipeline ran it. The calendar only
moved forward if someone remembered to refresh it every January.

**Decision.** `spi_pl_gold` refreshes the dimensions first, on every run:

    df_gold_dimensions → scr_log_gold_dimensions → scr_delete_gold_ipc → …

- The links are **On completion**, like the rest of the pipeline.
- `scr_log_gold_dimensions` writes one log row, `source = 'dimensions'`,
  with `rows_processed` `NULL` (addendum 2026-10-14).
- The Gold gate expects **6** rows: the five sources plus `dimensions`.
- The dataflow itself does not change.

**Alternative: a static calendar, 10 to 20 years ahead.** Rejected. It
postpones the manual step instead of removing it, leaves
`is_current_year` wrong after each new year, and adds future years with no
data to any report filter built on the calendar.

**Consequences.**

- The first Gold run of each year extends the calendar. Existing keys do
  not change (`year * 100 + month`).
- The first run in an empty environment loads the dimensions too, so Test
  and Prod (ADR-021) need no manual step for them.
- Cost: about 1m20s more per Gold run.
- **Accepted risk.** A failed dimension refresh does not stop the fact
  loads, which then run against the dimensions as they were left. The log
  row is `failed` and the gate fails the run; a rerun corrects it.
- The orphan-key check requested on 2026-11-30 already existed: check 3 in
  `spi_validation_checks.sql`.

**Validation — 2026-12-30.** `spi_pl_gold`, run standalone in Dev, run ID
`876d95bb-148a-4997-8b79-567a4b21014c`: Succeeded in 5m41s. The gate read
6 rows logged, 0 failed. Calendar 197501–202612, 624 rows, as expected for
2026. 0 orphan keys, 0 duplicate fact keys. Gold equals Silver:

| IPC (1) | IPI (2) | Energy (3) | Construction (4) | Tax (5) |
|---|---|---|---|---|
| 12,558 | 8,505 | 459 | 1,356 | 3,585 |

**Not verified yet:** the change of year (202712, 636 rows), which needs a
run in 2027, and a failed dimension refresh.

## ADR-019 — Paid Fabric capacity in Sweden Central

**Date:** 2026-10-16
**Status:** Accepted

### Context

ADR-006 put the trial capacity in North Europe. ADR-011 planned to
reassign the workspace to a paid F capacity in North Europe before the
trial expires (~2026-10-20), and `phase5_dev_plan.md` §2.2 made North
Europe mandatory for it.

Creating the F2 in North Europe failed: Fabric CapacityQuota 0, the
automatic increase was rejected, and a support ticket
was opened (`phase5_dev_plan.md` §2.2, 2026-10-11).

On 2026-10-15 the support ticket rejected the quota request: North
Europe is a **Level 3 capacity-constrained region**. The options
offered:

- a non-constrained region: Sweden Central, Poland Central or
  Switzerland North; or
- an exception for North Europe, which needs Microsoft sign-off.

### Decision

**F2 pay-as-you-go capacity `spifabricswc` in Sweden Central.**

- Resource group: `rg-spi-portfolio`.
- Created 2026-10-16 and paused straight after.
- Overage protection off.
- Capacity admin: the organizational (`onmicrosoft.com`) account.

### Rationale

- **Available now.** Sweden Central is not capacity-constrained; the
  capacity was created the day after the rejection.
- **The exception path depends on Microsoft sign-off,** outside the
  project's control, with the trial ending ~2026-10-20.
- **EU region.** Sweden Central keeps ADR-006's EU data-residency
  reason.
- **First option offered.** It was the first region Microsoft support
  proposed.

### Alternatives considered

**North Europe exception.** Not pursued: needs Microsoft sign-off.

**Poland Central.** Also an EU region and also viable; there is no
strong reason against it. Sweden Central was chosen as the first option
offered, and its creation succeeded on the first try.

**Switzerland North.** Rejected: outside the EU (ADR-006).

### Consequences

- **Supersedes** the paid-capacity region in ADR-011 ("reassigned to a
  paid F capacity in North Europe") and in `phase5_dev_plan.md` §2.1
  (preconditions) and §2.2 ("North Europe is mandatory"). ADR-006
  stands for the trial capacity.
- **The workspace is rebuilt, not moved.** The trial workspace is in
  North Europe, and a workspace with Fabric items cannot be reassigned
  to a capacity in another region (ADR-006, Context). The workspace is
  rebuilt from the repository in Sweden Central after the trial ends,
  following `01-docs/rebuild_checklist.md`: every item gets a new
  ID. This is the case ADR-006 anticipated ("all Fabric items must be
  reproducible from the repository"). ADR-011's consequence that the
  move must complete before trial expiry no longer applies.
- **Azure SQL stays in North Europe.** The IPI Bronze Copy activity
  reads across regions. Negligible at this volume (~312K rows).
- **Multi-geo continues.** The tenant home region is Spain Central;
  the workspace content will reside in Sweden Central instead of North
  Europe (ADR-006, Consequences).
- **Unverified:** whether F2 runs the notebooks (`phase5_dev_plan.md`
  §2.1 precondition); whether the source connections, which are tenant
  objects, survive the rebuild with their IDs (rebuild checklist §8).

**Addendum — 2026-10-21: rebuild validated.** The workspace was rebuilt on
`spifabricswc` from the repository (`01-docs/rebuild_id_map.md`). Both
unverified points above are closed:

- **F2 runs the notebooks.** All seven ran on the Python runtime;
  `spi_pl_master` succeeded on the first run (Bronze 10m42s, Silver 6m58s,
  Gold 5m8s).
- **The tenant connections survived** with their IDs (Warehouse, INE HTTP,
  Azure SQL) and were reused unchanged.
- Azure SQL in North Europe was reached from Sweden Central with no firewall
  change ("Allow Azure services" on).

---

## ADR-020 — Power BI semantic model in Import mode, saved as PBIP

**Date:** 2026-10-17 (decided) · 2026-10-30 (recorded)
**Status:** Accepted

### Context

Phase 4 and `phase5_dev_plan.md` (S7B-1) planned a **Direct Lake**
semantic model on `spi_warehouse`, published in the Fabric workspace.

Two facts changed that plan:

- **No Power BI Pro licence** (`phase5_dev_plan.md` §2.2, 2026-10-11).
  Below F64, publishing and viewing reports in the service needs Pro.
  After the trial, a workspace report cannot be viewed.
- **The capacity is paused** most of the time to control cost
  (ADR-019). A Direct Lake model reads OneLake at query time, so it
  shows nothing while the capacity is paused.

### Decision

**Import mode from the Warehouse SQL endpoint, built in Power BI
Desktop and saved as a Power BI Project (PBIP)** in
`03-src/power-bi/`.

- Tables: `Fact Indicators`, `Indicator`, `Region`, `Calendar`,
  `Source`, plus `_Measures` and `_Refresh` (refresh timestamp).
- The model is defined in TMDL and the report in PBIR, so both are
  readable and diffable in Git.
- The imported data cache (`.pbi/cache.abf`) and local settings are
  excluded from Git.

### Rationale

- **Works without a licence or a running capacity.** Desktop is free;
  the imported data stays in the file.
- **Refresh is explicit.** Resume the capacity, run `spi_pl_master`,
  refresh the model, pause. One short session per update.
- **Version control.** PBIP is text, so model and report changes are
  reviewable like code. A `.pbix` is a binary.
- **Small data.** About 26K fact rows; Import has no size or
  performance cost here.

### Alternatives considered

**Direct Lake (original plan).** Rejected: unusable without Pro or a
running capacity.

**DirectQuery to the SQL endpoint.** Rejected: same dependency on a
running capacity, slower, and more DAX limitations.

**`.pbix` only.** Rejected as the source format: binary, not
reviewable in Git.

### Consequences

- **Supersedes** S7B-1 (Direct Lake model) in `phase5_dev_plan.md`, the
  "Power BI via Direct Lake" wording in ADR-002, and the Direct Lake
  references in Phase 4 and `03-src/power-bi/README.md`.
- **Data freshness is manual:** the report shows the data of the last
  Desktop refresh ("Data refreshed" in each page header).
- **A clone of the repository has the model but no data.** The cache is
  excluded from Git, so opening the PBIP needs a refresh against a
  running `spi_warehouse`. For an offline demo, a `.pbix` copy with
  data can be published as a release asset.
- **Repointing is one change.** After the rebuild (ADR-019) the
  model was repointed to the new SQL endpoint with Change Source in
  Data source settings, validated 2026-10-29.
- **Model-level choices**, recorded here for reference:
  - Measures read the fact table, because relationships filter one
    way (dimension → fact).
  - `Value` averages index sources (IPC, IPI) and sums flow sources
    (Energy, Construction, Tax); it returns blank when more than one
    region or source is in scope.
  - Time intelligence uses `month_index = year * 12 + month`, because
    the calendar is monthly and cannot be marked as a date table.
  - Construction uses a rolling 12-month annual rate on its regional
    chart, because single large tenders make the monthly rate unreadable.

---

## ADR-021 — Dev/Test/Prod workspaces on a single F2 capacity

**Date:** 2026-12-29
**Status:** Accepted

### Context

ADR-011 (2026-09-29) kept a single workspace, with no Test or Prod and
no deployment pipeline. It gave two reasons:

- **Time.** The split cost ~8–10 h inside a window that ended with the
  trial capacity.
- **Risk.** Every Dataflow Gen2 hardcodes the Dev `workspaceId` and
  `lakehouseId`, and nobody had checked how to rebind them.

Both have changed:

- v1.0 is published, and SPI runs on its own paid capacity (ADR-019).
  There is no expiry date.
- The rebinding problem now has a documented answer. All five dataflows
  are Dataflow Gen2 (CI/CD) items (checked 2026-12-10), the type that
  can read values from a Variable Library. The answer is not tested on
  SPI yet.

The goal has changed too. v1.1 exists to practise and demonstrate
platform governance and CI/CD, which ADR-011 left out on purpose.

### Decision

**Three workspaces, one per environment, all on the F2 `spifabricswc`.**

| Environment | Workspace | Purpose |
|---|---|---|
| Dev | `spi-spain-indicators-dev` (existing) | Build and unit-check |
| Test | `spi-spain-indicators-test` | Validate a full run before release |
| Prod | `spi-spain-indicators-prod` | Released version |

- **Git is connected to Dev only.** Test and Prod receive content from a
  Fabric deployment pipeline (Dev → Test → Prod), never by hand.
- **Each environment has its own Lakehouse and Warehouse**, and loads its
  own data from the sources. No environment reads another one's data.
- **Roles are assigned to Microsoft Entra security groups**, not to
  people:

| Group | Dev | Test | Prod |
|---|---|---|---|
| `sg-spi-admins` | Admin | Admin | Admin |
| `sg-spi-developers` | Contributor | Contributor | Viewer |
| `sg-spi-viewers` | — | — | Viewer |

### Rationale

- **One workspace per environment is how Fabric works.** Git integration
  and deployment pipelines both link one workspace to one environment.
- **Git on Dev only avoids three long-lived branches** in a repository
  with one developer. It is a workflow Microsoft documents for Fabric.
- **Groups separate access from people.** Someone joins or leaves by
  changing group membership; the workspaces are not touched.
- **Developers only read Prod.** A change reaches Prod through the
  pipeline, so there is a record of it.

### Alternatives considered

**Keep the single workspace (ADR-011).** Rejected: its two reasons no
longer hold, and it leaves governance and CI/CD undemonstrated.

**One capacity per environment.** The usual choice for a client, because
a heavy Dev job cannot then slow Prod down. Rejected on cost: three
capacities for a project with one user. See the trade-off below.

**Dev and Prod only.** Cheaper to maintain. Rejected: Test is where a
release is validated, and it is what clients normally have.

**Git connected to all three workspaces.** Rejected: one branch per
environment to keep in step, with no benefit for a single developer.

### Consequences

- **Supersedes ADR-011.**
- **Accepted trade-off: the environments share compute.** A run in Dev
  uses the same capacity as Prod. One full run commits about 3.4% of the
  F2's 24-hour budget (`lessons-learned.md`, 2026-12-29), so volume is
  not a concern. Runs are launched one environment at a time.
- **The groups have one real member.** They demonstrate the access model;
  they do not enforce separation of duties between people.
- The existing Dev workspace keeps its name and its content.

### To verify before promoting anything

- **Dataflow destinations.** They always store absolute references and are
  not rebound on deployment. Planned fix: a Variable Library holding the
  IDs per environment. To be proved on one dataflow first.
- **Warehouse collation.** It is fixed at creation (ADR-008). Whether the
  deployment pipeline creates `spi_warehouse` in Test with the same
  case-insensitive collation is not known.
- **Dataflows and automated deployment.** Part of Microsoft's
  documentation lists dataflows, or their deployment by a service
  principal, as unsupported in the deployment pipeline APIs. This affects
  the GitHub Actions step and must be checked before designing it.

### Implementation — 2026-12-29

- The three security groups exist in Microsoft Entra ID, with assigned
  membership.
- `spi-spain-indicators-test` and `spi-spain-indicators-prod` exist on
  `spifabricswc`, empty. Their content will arrive with the deployment
  pipeline.
- The group roles are assigned in the three workspaces as decided. The
  creator also keeps a personal Admin role in each one, as a fallback.
- The old trial workspace, `spi-spain-indicators-dev-trial`, was empty and
  has been deleted.
- Not done yet: Git connection of Dev, and the deployment pipeline.
