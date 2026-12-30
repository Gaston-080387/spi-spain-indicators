# Lessons Learned

Operational findings encountered while building SPI on Microsoft Fabric.
Platform behaviour discovered by building, not by reading documentation —
most of it is either undocumented, documented misleadingly, or scattered
across sources that never appear together.

Findings are recorded here. *Decisions* are recorded in
[`spi_adr_log.md`](spi_adr_log.md).

---

## Fabric Warehouse — T-SQL surface

- `PRIMARY KEY` is not accepted inside `CREATE TABLE`, even with
  `NOT ENFORCED`. Create the table first, then
  `ALTER TABLE ... ADD CONSTRAINT ... NOT ENFORCED`.
- `TIMESTAMP` is not a date/time type. It is a deprecated synonym for
  `ROWVERSION`, and only one is permitted per table. Use `DATETIME2(6)`;
  Fabric caps precision at 6 digits, not SQL Server's 7.
- `VARCHAR` without an explicit length silently becomes `VARCHAR(1)`.
  The DDL succeeds and data truncates without warning.
- `IDENTITY` is not supported. Surrogate keys are assigned in load logic.
- Constraints are never enforced. Uniqueness is entirely the
  responsibility of the load logic.
- The query editor red-underlines `ENFORCED`. Cosmetic; statements
  execute correctly.
- `CREATE PROCEDURE` checks syntax only. Tables and columns are resolved
  at `EXEC`, so a wrong table name in a procedure surfaces on the first
  run, not on create.
- Distributed temp tables (`CREATE TABLE #t (…) WITH (DISTRIBUTION =
  ROUND_ROBIN)`) work inside a stored procedure and can be loaded from a
  join of Lakehouse tables (three-part name) and Warehouse tables.
- The query editor also red-underlines `TRY`/`CATCH` and `ROLLBACK` in a
  procedure. Cosmetic; the procedure creates and runs.
- The Lakehouse SQL analytics endpoint is read-only. T-SQL cannot INSERT
  into Lakehouse Delta tables — this constrains where a pipeline-written
  log table can live.

---

## Capacity — FTL4 (4 CU)

- A Spark session consumes 4.0 CU/second for its entire lifetime,
  regardless of what it computes. Measured: 1,375.95 CU-s over 343.98 s
  of session lifetime for a notebook that printed one line.
- Two concurrent Spark sessions cannot coexist on 4 CU. Notebook
  execution must be sequential.
- The binding constraint is instantaneous concurrency, not daily volume.
  A full development day — DDL work, interactive queries, and a
  331,520-row pipeline run — consumed 1,893 CU-s against a daily budget
  of 345,600 (0.55%).
- The default Medium starter pool requests 16 Spark vCores; FTL4
  provides 8. Autoscale must be pinned to a single node or sessions are
  rejected outright.
- Session startup on the pre-warmed starter pool is ~5 seconds, not
  minutes. Custom environments cold-start and are considerably slower.

---

## Data Pipelines

- `$$FILENAME` resolves to an internal GUID when the source is HTTP
  rather than a file system. Use a static value or derive it from the
  URL.
- `activity()` matches on display name exactly. Rename activities before
  writing expressions that reference them; renaming afterwards breaks
  every reference with no warning until runtime.
- Parameter defaults must be literal values — `@pipeline().RunId` cannot
  be a default. Use an `empty()` fallback expression in the consuming
  activity instead.
- A child pipeline invoked from a parent receives its own `RunId`, not
  the parent's. Correlation across a run requires passing the parent's
  ID explicitly as a parameter.
- The Notebook activity timeout has a minimum of 10 minutes (format
  `D.HH:MM:SS`), so a short timeout cannot be used to force a failure.
- To test a failure path without changing code, pass a base parameter
  of the wrong type (e.g. a String where the notebook expects an int).
  The notebook fails in seconds, before any write.
- A child pipeline invoked by **Invoke pipeline (Legacy)** whose Notebook
  activity fails, but whose On-completion Script activity succeeds,
  reports *Succeeded*, and so does the Invoke activity. Run standalone,
  the same pipeline reports *Failed*. Cause not determined. Do not rely
  on child pipeline status to detect a failure (ADR-018, Validation
  2026-10-13).
