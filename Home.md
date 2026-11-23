The wiki lives in a separate repo (`<project>.wiki.git`). Below are all 18 pages, ready to commit. Publish steps at the end.

<!-- Home.md -->
# CMS Provider Enrollment Analytics — Wiki

An end-to-end analytics engineering project on dbt and DuckDB. It discovers every dataset
CMS publishes under the **Provider Enrollment** topic, ingests each on its native refresh
cycle, and models the result into tested, documented marts with row-level history.

| | |
|---|---|
| Source | [data.cms.gov](https://data.cms.gov), Provider Enrollment topic |
| Coverage | 33 datasets · ~18M rows · largest file 3.7M rows |
| Stack | Python · dbt-core ≥ 1.9 · DuckDB · dbt-utils |
| Layers | raw → staging (generated) → intermediate → marts · SCD2 snapshots |
| CI | Daily scheduled refresh · deferred PR builds (`state:modified+`) |

## Start here

| New to the project | Running it | Understanding it | Operating it |
|---|---|---|---|
| [Getting Started](Getting-Started) | [Operations](Operations) | [Architecture](Architecture) | [CI/CD](CI-CD) |
| [Glossary](Glossary) | [Troubleshooting](Troubleshooting) | [Data Model](Data-Model) | [Data Quality](Data-Quality) |

## Quickstart

```bash
git clone https://github.com/<you>/cms-provider-enrollment-dbt.git
cd cms-provider-enrollment-dbt
python -m venv .venv && source .venv/bin/activate
make setup
make refresh    # ingest → generate staging → dbt build
make docs
```

## Design record

Key decisions are recorded as ADRs in [Design Decisions](Design-Decisions). The short
version: the catalog is the source of truth, staging is generated code, history comes from
snapshots, and CI state is cache-backed with an honest durability caveat.

Data published by CMS; U.S. government works are public domain. Code under MIT. This
project is not affiliated with or endorsed by CMS.

<!-- Getting-Started.md -->
# Getting Started

## Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.10+ | 3.12 used in CI |
| ~3 GB free disk | Downloads + DuckDB file (1–2 GB) + dbt artifacts |
| Network access to `data.cms.gov` | Catalog, CSV distributions, JSON API |
| Git | Wiki and repo are separate; see [Contributing](Contributing) |

## First run

```bash
git clone https://github.com/<you>/cms-provider-enrollment-dbt.git
cd cms-provider-enrollment-dbt
python -m venv .venv && source .venv/bin/activate
make setup      # pip install -r requirements.txt
make refresh    # ingest all datasets → generate staging → dbt deps + build
make docs       # lineage graph + column docs at localhost:8080
```

`make refresh` performs, in order:

1. **Discover** — fetch the DCAT catalog, filter `theme = "Provider Enrollment"`.
2. **Load** — latest CSV distribution per dataset (JSON API fallback) into `raw`, all VARCHAR.
3. **Register** — write `ingest/registry.json` (UUIDs, columns, row counts, cadence).
4. **Generate** — emit `models/staging/` (sources, typed SQL, tests) from the registry.
5. **Build** — `dbt build` runs models, snapshots, and tests in dependency order.

The first load is ~18M rows and a few hundred MB of downloads; it completes well inside
the 60-minute CI timeout on a standard runner. Subsequent runs advance SCD2 history.

## Verify the load

```bash
python - <<'PY'
import duckdb
con = duckdb.connect("data/cms.duckdb")
print(con.sql("select table_schema, count(*) from information_schema.tables "
              "group by 1 order by 1"))
print(con.sql("select count(*) as enrollments from marts.fct_provider_enrollment"))
print(con.sql("select * from marts.provider_compliance_flags limit 5"))
PY
```

Expected schemas: `raw` (33 tables), `staging`, `intermediate`, `marts`, `snapshots`.

## Dev iteration

```bash
python ingest/cms_ingest.py --only order_and_referring   # single dataset; registry merges
python ingest/cms_ingest.py --mode api                   # force JSON API path
python ingest/generate_staging.py                        # re-emit staging
dbt --profiles-dir . build --select state:modified+      # local slim build (needs prior manifest)
dbt --profiles-dir . build --select fct_provider_enrollment+
```

Generated files under `models/staging/` are gitignored. Never hand-edit them; change the
generator instead. See [Staging Codegen](Staging-Codegen).

## First-run issues

Most failures are network or ordering problems. Check [Troubleshooting](Troubleshooting)
before changing code.

<!-- Architecture.md -->
# Architecture

```mermaid
flowchart LR
    A[data.cms.gov<br/>DCAT catalog] --> B[Discovery<br/>theme = Provider Enrollment]
    B --> C{Latest distribution}
    C -->|CSV available| D[Bulk CSV download]
    C -->|API only| E[JSON API<br/>size/offset pagination]
    D --> F[(raw schema<br/>all VARCHAR + lineage)]
    E --> F
    F --> G[registry.json<br/>+ CMS data dictionaries]
    G --> H[Staging codegen<br/>typed · renamed · tested]
    H --> I[Intermediate<br/>deduplication]
    I --> J[Marts<br/>fact · dimension · flags · aggregate]
    J --> K[SCD2 snapshots]
```

## Layers

| Layer | Schema | Materialization | Role |
|---|---|---|---|
| Raw | `raw` | table (loaded by Python) | Source fidelity: every column VARCHAR exactly as published, plus lineage |
| Staging | `staging` | view | Generated: typed casts, snake_case names, key tests, source freshness |
| Intermediate | `intermediate` | view | Deduplication of the anchor enrollment file |
| Marts | `marts` | table | Business logic: fact, dimension, compliance flags, aggregates |
| Snapshots | `snapshots` | SCD2 table | Change history over full-file republishes |

## Principles

**The catalog is the source of truth.** Dataset UUIDs are resolved at runtime from
`theme` metadata. CMS additions and retirements propagate without code changes; a renamed
dataset fails loudly at dbt parse time rather than serving stale data silently.

**Typing happens once.** Raw preserves source values (including empty strings). Staging
applies dictionary-driven casts with `try_cast`; identifiers are pinned to VARCHAR.
Downstream layers never re-cast source data.

**Generated code, hand-written logic.** Staging models, source definitions, and freshness
thresholds are emitted from the registry. Hand-written SQL is reserved for business logic
in intermediate and marts.

**History is a pipeline concern.** CMS republishes full files with no per-row timestamps.
Snapshots on the enrollment fact build SCD2 history from the second run onward.

## State and lineage

Three artifacts carry state between runs:

| Artifact | Contents | Persisted via |
|---|---|---|
| `data/cms.duckdb` | raw + marts + snapshot history | Actions cache (prod runs only) |
| `ingest/registry.json` | Dataset inventory, columns, cadence | Actions cache |
| `state/manifest.json` | Prod dbt manifest for deferral | Actions cache |

Every raw row carries `_dataset_uuid`, `_loaded_at`, `_source_url`. Staging preserves
these; the fact exposes `_dataset_uuid` and `_loaded_at`.

## Naming

| Object | Convention | Example |
|---|---|---|
| Raw table / source | `slugify(title)` | `medicare_fee_for_service_public_provider_enrollment` |
| Staging model | `stg_cms__<slug>` | `stg_cms__order_and_referring` |
| Intermediate | `int_<subject>` | `int_provider_enrollment` |
| Fact / dimension | `fct_*` / `dim_*` | `fct_provider_enrollment` |
| Snapshot | `snp_<subject>` | `snp_provider_enrollment` |

`generate_schema_name` returns custom schemas unprefixed (`marts`, `staging`, …). The
DuckDB database name is the file stem (`cms` for prod/dev, `pr` for CI).

Related: [Ingestion](Ingestion) · [Staging Codegen](Staging-Codegen) · [CI/CD](CI-CD)

<!-- Data-Sources.md -->
# Data Sources

## Discovery

The ingester fetches `https://data.cms.gov/data.json` (DCAT-US v3) and keeps entries whose
`theme` array contains `Provider Enrollment`. From each entry it resolves:

| Catalog field | Used for |
|---|---|
| `identifier` / `@id` / API `accessURL` | Dataset UUID |
| `distribution[]` (format `API`) | JSON API endpoint |
| `distribution[]` (CSV `downloadURL`) | Bulk load path; latest wins by `modified` / `temporal.endDate` |
| `accrualPeriodicity` (ISO 8601, e.g. `R/P1W`) | Source freshness thresholds |
| `landingPage.accessURL` | Source metadata / docs |

The tag covered **33 datasets** as of November 2026. The runtime list is authoritative;
the inventory below is representative, not exhaustive.

## Core inventory (figures per CMS dataset pages)

| Dataset | Grain | Rows | Columns | CMS refresh |
|---|---|---:|---:|---|
| Medicare FFS Public Provider Enrollment | Enrollment record (NPI + enrollment ID) | multi-million | 11 | Quarterly |
| Order and Referring | NPI | 2.1M | 8 | Semiweekly |
| FISS Attending and Rendering | NPI | 2.1M | 3 | Semiweekly |
| Revalidation Reassignment List | Reassignment | 3.7M | 16 | Periodic |
| Revalidation Clinic/Group Practice Reassignment | Provider–group link | 3.5M | 15 | Periodic |
| Revalidation Due Date List | Provider | 3.0M | 13 | Periodic |
| Opt Out Affidavits | Affidavit | 59k | 13 | Monthly |
| Revoked Providers and Suppliers | Revocation | — | — | Quarterly |
| Opioid Treatment Program Providers | Provider | 1.6k | 9 | Weekly |
| Home Infusion Therapy Providers | Provider | 1.7k | 14 | Biweekly |
| Pending Initial L&T — Physicians | Application | 4.1k | 3 | Semiweekly |
| Pending Initial L&T — Non-Physicians | Application | 7.6k | 3 | Semiweekly |
| Medicare Provider and Supplier Taxonomy Crosswalk | Taxonomy ↔ provider type | small | — | Reference |

## Facility families

Also in scope: enrollment, "All Owners", and change-of-ownership files for Hospital,
Skilled Nursing Facility, Home Health Agency, Hospice, Federally Qualified Health Center,
and Rural Health Clinic (including CHOW owner-information subfiles for Hospital and SNF).
These are staged and tested; union marts across them are on the [Roadmap](Roadmap).

## Anchor dataset columns (verified against the live API)

`NPI`, `MULTIPLE_NPI_FLAG`, `PECOS_ASCT_CNTL_ID`, `ENRLMT_ID`, `PROVIDER_TYPE_CD`,
`PROVIDER_TYPE_DESC`, `STATE_CD`, `FIRST_NAME`, `MDL_NAME`, `LAST_NAME`, `ORG_NAME`.
All values arrive as strings; empty strings are preserved in raw.

## API facts

| Item | Value |
|---|---|
| Data endpoint | `https://data.cms.gov/data-api/v1/dataset/{uuid}/data` |
| Pagination | `size` / `offset`; documented max `size=5000` (script detects server caps) |
| Dictionary | `https://data.cms.gov/data-api/v1/dataset/{uuid}/dictionary` |
| Typing | All JSON values are strings; casting is a staging concern |

## Lineage columns (added at load)

| Column | Meaning |
|---|---|
| `_dataset_uuid` | CMS dataset UUID |
| `_loaded_at` | Pipeline load timestamp (UTC) |
| `_source_url` | CSV download URL or API endpoint actually used |

## Renames and retirements

A retired dataset simply stops being discovered; its raw table remains until the next
full load replaces the inventory. A renamed dataset changes slug, so hand-written mart
refs fail at parse time. Update `KNOWN_TESTS` and the mart ref, then rerun. See
[Troubleshooting](Troubleshooting).

<!-- Ingestion.md -->
# Ingestion

Implementation: `ingest/cms_ingest.py`. Output: `raw` tables in `data/cms.duckdb` plus
`ingest/registry.json`.

## Flow

1. Fetch the DCAT catalog; filter `theme = "Provider Enrollment"`.
2. Per dataset: resolve UUID, API URL, latest CSV URL, refresh cadence.
3. Choose load path (`--mode auto`): CSV if a distribution exists, else JSON API.
4. Load into `raw."<slug>"`, all VARCHAR, with lineage columns.
5. Fetch the CMS data dictionary for column types (fallback: `DESCRIBE`, all string).
6. Merge the entry into `registry.json` (partial `--only` runs keep the full registry).

## Distribution selection

Among CSV distributions, the latest wins by `(modified, temporal.endDate)`. This matters
for datasets that publish historical files (Opt Out Affidavits ships monthly snapshots).
The API endpoint always serves the latest distribution and is the fallback when no CSV
exists or a CSV load fails.

## CSV path

DuckDB `httpfs` reads the remote file directly:

```sql
CREATE OR REPLACE TABLE raw."<slug>" AS
SELECT *, '<uuid>' AS _dataset_uuid, current_timestamp AS _loaded_at,
       '<url>' AS _source_url
FROM read_csv('<url>', header = true, all_varchar = true, auto_detect = true);
```

One request for a 3.7M-row file. On failure the script falls back to the API path.

## JSON API path

- Requests `size=5000` (documented max); if the server returns fewer rows on the first
  page, the effective page size is adjusted downward automatically.
- Rows buffer in memory and flush to DuckDB every **200,000 rows** (`INSERT … BY NAME`),
  bounding memory on multi-million-row files.
- Retries: 5 attempts, exponential backoff; 180 s request timeout; explicit User-Agent.

## Registry entry (shape)

```json
{
  "uuid": "2457ea29-fc82-48b0-86ec-3b0755de7515",
  "title": "Medicare Fee-For-Service Public Provider Enrollment",
  "slug": "medicare_fee_for_service_public_provider_enrollment",
  "api_url": "https://data.cms.gov/data-api/v1/dataset/.../data",
  "csv_url": "https://data.cms.gov/sites/default/files/...csv",
  "refresh_days": 92,
  "source_mode": "csv",
  "row_count": 2800000,
  "loaded_at": "2026-11-24T02:35:00+00:00",
  "columns": [{"name": "NPI", "type": "string"}]
}
```

(`row_count` above is illustrative; the registry records the actual loaded count.)

## CLI

| Flag | Effect |
|---|---|
| `--only <slug-or-uuid>` | Load a single dataset; repeatable. Registry merges, so other generated models survive |
| `--mode auto\|csv\|api` | Force the load path |

## Failure handling

| Failure | Behavior |
|---|---|
| CSV download/parse error | Automatic API fallback |
| API error after retries | Job fails; no state saved in CI; next run retries |
| Dictionary fetch failure | Columns fall back to `DESCRIBE` (all string) |
| Empty dataset | Table created with lineage columns only |

## Performance notes

Full topic ≈ 18M rows; a few hundred MB of downloads; 1–2 GB DuckDB file. The buffered
API path exists for API-only datasets; CSV is preferred wherever available.

<!-- Staging-Codegen.md -->
# Staging Codegen

Implementation: `ingest/generate_staging.py`. Input: `ingest/registry.json`.
Outputs (all gitignored, regenerated each run):

| File | Contents |
|---|---|
| `models/staging/sources.yml` | One source, 33 tables, per-table freshness, UUID/URL metadata |
| `models/staging/stg_cms__<slug>.sql` | Typed, renamed projection of each raw table |
| `models/staging/_stg_cms__models.yml` | Descriptions + key tests from `KNOWN_TESTS` |

## Naming

`slugify(title)`: lowercase, `&` → `and`, non-alphanumerics → `_`, collapse repeats.
Column aliases: same normalization; a leading digit gets a `c_` prefix.

## Type mapping

Dictionary type drives the cast, with one override: identifier-like columns stay VARCHAR
regardless of dictionary type.

| Dictionary type | SQL cast |
|---|---|
| `string` (default) | `cast(… as varchar)` |
| `date` | `try_cast(… as date)` |
| `datetime` / `timestamp` | `try_cast(… as timestamp)` |
| `integer` / `int` / `bigint` | `try_cast(… as bigint)` |
| `number` / `float` / `double` / `decimal` | `try_cast(… as double)` |
| `boolean` / `bool` | `try_cast(… as boolean)` |
| name contains `date` (fallback heuristic) | `try_cast(… as date)` |

**Identifier pinning** (`ID_LIKE`): `^npi$`, `_id$`, `_cd$`, `_flag$`, `_zip$`, `_phone$`,
`_ccn$`. NPIs, enrollment IDs, provider-type codes, and ZIPs are identifiers, not numbers;
casting them would drop leading zeros and invite arithmetic.

**`try_cast` rationale:** dirty source values become NULL instead of failing the load.
Key tests (`not_null` on NPI/enrollment keys) catch anything important that nulls out.
Silent nulls elsewhere are an accepted trade-off, documented in [Data Quality](Data-Quality).

## Key tests (`KNOWN_TESTS`)

| Slug | Tests |
|---|---|
| `medicare_fee_for_service_public_provider_enrollment` | `not_null` npi, enrlmt_id; unique combination (npi, enrlmt_id) |
| `order_and_referring` | `not_null` npi; `unique` npi at **warn** severity |
| `opt_out_affidavits`, `revoked_…`, `opioid_…`, `home_infusion_…` | `not_null` npi |

Other datasets get descriptions and source freshness; column tests are added as marts
consume them.

## Freshness emission

`refresh_days` parsed from catalog `accrualPeriodicity` (`R/P0.5W` → 4, `R/P1W` → 7,
`R/P1M` → 31, `R/P3M` → 92, default 14). Per table:
`warn_after = max(3, 1.5 × period)` days, `error_after = 3 × period` days.

## Regeneration rule

Never hand-edit `models/staging/`. To change staging behavior, edit the generator and
rerun. A CMS dataset rename changes the slug; update `KNOWN_TESTS` and any hand-written
mart refs, then regenerate. See [Troubleshooting](Troubleshooting).

<!-- Data-Model.md -->
# Data Model

```mermaid
flowchart LR
    stg[stg_cms__* ×33] --> int[int_provider_enrollment]
    int --> fct[fct_provider_enrollment]
    fct --> dim[dim_provider]
    fct --> agg[enrollments_by_state_type]
    fct --> snap[snp_provider_enrollment]
    fct --> flags[provider_compliance_flags]
    stg --> flags
```

## int_provider_enrollment

Deduplicates the anchor staging model on `(npi, enrlmt_id)`, keeping the most recently
loaded row (`row_number() … order by _loaded_at desc`). View.

## fct_provider_enrollment

**Grain:** one Medicare enrollment record. **Key:** `enrollment_key`
(`dbt_utils.generate_surrogate_key(['npi','enrlmt_id'])`).

| Column | Notes |
|---|---|
| `enrollment_key` | Surrogate PK; unique, not null |
| `npi` | 10-digit identifier, VARCHAR; FK to `dim_provider` |
| `enrlmt_id` | CMS enrollment ID |
| `pecos_asct_cntl_id` | PECOS associate control ID |
| `multiple_npi_flag` | Source flag (Y/N) |
| `provider_type_cd` / `provider_type_desc` | CMS provider type |
| `provider_category` | `split_part(provider_type_desc, ' - ', 1)` (e.g. `PRACTITIONER`) |
| `state_cd` | Enrollment state |
| `first_name` / `mdl_name` / `last_name` / `org_name` | As published |
| `is_organization` | `org_name` non-blank |
| `_dataset_uuid`, `_loaded_at` | Lineage |

## dim_provider

**Grain:** one NPI. CMS publishes no per-record as-of date, so name attributes are
deterministic picks (`max(nullif(trim(…),''))`); multiplicity lives in the lists/counts.

| Column | Notes |
|---|---|
| `npi` | PK |
| `is_organization` | Any enrollment is an organization |
| `first_name` / `mdl_name` / `last_name` / `org_name` | Deterministic picks |
| `enrollment_count` | Enrollment records for the NPI |
| `provider_type_count` | Distinct provider types |
| `states`, `provider_type_codes` | `string_agg(distinct …)` lists |

## provider_compliance_flags

**Grain:** one NPI seen in **any** of six lists (union universe, then left-join presence).
Answers a screening question in one lookup.

| Flag | Source |
|---|---|
| `is_enrolled_ffs` | `fct_provider_enrollment` |
| `can_order_refer` | `stg_cms__order_and_referring` |
| `has_opt_out_affidavit` | `stg_cms__opt_out_affidavits` |
| `is_revoked` | `stg_cms__revoked_medicare_providers_and_suppliers` |
| `is_otp_provider` | `stg_cms__opioid_treatment_program_providers` |
| `is_home_infusion_provider` | `stg_cms__home_infusion_therapy_providers` |

The universe is wider than `dim_provider`: an NPI can appear only on a status list.

## enrollments_by_state_type

**Grain:** `state_cd × provider_type_cd × provider_type_desc`. Counts: enrollments,
distinct providers, organization enrollments.

## Example queries

```sql
-- Screen one NPI across all six lists
select * from marts.provider_compliance_flags where npi = '1003879883';

-- Enrollment volume by state
select state_cd, sum(enrollment_count) as enrollments
from marts.enrollments_by_state_type group by 1 order by 2 desc limit 10;

-- All current enrollments for an NPI
select enrlmt_id, provider_type_desc, state_cd
from marts.fct_provider_enrollment where npi = '1003879883';

-- Organizations vs individuals
select is_organization, count(*) from marts.dim_provider group by 1;

History queries live in [Snapshots and History](Snapshots-and-History).

<!-- Snapshots-and-History.md -->
# Snapshots and History

## Why snapshots

CMS republishes full files with no per-row timestamps. Comparing successive loads is the
only way to observe change. A check-strategy snapshot on the enrollment fact builds SCD2
history from the second run onward.

## Configuration

`snapshots/snp_provider_enrollment.sql`:

| Setting | Value |
|---|---|
| `target_schema` | `snapshots` |
| `unique_key` | `enrollment_key` |
| `strategy` | `check` |
| `check_cols` | provider_type_cd/desc, state_cd, first/mdl/last/org name, multiple_npi_flag, pecos_asct_cntl_id |
| `hard_deletes` | `invalidate` (dbt ≥ 1.9) |

`hard_deletes='invalidate'` closes a record (`dbt_valid_to` set) when its enrollment key
disappears from the source file — an enrollment that ended. Snapshots run only on prod
refreshes, never on PRs.

## Metadata columns

| Column | Meaning |
|---|---|
| `dbt_scd_id` | Surrogate key for the version row |
| `dbt_updated_at` | When this version was recorded |
| `dbt_valid_from` | Version effective from |
| `dbt_valid_to` | Version effective until; NULL = current |

## Query patterns

```sql
-- Current state
select * from snapshots.snp_provider_enrollment where dbt_valid_to is null;

-- As-of a past date
select * from snapshots.snp_provider_enrollment
where dbt_valid_from <= date '2026-10-01'
  and (dbt_valid_to > date '2026-10-01' or dbt_valid_to is null);

-- Change timeline for one enrollment
select dbt_valid_from, dbt_valid_to, provider_type_desc, state_cd
from snapshots.snp_provider_enrollment
where enrollment_key = '<key>' order by dbt_valid_from;

-- Enrollments that ended (invalidated by hard deletes)
select enrollment_key, npi, dbt_valid_to
from snapshots.snp_provider_enrollment
where dbt_valid_to is not null
  and enrollment_key not in (
      select enrollment_key from snapshots.snp_provider_enrollment where dbt_valid_to is null);
```

## Durability caveat

Snapshot history lives in `data/cms.duckdb`, persisted through the Actions cache. Cache
eviction (10 GB LRU, or 7 days unused) resets history: the next run re-ingests fully and
snapshots restart. The daily cron keeps the cache warm, but this is convenience storage,
not a guarantee. For durable history, move prod state to S3/R2 or MotherDuck — see
[Operations](Operations) and [Warehouse Portability](Warehouse-Portability).

<!-- Data-Quality.md -->
# Data Quality

## Test matrix

| Check | Where | Mechanism | Severity |
|---|---|---|---|
| Key uniqueness / not-null | fact, dim, flags, anchor staging | `unique`, `not_null`, `dbt_utils.unique_combination_of_columns` | error |
| Referential integrity | `fct.npi → dim.npi` | `relationships` | error |
| NPI format (10 digits, numeric) | fact | singular test `tests/assert_valid_npi.sql` | error |
| Duplicate-NPI watchlist | Order and Referring staging | `unique` | warn |
| Source staleness | all 33 sources | `dbt source freshness`, cadence-derived thresholds | warn/error |

## Severity policy

Keys and referential integrity fail the build. The Order and Referring NPI uniqueness
check is a watchlist (warn): the dataset is NPI-grain by description, but a duplicate is
worth investigating rather than blocking a refresh. Source freshness errors do not block
the CI build (`continue-on-error`); upstream lateness is a signal about CMS, not about
this pipeline's correctness.

## Freshness thresholds

Derived per source from catalog `accrualPeriodicity`:
`warn_after = max(3, 1.5 × period)` days, `error_after = 3 × period` days.
Checked with `dbt source freshness`; output in `target/sources.json` (CI artifact).

## Singular NPI test

```sql
select npi from {{ ref('fct_provider_enrollment') }}
where npi is null or length(npi) != 10 or try_cast(npi as bigint) is null
```

Length + numeric only. A Luhn checksum validation is on the [Roadmap](Roadmap).

## Known gaps (honest)

- `try_cast` converts dirty non-key values to NULL silently; only key columns are guarded
  by `not_null`. Add column tests as marts consume new fields.
- No `accepted_values` tests on flags/codes yet; CMS code sets drift and would need
  maintenance. Candidate: `multiple_npi_flag` ∈ {Y, N}.
- Facility enrollment files are staged and key-tested where keys are known; cross-file
  union tests arrive with the union mart.

## Adding tests

| Target | Where to add |
|---|---|
| Staging column tests | `KNOWN_TESTS` in `ingest/generate_staging.py`, then regenerate |
| Mart tests | `models/marts/_marts.yml` |
| Cross-model assertions | `tests/*.sql` (singular) |

Run `dbt --profiles-dir . test --select <model>` locally before opening a PR.

<!-- CI-CD.md -->
# CI/CD

Workflows: `.github/workflows/refresh.yml` (prod) and `pr.yml` (PRs). Summary script:
`scripts/ci_summary.py`.

## Workflows

| | prod-refresh | pr-build |
|---|---|---|
| Trigger | cron `30 2 * * *` (08:00 IST daily) + manual dispatch | PR to `main` (ignores `**.md`, `LICENSE`) |
| Target | `prod` (`data/cms.duckdb`) | `ci` (`data/pr.duckdb`, prod attached read-only) |
| Selection | full `dbt build` (models, snapshots, tests) | `state:modified+`, snapshots excluded |
| State | restores **and saves** cache on success | restores only; never saves |
| Concurrency | `prod-refresh`, no cancel (serialize writers) | per-PR, cancel-in-progress |
| Timeout | 60 min | 45 min |

## Profiles / targets

| Target | Path | Attach |
|---|---|---|
| `dev` / `prod` | `data/cms.duckdb` (database `cms`) | — |
| `ci` | `data/pr.duckdb` (database `pr`) | `data/cms.duckdb` as `cms`, read-only |

Sources are defined with `database: cms`. In CI that resolves to the attached prod file;
modified models build into `pr`. Cross-database joins are native DuckDB.

## Cache state

| Path | Purpose |
|---|---|
| `data/cms.duckdb` | Warehouse + snapshot history |
| `ingest/registry.json` | Inventory for staging generation |
| `state/manifest.json` | Prod manifest for deferral |

Key: `cms-prod-state-<run_id>-<run_attempt>`; restore-keys prefix `cms-prod-state-`.
Save runs only after a fully green build, so a failed test run cannot poison tomorrow's
deferral baseline. PR jobs never save; the prod concurrency group prevents overlapping
writers.

## Deferral mechanics

On a cache hit, the PR job regenerates staging from the cached registry (no re-ingest)
and runs:

```bash
dbt build --target ci --select state:modified+ \
  --exclude resource_type:snapshot --defer --state state
```

Unmodified refs resolve to `cms.marts.*` / `cms.staging.*` in the attached prod file;
modified models and their downstream build into `pr.duckdb`. A PR touching only workflow
files selects nothing and exits green.

## Fallback

On a cache miss (first run or eviction), the PR job ingests fully, generates staging, and
runs `dbt build --target prod --exclude resource_type:snapshot` on the ephemeral runner.
The `ci` target is unusable in this case because its attach requires an existing prod
file. Job summary reports `full-fallback`.

## Bootstrap

Merge the workflows, then run **Actions → prod-refresh → Run workflow** once. That seeds
the cache; every PR after it defers.

## Artifacts

| Workflow | Artifact | Retention |
|---|---|---|
| prod | manifest, run_results, catalog, sources.json, index.html | 14 days |
| PR | manifest, run_results | 7 days |

Job summaries (ingest counts, build status table, failures) are written by
`scripts/ci_summary.py` to `$GITHUB_STEP_SUMMARY`.

<!-- Operations.md -->
# Operations

## Schedule

Daily at 02:30 UTC (08:00 IST). The fastest source refreshes semiweekly, so daily is
sufficient; snapshots capture change at each run. Manual refresh: **Actions →
prod-refresh → Run workflow**.

## Monitoring

| Signal | Where |
|---|---|
| Build/test status | Job summary (status table + failure list) |
| Ingest volume | Job summary (`N datasets · M rows`) |
| Source staleness | `target/sources.json` artifact; `dbt source freshness` |
| Failure alerts | GitHub notification settings (Actions failures email) |

Freshness errors are non-blocking by design. When a source trips `error_after`, check the
CMS dataset page for a published delay before treating it as a pipeline fault.

## State management

Prod state (warehouse, registry, manifest) persists through the Actions cache. Properties
to plan around:

- 10 GB per repo; entries evicted LRU. At 1–2 GB per entry, roughly 5–6 generations survive.
- Entries unused for 7 days are dropped. The daily cron keeps state warm.
- A cache miss costs a full re-ingest and **resets SCD2 history**. The pipeline recovers
  automatically; history continuity is the only loss.

### Recovery

| Situation | Action |
|---|---|
| Failed prod run | Fix, re-run (dispatch). State was not saved; yesterday's cache restores |
| Cache evicted | Next run re-ingests fully; snapshots restart. No manual step needed |
| Need prod manifest for local deferral | Download `dbt-prod-artifacts` (14-day retention), use `manifest.json` as `--state` |

## Durable state upgrade

When history continuity matters beyond a portfolio, replace cache steps with object
storage sync (S3/R2 via `aws s3 cp` / `rclone`) or move the prod target to MotherDuck
(`path: md:cms` + token secret). The dbt layer is unchanged; only the persistence steps
move. See [Warehouse Portability](Warehouse-Portability).

## Routine checks

- After CMS adds a dataset: confirm it appears in the next job summary's ingest count.
- After a CMS rename: expect a parse failure; follow [Troubleshooting](Troubleshooting).
- Monthly: review warn-severity test output (Order and Referring duplicates) for drift.

<!-- Troubleshooting.md -->
# Troubleshooting

## Symptom index

| Symptom | Likely cause | Fix |
|---|---|---|
| Parse error: missing `stg_cms__…` ref | CMS renamed a dataset; slug changed | Update `KNOWN_TESTS` + mart refs; regenerate |
| PR job runs `full-fallback` | No prod cache (first run or eviction) | Expected; bootstrap via manual prod run |
| `ci` target: attach file not found | Deferred path without prod cache | Fallback uses `--target prod`; check cache restore step |
| Ingest HTTP 403/429/timeout | CMS throttling or outage | Retries are built in; re-run dispatch later |
| CSV load error in logs | Bad/changed distribution URL | Automatic API fallback already ran; inspect if API also fails |
| Key `not_null` test fails | Dirty source value nulled by `try_cast` | Compare raw vs staging for the key; report upstream if persistent |
| `unique` warn on Order and Referring | Duplicate NPIs in source | Investigate; warn by design, does not block |
| NPI singular test fails | Non-10-digit or non-numeric NPI | Inspect raw rows; usually upstream data issue |
| Source freshness error | CMS missed its cycle | Non-blocking; check CMS page; see `sources.json` |
| Snapshot history reset | Cache eviction | Expected caveat; consider durable state upgrade |
| `dbt deps` network failure | Transient hub access | Re-run |
| PR build: "Nothing to do" | Only unmodified files changed | Expected green |
| `registry.json` missing locally | Generate ran before ingest | Run `python ingest/cms_ingest.py` first |
| Runner disk pressure | Warehouse + cache restore + artifacts | Standard runner has headroom; reduce artifact retention if needed |

## Detailed scenarios

### CMS renamed a dataset

Slugs derive from titles. A rename changes the staging model name, so hand-written mart
refs fail at parse time — deliberately loud. Steps:

1. Find the new title/slug in the job's ingest output or `registry.json`.
2. Update `KNOWN_TESTS` in `generate_staging.py` if the dataset had key tests.
3. Update any `ref('stg_cms__<old_slug>')` in marts.
4. Regenerate and build.

### First PR after merge runs full-fallback

The cache is seeded by the first successful prod run. Trigger
**Actions → prod-refresh → Run workflow** once; subsequent PRs defer.

### Investigating a try_cast null

```sql
select r."<RAW_COL>", s.<alias>
from raw."<slug>" r
join staging.stg_cms__<slug> s on s._loaded_at = r._loaded_at
where s.<alias> is null and r."<RAW_COL>" <> ''
limit 20;
```

If the raw value is genuinely malformed, document it; if the dictionary type is wrong,
adjust the generator's mapping for that column.

<!-- Design-Decisions.md -->
# Design Decisions

ADR-style records. Status is **Accepted** unless noted.

## ADR-001 — Runtime catalog discovery

**Context:** The Provider Enrollment tag covers 33 datasets and changes over time
(Revoked is a recent addition). Hardcoded UUID lists go stale.
**Decision:** Resolve the dataset list from `data.json` by `theme` on every run.
**Consequences:** Additions/retirements propagate automatically. A rename breaks mart
refs loudly at parse time, which is preferable to silent staleness.

## ADR-002 — DuckDB as default warehouse

**Context:** ~18M rows fits on a laptop; the project should be runnable without cloud
credentials.
**Decision:** dbt-duckdb with a single file; Spark/Databricks swap documented.
**Consequences:** Zero-infrastructure local runs; CI state is a file (see ADR-008).
Three SQL functions need attention when porting.

## ADR-003 — All-VARCHAR raw with lineage

**Context:** CMS publishes everything as strings; early typing loses source fidelity.
**Decision:** Raw keeps values exactly as published, plus `_dataset_uuid`, `_loaded_at`,
`_source_url`. Typing happens once, in staging.
**Consequences:** Raw is auditable against the source; staging is the single casting
boundary.

## ADR-004 — Generated staging from dictionaries

**Context:** 33 schemas, all string-typed, evolving independently.
**Decision:** Emit staging SQL, sources, and freshness from the registry + CMS data
dictionaries. Identifiers pinned to VARCHAR; `try_cast` elsewhere; key tests from a
curated map.
**Consequences:** Hand-written SQL is reserved for business logic. Generator changes
replace hand edits; `models/staging/` is gitignored.

## ADR-005 — CSV-first load, API fallback

**Context:** Paginating 3.7M rows at 5000/request is ~740 calls; CSV is one request.
**Decision:** Prefer the latest CSV distribution; fall back to the JSON API with
server-cap detection and 200k-row buffered inserts.
**Consequences:** Fast bulk loads; API path bounds memory; distribution selection must
pick the latest file for datasets with historical snapshots.

## ADR-006 — SCD2 via check-strategy snapshots

**Context:** Full-file republishes, no per-row timestamps.
**Decision:** Snapshot the enrollment fact on `enrollment_key`, check strategy,
`hard_deletes='invalidate'`. Prod runs only.
**Consequences:** History from the second run onward; ended enrollments are closed.
History continuity depends on state persistence (ADR-008).

## ADR-007 — Freshness from catalog metadata

**Context:** Cadences differ per dataset (semiweekly → quarterly).
**Decision:** Parse `accrualPeriodicity`; emit per-table warn/error thresholds.
**Consequences:** Freshness reflects each source's contract. Freshness errors are
non-blocking in CI; they describe upstream lateness, not pipeline correctness.

## ADR-008 — Cache-backed CI state, deferred PRs

**Context:** Runners are ephemeral; deferral and SCD2 need prior state; free plan has
no durable storage.
**Decision:** Persist warehouse + registry + manifest in Actions cache; save only on
green prod runs; PRs restore read-only and build `state:modified+` against an attached
prod file; cache miss degrades to a full build.
**Consequences:** Works on the free plan. Eviction resets history — documented caveat,
with S3/R2/MotherDuck as the upgrade path.

## ADR-009 — NPI-grain compliance flags mart

**Context:** Screening a provider means checking six separate lists.
**Decision:** Union the NPI universe across the six lists; left-join presence booleans.
**Consequences:** One lookup answers the screening question. Universe is wider than the
enrollment dimension; flags are presence-based, not status-history-based.

<!-- Warehouse-Portability.md -->
# Warehouse Portability

DuckDB is the default because the full topic fits on a laptop. The dbt layer is
adapter-agnostic apart from three functions; the ingestion load step is the main swap.

## What changes / what doesn't

| Component | Change |
|---|---|
| Marts SQL | Three functions (below); everything else unchanged |
| `profiles.yml` | Point at `dbt-spark` / `dbt-databricks` |
| `generate_staging.py` | `database` / `schema` values in the sources block |
| `cms_ingest.py` | Replace DuckDB load with a Spark write to Delta in a `raw` schema |
| Snapshots | Check strategy + `hard_deletes` work on Delta-backed Spark |
| CI deferral | On a warehouse, deferred refs resolve to prod schemas directly; no file attach |

## Function mapping

| Used here | Databricks / Spark 3.4+ | Older Spark |
|---|---|---|
| `split_part(s, d, i)` | `split_part` | `split(s, d)[i-1]` |
| `string_agg(distinct x, ', ')` | `array_join(collect_set(x), ', ')` | same |
| `try_cast(x as t)` | `try_cast` | `try_cast` (3.2+) |
| `length`, `row_number`, `nullif`, `trim` | native | native |

## Profiles example (Databricks)

```yaml
cms_provider_enrollment:
  target: prod
  outputs:
    prod:
      type: databricks
      catalog: cms
      schema: marts
      host: <workspace-host>
      http_path: <sql-warehouse-path>
      token: "{{ env_var('DATABRICKS_TOKEN') }}"
      threads: 8
```

Set the generator's source block to `database: cms`, `schema: raw` (or your catalog
equivalents). Regenerate staging after the change.

## Ingestion swap sketch

Keep discovery, distribution selection, retries, and registry logic. Replace the load:

```python
# instead of duckdb CTAS / buffered inserts:
df = spark.createDataFrame(rows)           # all string columns
(df.withColumn("_dataset_uuid", lit(uuid))
   .withColumn("_loaded_at", current_timestamp())
   .write.mode("overwrite")
   .saveAsTable(f"cms.raw.{slug}"))
```

For CSV distributions, `spark.read.csv(url, header=True)` with all-string schema preserves
the same raw contract. The registry and codegen are untouched.

## Deferral on a warehouse

Prod and PR runs target different schemas (or catalogs) on the same warehouse. Run PR
builds with `--defer --state <prod manifest>`; unmodified refs resolve to prod relations
natively. The DuckDB file-attach mechanism is specific to the local/CI file setup.

## MotherDuck option

For durable state without a lakehouse: prod target `path: md:cms` with a
`motherduck_token` secret. The dbt layer and CI selection logic are unchanged; the cache
steps for the warehouse file become unnecessary.

<!-- Glossary.md -->
# Glossary

## Domain

| Term | Meaning |
|---|---|
| NPI | National Provider Identifier; 10-digit identifier for healthcare providers |
| PECOS | Provider Enrollment, Chain and Ownership System; CMS system of record for Medicare enrollment |
| PECOS Associate Control ID | PECOS identifier linking related enrollment records (`PECOS_ASCT_CNTL_ID`) |
| Enrollment ID | CMS identifier for one enrollment record (`ENRLMT_ID`) |
| Provider type | CMS classification of a provider/supplier (code + description, e.g. `14-16` Obstetrics/Gynecology) |
| FFS | Fee-for-service (Original Medicare), as opposed to Medicare Advantage |
| MAC | Medicare Administrative Contractor; regional enrollment/claims processor |
| Revalidation | Periodic re-verification of enrollment; due-date and reassignment lists track it |
| Reassignment | A practitioner directing billing to a group practice |
| Opt-out | Practitioner affidavit to not participate in Medicare (2-year periods) |
| Revocation | CMS action ending enrollment, with a re-enrollment bar (42 CFR § 424.535) |
| Order and refer | Eligibility to order/refer Medicare-covered services |
| FISS | Fiscal Intermediary Shared System; attending/rendering physician list used in claims edits |
| L&T | Logging and Tracking; pending initial enrollment applications |
| OTP | Opioid Treatment Program (Medicare-enrolled) |
| Home infusion therapy | Medicare supplier category for home infusion providers |
| CCN | CMS Certification Number; facility identifier in enrollment files |
| CHOW | Change of Ownership |
| Taxonomy crosswalk | Mapping between NPPES taxonomy codes and CMS provider/supplier types |

## Engineering

| Term | Meaning |
|---|---|
| DCAT | Data Catalog Vocabulary; `data.json` is DCAT-US v3 |
| DKAN | Open-data platform behind data.cms.gov |
| Source freshness | dbt check that loaded data is recent enough per source contract |
| SCD2 | Slowly Changing Dimension type 2; versioned rows with valid-from/to |
| Snapshot (dbt) | Mechanism capturing SCD2 history over timestamp-less sources |
| `hard_deletes='invalidate'` | Snapshot setting closing records that disappear from source |
| Deferral | Resolving unmodified dbt refs to prod relations during PR builds |
| Slim CI | Building only `state:modified+` instead of the full DAG |
| Materialization | How dbt persists a model (view/table/snapshot) |
| Surrogate key | Hash key over natural key columns (`dbt_utils.generate_surrogate_key`) |
| Grain | What one row represents |
| httpfs | DuckDB extension for reading remote files |
| MotherDuck | Hosted DuckDB service; durable-state option |
| Registry | `ingest/registry.json`; discovered inventory driving codegen |

<!-- Contributing.md -->
# Contributing

## Rules

1. **Never hand-edit `models/staging/`.** It is generated and gitignored. Change
   `ingest/generate_staging.py` and regenerate.
2. **Raw is immutable in spirit.** Loads replace tables; no manual DML on `raw`.
3. **Typing happens once**, in staging. Downstream models consume typed columns.
4. **Ingestion changes are validated on the next prod run.** PR builds use the cached
   registry, so they exercise codegen and dbt logic, not new ingest behavior. Note ingest
   changes explicitly in the PR description.

## Workflow

```bash
git checkout -b feat/<short-name>
# make changes
python ingest/generate_staging.py        # if generator or registry changed
dbt --profiles-dir . build --select <changed>+   # local check
git push -u origin feat/<short-name>     # open PR; CI runs deferred build
```

PR CI builds `state:modified+` with deferral against the latest prod manifest. A green
PR means changed models and their downstream pass tests against prod data for everything
else.

## Adding a mart

1. Write SQL in `models/marts/`, referencing staging/intermediate models.
2. Document grain and keys in `models/marts/_marts.yml`; add `unique`/`not_null` on the
   key and `relationships` where a FK exists.
3. Add example queries to the [Data Model](Data-Model) wiki page.

## Adding tests

| Target | Location |
|---|---|
| Staging keys | `KNOWN_TESTS` in the generator |
| Mart columns | `_marts.yml` |
| Cross-model assertions | `tests/*.sql` |

## SQL conventions

Lowercase keywords and identifiers; CTEs named for their content (`source`, `ranked`,
`enrolled`); explicit column lists in final selects; window dedup via `row_number()` with
a deterministic ordering. Keep adapter-specific functions to the three listed in
[Warehouse Portability](Warehouse-Portability).

## Wiki

The wiki is a separate repo (`<project>.wiki.git`). Update the relevant page in the same
PR's description checklist; merge wiki edits alongside code so docs never lag behavior.

<!-- Roadmap.md -->
# Roadmap

## Done

| Item | Notes |
|---|---|
| Catalog-driven ingestion of all 33 Provider Enrollment datasets | CSV-first, API fallback |
| Generated staging + tests + freshness | Dictionary-driven typing |
| Enrollment fact, NPI dimension, compliance flags, state/type aggregate | [Data Model](Data-Model) |
| SCD2 snapshots with hard-delete invalidation | [Snapshots and History](Snapshots-and-History) |
| GitHub Actions: scheduled refresh + deferred PR builds | [CI/CD](CI-CD) |

## Planned

| Item | Value | Sketch |
|---|---|---|
| Revalidation mart | Due dates joined to reassignment chains | Join `stg_cms__revalidation_due_date_list` to reassignment staging on NPI/enrollment keys |
| Facility union mart | Cross-facility enrollment/ownership view | Union the six facility enrollment stagings with a `facility_type` discriminator |
| dbt exposures | Lineage to downstream consumers | Declare BI notebooks/dashboards as exposures |
| Durable CI state | History continuity beyond cache eviction | S3/R2 sync or MotherDuck prod target |
| NPI Luhn checksum test | Stronger identifier validation | Singular test implementing the NPI check digit |
| Docs on GitHub Pages | Published lineage/docs site | Deploy `dbt docs generate` output from prod workflow |
| Elementary observability | Test/run anomaly monitoring | Optional; evaluate against job summaries already in place |

Items are ordered by expected value. The revalidation mart is the natural next increment:
the staging models already exist, and the join keys are documented in the CMS dictionaries.

<!-- _Sidebar.md -->
**[Home](Home)**

**Run**
- [Getting Started](Getting-Started)
- [Operations](Operations)
- [Troubleshooting](Troubleshooting)

**Understand**
- [Architecture](Architecture)
- [Data Sources](Data-Sources)
- [Ingestion](Ingestion)
- [Staging Codegen](Staging-Codegen)
- [Data Model](Data-Model)
- [Snapshots and History](Snapshots-and-History)
- [Data Quality](Data-Quality)

**Build & Operate**
- [CI/CD](CI-CD)
- [Warehouse Portability](Warehouse-Portability)
- [Design Decisions](Design-Decisions)

**Project**
- [Contributing](Contributing)
- [Roadmap](Roadmap)
- [Glossary](Glossary)

<!-- _Footer.md -->
Data: [CMS](https://data.cms.gov) (U.S. public domain) · Code: MIT · Not affiliated with or endorsed by CMS · Built by Balu

## Publish

```bash
# 1. Enable the wiki: repo → Settings → Wikis → create the first page via the UI once
#    (GitHub only creates the wiki repo after initialization)
git clone https://github.com/<you>/cms-provider-enrollment-dbt.wiki.git
cd cms-provider-enrollment-dbt.wiki
# 2. Copy all 18 files above into this directory
git add .
git commit -m "docs: full project wiki"
git push
```

Two consistency notes: replace `<you>` everywhere before publishing, and keep the
registry example's `row_count` labeled illustrative (the actual count is whatever the
load records). When the revalidation mart lands, update Data-Model, Roadmap, and the
sidebar in the same change — the Contributing page makes that a stated rule.