- Child pipelines invoked by Invoke pipeline (Legacy) do not appear as
  rows of their own in Monitor. Open them from the Invoke activity's
  link in the parent run.
- The Dataflow activity output exposes only `jobInstanceId`,
  `rootActivityId` and `executionDuration`. There is no row count, so
  a pipeline cannot log rows processed by a dataflow from the activity
  output (ADR-018, addendum 2026-10-14).
- **Edit JSON code** rejects a paste whose top-level `objectId` is not
  the pipeline's own: `Updating object id is not allowed from JSON
  editor.` A JSON without `objectId` is rejected the same way. Fix: add
  the pipeline's own `objectId` right after `name` before pasting
  (`spi_pl_gold`, 2026-10-15).
- Consequence for the rebuild in the new capacity: every pipeline JSON
  in `03-src/pipelines/` carries the old pipeline's `objectId`. Create
  each pipeline first, then replace `objectId` with the new pipeline's
  own before pasting.

---

## Dataflows Gen2

- A destination offers only **Append** or **Replace**. Replace truncates
  the **entire** destination table, not the rows the dataflow produced.
  With a fact table shared by several sources, Replace from one source
  erases all the others.
- Merge is greyed out until the dataflow holds a second query to merge
  with. Reference tables (dimensions) are added as queries of their own.
- Reference-only queries should have staging disabled and no data
  destination, or every refresh writes a staging copy of them.
- **Trim** removes leading and trailing whitespace only. Repeated
  internal spaces need an explicit replace step.
- Changing type to decimal fails on Spanish-locale values (`103,899`).
  Replace comma with period first, then change type.

---

## notebookutils — what it does not do

Runtime 1.3. Verified by introspection in a sandbox notebook, not from
documentation.

- `notebookutils.data` is data profiling — `convert_to_spark_df`,
  `profile`, `profile_for_data_wrangler`. No connection or query
  methods, and no `help()`.
- `notebookutils.warehouse` manages Warehouse *artifacts* — create, get,
  update, delete, list. It does not execute SQL against them.
- `notebookutils.connections` exposes `getCredential` only.

There is no notebookutils path for running arbitrary SQL against a
Fabric Warehouse from a notebook. Writing to a Warehouse from PySpark
requires the Spark connector (`synapsesql`), which stages the DataFrame
and issues COPY INTO.

---

## Python notebooks

- `write_deltalake` against the mounted path
  `/lakehouse/default/Tables/<table>` fails with
  `Unable to rename file — Operation not permitted (os error 1)`. The
  mounted path does not support the rename a Delta commit needs.
- Fix: write to the OneLake `abfss://` URL directly, with a bearer token
  from `notebookutils.credentials.getToken("storage")` and
  `use_fabric_endpoint` set:

  ```python
  table_uri = (
      "abfss://<workspace-id>@onelake.dfs.fabric.microsoft.com/"
      "<lakehouse-id>/Tables/<table>"
  )
  storage_options = {
      "bearer_token": notebookutils.credentials.getToken("storage"),
      "use_fabric_endpoint": "true",
  }
  write_deltalake(table_uri, df, mode="overwrite", storage_options=storage_options)
  ```
- `notebookutils.notebook.exit()` stops the notebook on purpose. In an
  interactive run, Fabric marks the exit cell with ✗ even though the exit
  succeeded (the output shows `ExitValue: …`). In a pipeline run, the
  Notebook activity reports Succeeded and passes the value to the next
  activity. The ✗ is expected and is not an error.
- `notebookutils.notebook.exit()` drops log output written in the same
  cell. In `spi_nb_gold_refresh_sql_endpoint` (2026-10-15), with `exit()`
  only the first `logging` INFO line appeared; without it, all lines
  appeared. Flushing every logging handler and `sys.stdout` /
  `sys.stderr` just before `exit()` did not help. Fix: run the work in
  one cell (`result = main()`) and call
  `notebookutils.notebook.exit(json.dumps(result))` alone in the next
  cell. All log lines are kept. Confirmed 2026-10-15.
- The three Silver notebooks (`spi_nb_silver_energy` / `_construction` /
  `_tax`) still call `main()` and `exit()` in the same cell. To be fixed
  later.
- `xlrd` is not in the Python runtime (`ModuleNotFoundError`). An inline
  `%pip install xlrd==2.0.1` in the notebook works, including in pipeline
  runs. No Fabric Environment is needed.
- `openpyxl` is included in the Python runtime (unlike `xlrd`). No
  `%pip install` is needed.
- Reading a Delta table that does not exist with `deltalake`
  (`DeltaTable(uri, …)`) fails with `TableNotFoundError` and the message
  `No files in log segment`. The message does not name the table; the
  URI in the notebook is the place to look.

---

## Authentication and connections

- Fabric's connection type for Azure SQL Database is **SQL Server** —
  there is no separate Azure SQL entry. Authentication method
  **OAuth 2.0** is what other Microsoft surfaces label "Organizational
  account".
- OAuth 2.0 stores a delegated *user* token, which expires. Pipeline
  failures with authentication errors weeks after a working setup are
  re-authentication, not misconfiguration. Production would use a
  service principal or workspace identity.
- Azure CLI refresh tokens expire after 90 days of inactivity
  (`AADSTS700082`). `DefaultAzureCredential` walks its entire credential
  chain before failing, so the output is long and the actual cause
  appears near the bottom. Fix: `az login --tenant <id>`.
- These two are the same phenomenon in different places: delegated user
  tokens expire, service principals and workspace identities do not. Any
  pipeline depending on user-delegated authentication will eventually
  fail this way.

**Two error codes that look alike and are not:**

| Code | Where | Cause | Fix |
|---|---|---|---|
| `AADSTS70008` | Fabric connection creation | Authorization code expired before exchange — transient | Retry |
| `AADSTS700082` | Azure CLI / `DefaultAzureCredential` | Refresh token expired after 90 days inactivity | `az login` |

---

## Tenant configuration

- GitHub Git integration requires a dedicated tenant setting — *"Users
  can sync workspace items with GitHub repositories"* — disabled by
  default and listed under **Integration settings**, separately from the
  general Git integration switches. Until it is enabled, the GitHub tile
  in workspace settings is greyed out with no explanation.
- The *"export items to Git repositories in other geographical
  locations"* switch is not enforced for GitHub and has no bearing on
  this.
- Searching tenant settings by keyword is more reliable than browsing by
  section.

---

## Azure SQL — free tier

- The Free General Purpose Serverless tier has a monthly vCore-second
  allowance with **overage billing disabled**. When the allowance is
  exhausted, the database becomes unavailable for the remainder of the
  billing period rather than incurring charges.
- Auto-pause after inactivity means the first connection triggers a
  resume and fails with error 40613. Connection timeouts must exceed
  60 seconds, and clients need retry logic.
- Fabric's connection test does not tolerate cold start well. Warm the
  database with a query before testing a new connection, or a timeout
  will look like a configuration fault.
- A changed client IP fails the connection with error **40615**
  (`Client with IP address … is not allowed`). It is not the auto-pause
  error 40613, and `ipi_bronze_load.py` does not retry it. Fix: add a
  firewall rule for the current IP, and delete it after the load.
  Fabric does not need it: it connects through
  `AllowAllWindowsAzureIps` (2026-11-30).

---

## Azure / Fabric capacity

- Creating a Fabric capacity needs an organizational (Entra) account.
  A personal Microsoft account (outlook.com) is rejected
  ("Unsupported account").
- The subscription Owner can be the outlook.com account, which appears
  in the directory as a Guest (`#EXT#`). Assign roles to the
  organizational user, not the guest; check the object ID.
- A new pay-as-you-go subscription can have a Fabric CapacityQuota of 0
  per region. Creation fails with "RegionalQuota: 0". The automatic
  increase can be rejected; then a support ticket is needed. Check the
  quota (Quotas > Microsoft Fabric) before planning a capacity move.
- *Capacity overage* bills usage above the SKU. It was on when SPI's
  capacity was set up, and was turned off. Microsoft documents it as
  opt-in, so check the setting on every new capacity. It is not
  *overage protection*, which is the 10 minutes of future capacity that
  jobs can use before throttling starts.

### Capacity Metrics findings (2026-12-05)

- One full run of `spi_pl_master` committed about 2.23% of the F2's
  24-hour budget, with no carryforward. On 2026-12-29 it was higher, about
  3.4% per run (see below). Cause of the difference not identified.
- The Warehouse is the largest consumer, at about 44% of the CUs.
- Pausing settles all smoothed future usage at once. The Metrics app shows
  it as a spike (about 10,600% here). It is accounting, not load.
- On a capacity that is paused after each session, the average and peak
  cards are therefore misleading. Read the throttling charts instead.
- The Metrics app semantic model lives in its own workspace. Its scheduled
  refresh was disabled after inactivity: refresh it by hand after a run.
- Azure budgets send alerts. They do not stop spending.

### Surge protection test (2026-12-29)

Setup: F2, capacity-level surge protection on background operations,
rejection at 15% (the minimum) and recovery at 10%. `spi_pl_master` ran in
a sequential loop, without pausing. Times are local (CET).

| Time | Event |
|---|---|
| 12:21 | First run starts |
| 13:57 | 24-hour background at 14.39%, during the fifth run |
| 14:00 | `Overloaded` / `SurgeProtectionActive` |
| 15:20 | 24-hour background at 18.79% |
| 15:38 | Capacity resized to F4: `Active` / `NotOverloaded` |
| 15:40 | New full run on F4: succeeded in 18 min |

- **The error looks like a pipeline fault.** The activity reports
  `BadRequest` and failure type *User configuration issue*. The real cause,
  a surge protection usage limit, is only in the message details (for the
  dataflow, with error code `CapacityLimitExceeded`).
- **Check *System events* first** (Metrics app, Compute page). The
  *Background rejection* chart kept showing *No background rejection*,
  because it only tracks the 100% limit.
- **The rejection threshold is not a ceiling.** Usage went from 15% to
  18.79% after the block started.
- **The block lasts until usage falls below the recovery threshold**, not
  the rejection threshold.
- **Scaling up released the block.** F4 doubles the capacity, so the same
  usage weighs about half. Turn surge protection off, or raise the
  thresholds, before scaling back down: the percentage doubles again.
- **A run can be cut halfway.** The fifth run finished Bronze and failed
  in Silver. A full rerun was used to repair the data.
- The Metrics app showed times one hour ahead of local time.
- **Throttling notifications accept only addresses of the organization.**
  Gmail and personal Outlook addresses were rejected. SPI alerts the
  capacity admins at 80% and when the capacity is exceeded, and shows a
  banner when it throttles.

---

## Source data

- The local validation files (Sprints 1–2) are older than the live
  sources. All three notebook sources had more periods in Fabric than
  locally. Reconcile local against Fabric by structure (columns, layout,
  row arithmetic), not by row counts (ADR-001, 2026-10-03 addendum).

### IPC (INE)

- Bronze row count 331,520 against the ~50,000 estimated in Phase 1 §3.
  Resolves to **12,390** rows in Gold after filtering to
  `tipo_de_dato = 'Índice'`: 3 regions × 14 ECOICOP groups × 295 months
  (2002-01 to 2026-07). An earlier estimate of ~37,000 was three times
  too high; 12,390 is measured.
- `total` uses comma as decimal separator (`103,899` = 103.899). Silver
  casting must replace comma with period before conversion.
- The current month is published with a NULL value. Silver logic must
  tolerate this rather than treating it as a failure.
- For a single region and `tipo_de_dato`, `periodo` alone does not
  identify a row — `grupos_ecoicop` does, at 14 rows per period. The
  natural key is `(region, ecoicop_group, periodo)`.
- A hand-typed dimension row contained a **double space**
  (`04  Vivienda, agua, electricidad, gas y otros combustibles`) while
  INE's label had one. It looks identical on screen, fails an
  exact-match join, and was only caught because the Gold lookup used a
  Left outer join (null key) rather than an inner join (silently dropped
  rows). Join-key values in seeded dimensions should be copied from the
  source data, never retyped.

### IPI (INE, via Azure SQL)

- The staging table is `dbo.staging_ipi_raw`, as created by
  `ipi_bronze_load.py`. Phase 4 §2.2.4 names it `stg_ipi_raw`.
- The loader wrote Bronze lineage columns (`_ingestion_timestamp`,
  `_source_file`) into the staging table. The Copy Activity's additional
  `_ingestion_timestamp` then collided with the source column: error
  9019, duplicate column names. Resolved with an explicit-column source
  query. A simulated transactional source should not carry Bronze
  metadata.
- The data-type column arrives as `Índice y tasas`, not `Tipo de dato`,
  and is stored in Bronze as `indice_y_tasas`. The two INE sources
  therefore differ in this column name; each Silver dataflow filters on
  its own.
- Bronze: 309,960 rows, matching the staging table. Gold: 8,379 rows.
- `staging_ipi_raw` holds exactly **504 rows per period** (2026-11-30):
  621 periods, 1975M01 to 2026M09, 312,984 rows. A refresh grows by a
  multiple of 504; any other delta means a partial or revised download.
- The staging table keeps INE's CSV headers as column names
  (`Comunidades y Ciudades Autónomas`, `Periodo`, …), not the snake_case
  names in Phase 4 §2.2.4.

### Encoding is not consistent across INE endpoints

- IPC (`csv_bdsc` endpoint): **ISO-8859-15**
- IPI (manual export): **UTF-8 with BOM** (`utf-8-sig`)

Verify encoding per file rather than assuming an institution-wide
convention.

**The `csv_bdsc` endpoint's encoding varies by table** (2026-10-16). IPI
table 60272 downloaded from `csv_bdsc` is **UTF-8 with BOM**, the same bytes
format as the manual export, although the response header says
`Content-Type: text/plain;charset=ISO-8859-15`. Decoding it as ISO-8859-15
garbles every accented character (`Ã\x8dndice` for `Índice`). The header is
not a reliable signal: check the bytes (a leading `EF BB BF` is the UTF-8
BOM).

### Energy (REE)

- The API returns the current month as a running total, not a complete
  month. Silver drops every period from the month of
  `_ingestion_timestamp` onwards (ADR-015, Decision 1).
- Madrid energy demand drops about 25× from **2026-02**: about 2.9M MWh
  in January 2026, about 107k MWh in the months after. Cause unknown,
  source side: the values come from REE as received, not from SPI code.
  Silver keeps them unchanged, and the report carries a note (ADR-015).

### Construction (MITMA)

- `-` means no value. Silver must convert it to null.
  - 2026-10-06: corrected. `-` means no tenders in the month, so it is
    0, not null (ADR-016).
- The year appears only on the first month row of each block. Silver
  must forward-fill it.
- `01401600.XLS` is offset by one row and one column relative to the
  other three files (ADR-013).
- The column header is an image. No cell names a region, so regions can
  only be mapped by position, checked against the image (ADR-016).
- MITMA revises past months between releases. Two downloads of the same
  file months apart differ on earlier values, e.g. the 2025 national
  total of table 8: 6,876,428 vs 6,875,278 thousand EUR.
- **MITMA moved the files** (found 2026-11-30). The old URL
  `https://apps.fomento.gob.es/BoletinOnline/sedal/<id>.XLS` returns
  503. The new URL is
  `https://cdn.transportes.gob.es/estadistica/BoletinOnline/<id>.xls`:
  new host, `sedal` dropped, lowercase extension. SPI requests the
  lowercase name; the uppercase name on the new host was not tested
  (ADR-013, addendum 2026-11-30).
- The layout survived the move unchanged: sheet names, column counts,
  the `01401600` offset and the first monthly row, checked against the
  May local copies.
- All four new files are 147,392 bytes with the same `Last-Modified`,
  yet their contents differ (12 / 14 / 12 / 13 columns, four different
  MD5 hashes). XLS pads files to 512-byte blocks, so file size is not
  a fingerprint.
- Revisions can be large. Between the May copies and the 2026-11-24
  files, 27 of 1,308 shared values changed. Estado, Nacional, 2026-02
  went from 231.5k to 1,015.3k thousand EUR. Checked 2026-11-30 in the
  raw cell of `01401400.xls` (row `feb.` 2026, TOTAL: 1,015,339.34):
  the value is MITMA's, not a parsing error, and in line with 2025-02
  (898,855.63). The first release of a month can be far from complete.

### Tax (AEAT)

- The sheet `datos_delegaciones` has a fixed used range. New months
  replace trailing empty rows, so the total row count does not change
  until the trailing empty rows run out (~22 months at 45 rows per
  month). See ADR-013, 2026-10-03 validation.
- Blank cells arrive as `''`, not null. Construction also has real nulls
  (missing columns). Silver must treat both `''` and NULL as empty.
- Units (thousand EUR, `miles de euros`) appear only in the summary
  sheets (`cuadro_conceptos`, `cuadro_delegaciones`,
  `gráfico_evolución`), never on `datos_delegaciones`.
- `Total` = `Delegaciones` + `Servicios Centrales`, exactly. The two
  `Servicios Centrales (Participación CC.AA. / CC.LL.)` columns are
  outside `Total`: they are non-zero only in some net and refund rows,
  and adding them breaks the identity (ADR-017).
- `I.SOCIEDADES Ingresos brutos` does not equal its three sub-items in
  38 of 233 periods: an unbroken run 2013-07 to 2015-05 (up to 251,701
  thousand EUR nationally, in 2013-07) and scattered gaps of a few
  units in other years. Not usable as a guard.
- CAP.I and CAP.II contain taxes that are not listed as concepts. The
  listed taxes do not add up to their chapter; the grand total does
  equal CAP.I + CAP.II + CAP.III.
- Negative values are genuine: net values where a month's refunds
  exceed receipts, and at least one gross value (`CAP.III Ingresos
  brutos`, D.E. Madrid). A non-negative check would be wrong.
- No revisions found between two releases: a copy ending 2026-03 and
  one ending 2026-05 are identical on all 231 shared periods. Unlike
  MITMA (Construction).

## Rebuilding a workspace (2026-10-21)

- **Tenant connections survive** the loss of a workspace, with their IDs.
  The Warehouse, HTTP and Azure SQL connections were reused unchanged by
  the rebuilt pipelines.
- **Replace IDs before import.** Notebooks whose default-lakehouse metadata
  already holds the new workspace and Lakehouse IDs import attached, with
  no manual re-attach.
- **Build order:** the Silver dataflows read the Bronze tables at design
  time, so create and run the Bronze pipelines before authoring the Silver
  dataflows.
- **Dataflow destinations** may point to the workspace by name or to
  *Current workspace*. Use *Current workspace* so a rebuild does not point
  at the old workspace.
- The **Lakehouse schemas** option is off by default in the creation dialog.
- A stored procedure that reads Lakehouse tables through three-part names
  can be created before those tables exist.
- **Workspace settings are not in the repository.** The Warehouse collation
  is inherited from the workspace, so the rebuilt Warehouse came out
  case-sensitive while the ADR said the opposite. Found on 2026-12-30, two
  months later. After a rebuild, check the real value, not the document:
  `SELECT name, collation_name FROM sys.databases;` (ADR-008, addendum
  2026-12-30).

## Power BI Desktop

- **Page navigator:** Fill transparency is shared across button states;
  only the colour is per state. For a "transparent" default state, use the
  background colour of the panel behind it.
- **Format strings belong to the measure.** To format the same value
  differently in one visual (e.g. no arrows), wrap it in a second measure
  (`[Latest YoY % (plain)] = [Latest YoY %]`).
- **Legends sort only by their own field**, not by value. A value order
  needs a sort-by column in the dimension.
- **Axis ranges are entered in the stored unit:** a percentage axis from
  −30% to +30% is −0.3 to 0.3.
- **A measure that returns blank for multiple regions** blanks a whole
  visual when the region slicer's interaction is set to None, until the
  region is on the legend.
- **Date format** `mmmm yyyy` on a month-start date column fixes tooltips
  that otherwise show a US date with a meaningless day.
- **PBIP:** `.pbi/cache.abf` (the imported data) and `localSettings.json`
  stay out of Git. A clone has the model but no data until refreshed.
- **Moving a PBIP through Google Drive:** uploading a folder over an
  existing folder of the same name did not replace its files; the
  semantic model stayed stale. Move PBIP folders as a zip.
