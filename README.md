# Airbnb Data Engineering Pipeline

An educational batch ELT project that prepares Airbnb listing data, exports it
from PostgreSQL to Google Cloud Storage (GCS), and models it in BigQuery with
dbt. The final warehouse uses a small star schema for room, host, location,
date, pricing, review, occupancy, and estimated-revenue analysis.

The repository contains working data-preparation, PostgreSQL extraction, GCS
upload, Airflow orchestration, and dbt transformation modules. PostgreSQL table
creation/loading remains a manual prerequisite; the Airflow DAG automates the
CSV-to-GCS-to-BigQuery-to-dbt handoff.

## Architecture

```mermaid
flowchart LR
    A[Airbnb_Open_Data.csv] --> B[data_form.ipynb]
    B --> C[db-airbnb CSV tables]
    C --> D[Airflow DAG]
    D --> E[(Google Cloud Storage)]
    E --> F[(BigQuery raw_data)]
    F --> G[dbt staging views]
    G --> H[dbt dimensions and fact table]
```

The main flow is:

1. Normalize the source CSV into five relational CSV files with the notebook.
2. Load those files into matching tables in a local PostgreSQL database when
   the legacy PostgreSQL export path is needed.
3. Use Airflow to validate each prepared CSV and upload it to GCS.
4. Use the same DAG to load each GCS object into the BigQuery `raw_data`
   dataset.
5. Run dbt from the DAG to clean the raw tables and build analytics tables.

## Project Structure

```text
.
|-- Airbnb_Open_Data.csv       # Primary source used by the preparation notebook
|-- listings.csv               # Supplemental detailed listing data
|-- calendar.csv               # Supplemental listing availability/pricing data
|-- reviews.csv                # Supplemental review-level data
|-- data_form.ipynb            # Source cleanup and relational table generation
|-- db-airbnb/                 # Generated CSVs shaped like database tables
|   |-- hosts.csv
|   |-- locations.csv
|   |-- pricing.csv
|   |-- review_stats.csv
|   `-- rooms.csv
|-- data-stream-gcs/           # PostgreSQL-to-GCS ingestion module
|   |-- config.py
|   |-- extract.py
|   |-- upload.py
|   |-- main.py
|   |-- requirements.txt
|   `-- elt/
|       |-- dbt/profiles.yml   # Local BigQuery profile
|       |-- requirements.txt
|       `-- airbnb_pipeline/   # dbt project
|           |-- dbt_project.yml
|           |-- macros/
|           `-- models/
|               |-- staging/
|               `-- core/
|-- etl-airbnb/                 # Airflow DAG, requirements, and setup guide
|   |-- dags/airbnb_csv_to_elt.py
|   |-- requirements.txt
|   `-- README.md
|-- key / key.pub               # Unused key pair; see Security Notes
|-- requirements.txt           # Pinned analytics and dbt dependencies
`-- .python-version            # Currently declares Python 3.14
```

Generated dbt artifacts under `target/`, installed/internal dbt packages, local
virtual environments, cache directories, and log files are not application
modules.

## Module Reference

### 1. Data preparation

[`data_form.ipynb`](data_form.ipynb) reads `Airbnb_Open_Data.csv` and performs
the initial normalization:

- removes the mostly empty `license` column;
- standardizes column names to lowercase snake case;
- creates a distinct location lookup and assigns `location_id` values;
- converts room year, minimum-night, and availability fields to nullable
  integers;
- converts host verification values to booleans;
- strips currency symbols and commas from price and service-fee values;
- converts review dates and numeric review fields to useful data types; and
- writes five files to `db-airbnb/`.

The generated `pricing.effective_from` value is the date on which the notebook
cell is run. Run the notebook from the repository root because its paths are
relative to that directory.

### 2. Relational export data

The `db-airbnb/` directory is the contract between notebook preparation and the
local PostgreSQL database.

| File | Key | Purpose |
| --- | --- | --- |
| `hosts.csv` | `host_id` | Host identity, verification, and listing count |
| `locations.csv` | `location_id` | Neighborhood, coordinates, country, and country code |
| `rooms.csv` | `room_id` | Listing details and links to host and location |
| `pricing.csv` | `pricing_id` | Room price, service fee, and effective date |
| `review_stats.csv` | `room_id` | Aggregated review count, date, frequency, and rating |

The repository does not include PostgreSQL DDL or a CSV-loading script. Create
tables named `hosts`, `locations`, `rooms`, `pricing`, and `review_stats` with
columns matching these headers before running ingestion.

### 3. PostgreSQL-to-GCS ingestion

The `data-stream-gcs/` Python module performs one full in-memory extract per
table.

| File | Responsibility |
| --- | --- |
| [`config.py`](data-stream-gcs/config.py) | PostgreSQL connection values, GCS bucket name, and selected tables |
| [`extract.py`](data-stream-gcs/extract.py) | Opens PostgreSQL, runs `SELECT * FROM <table>`, and returns a DataFrame |
| [`upload.py`](data-stream-gcs/upload.py) | Serializes a DataFrame to CSV and uploads it with the GCS client |
| [`main.py`](data-stream-gcs/main.py) | Loops over configured tables and coordinates extraction and upload |
| [`requirements.txt`](data-stream-gcs/requirements.txt) | Python, PostgreSQL, GCS, and dbt dependencies for this module |

The checked-in configuration connects to:

| Setting | Current value |
| --- | --- |
| PostgreSQL host and port | `localhost:5432` |
| PostgreSQL database | `airbnb-db` |
| PostgreSQL user | `postgres` |
| PostgreSQL password | `PG_PASSWORD` environment variable |
| GCS bucket | `airbnb-raw-bucket` |

Each table is uploaded to
`gs://airbnb-raw-bucket/<table>/<table>.csv`. Uploading the same table again
replaces the object at that path.

`TABLES` currently enables `hosts`, `rooms`, `locations`, and `pricing`.
`review_stats` is commented out even though the dbt project expects it; enable
it in `config.py` when the table is available in PostgreSQL.

### 4. Airflow orchestration

[`etl-airbnb/dags/airbnb_csv_to_elt.py`](etl-airbnb/dags/airbnb_csv_to_elt.py)
automates the prepared-CSV ELT path. For each table it validates the header
and row shape, uploads `db-airbnb/<table>.csv` to
`gs://airbnb-raw-bucket/<table>/<table>.csv`, and replaces the matching
`airbnb-485004.raw_data.<table>` table. After all five raw loads succeed, the
DAG runs `dbt build` for the existing project.

See [`etl-airbnb/README.md`](etl-airbnb/README.md) for Airflow installation,
Google connection setup, worker path requirements, and environment-variable
overrides. Credentials are supplied through ADC and Airflow connections; none
are stored in the DAG.

### 5. dbt project configuration

[`dbt_project.yml`](data-stream-gcs/elt/airbnb_pipeline/dbt_project.yml) defines
the `airbnb_pipeline` project:

- staging models are BigQuery views in the profile's default dataset,
  currently `staging_data`;
- core models are BigQuery tables in `analytics_airbnb`;
- dimension models carry the `dimension` tag; and
- the fact model carries the `fact` tag.

[`profiles.yml`](data-stream-gcs/elt/dbt/profiles.yml) contains OAuth-based
`dev` and `prod` BigQuery outputs for project `airbnb-485004`, region
`asia-southeast1`, and dataset `staging_data`.

[`generate_schema_name.sql`](data-stream-gcs/elt/airbnb_pipeline/macros/generate_schema_name.sql)
overrides dbt's default schema naming. A custom schema is used exactly as
written, so core models land in `analytics_airbnb` instead of a prefixed schema.

### 6. Staging models

All staging models select from BigQuery sources in
`airbnb-485004.raw_data`, add `_loaded_at`, and materialize as views.

| Model | Main transformations |
| --- | --- |
| `stg_hosts` | Trims host names and defaults verification/count values |
| `stg_locations` | Trims text, uppercases country codes, and removes missing coordinates |
| `stg_rooms` | Trims listing fields and defaults nights, availability, and booking flags |
| `stg_pricing` | Casts money/date fields and keeps positive, non-null prices |
| `stg_review_stats` | Casts review fields and replaces missing metrics with zero |

[`models/staging/schema.yml`](data-stream-gcs/elt/airbnb_pipeline/models/staging/schema.yml)
declares the five raw sources and tests primary keys, required fields, and
relationships among staged rooms, hosts, locations, prices, and reviews.

### 7. Core warehouse models

Core models materialize as tables and form a star schema.

| Model | Grain and purpose |
| --- | --- |
| `dim_hosts` | One row per host with verification and listing count |
| `dim_location` | One row per location with neighborhood and coordinates |
| `dim_room` | One row per room with accommodation and booking attributes |
| `dim_time` | One row per date from 2015-01-01 across a 5,844-day date spine |
| `fact_room_performance` | One row per room with its latest price and review metrics |

The fact model calculates:

- `occupancy_days` as `365 - availability_365`;
- `estimated_revenue` as `price * occupancy_days`;
- current price by taking the latest `effective_from` row per room; and
- `date_id` from the pricing effective date, falling back to the current date.

These occupancy and revenue values are estimates based on unavailable days;
they are not booking-transaction measures.

[`models/core/schema.yml`](data-stream-gcs/elt/airbnb_pipeline/models/core/schema.yml)
documents the intended dimensions, fact columns, and relationship tests.

### 8. Supporting configuration and placeholders

| Path | Purpose |
| --- | --- |
| `requirements.txt` | Pinned pandas, BigQuery, dbt, logging, YAML, and scheduling packages; it does not include the PostgreSQL or GCS clients |
| `data-stream-gcs/requirements.txt` | Unpinned packages needed by the PostgreSQL-to-GCS module, plus dbt |
| `data-stream-gcs/elt/requirements.txt` | Minimal dbt Core and BigQuery adapter installation |
| `analyses/` | Empty dbt analysis placeholder |
| `seeds/` | Empty dbt seed placeholder |
| `snapshots/` | Empty dbt snapshot placeholder |
| `tests/` | Empty dbt singular-test placeholder; generic tests live in the schema YAML files |
| `etl-airbnb/` | Airflow DAG and setup documentation |

The nested dbt README is the generated starter text; this root README is the
project-level source of truth.

## Data Inventory

The row counts below are the records currently present in the checked-in CSVs.

| Data file | Rows | Columns | Role |
| --- | ---: | ---: | --- |
| `Airbnb_Open_Data.csv` | 102,599 | 26 | Primary notebook input |
| `listings.csv` | 5,151 | 79 | Supplemental listing extract; only inspected at the end of the notebook |
| `calendar.csv` | 1,880,115 | 7 | Supplemental availability data; not used by the pipeline |
| `reviews.csv` | 324,317 | 6 | Supplemental review-level data; not used by the pipeline |
| `db-airbnb/hosts.csv` | 102,058 | 4 | PostgreSQL host-table input |
| `db-airbnb/locations.csv` | 67,441 | 7 | PostgreSQL location-table input |
| `db-airbnb/rooms.csv` | 102,058 | 11 | PostgreSQL room-table input |
| `db-airbnb/pricing.csv` | 102,058 | 5 | PostgreSQL pricing-table input |
| `db-airbnb/review_stats.csv` | 102,058 | 5 | PostgreSQL review-table input |

## Prerequisites

- Python 3.10 or 3.11. These versions match the existing environments and are
  safer for the pinned dbt 1.7 dependencies than the currently declared Python
  3.14 in `.python-version`.
- PostgreSQL running locally with the `airbnb-db` database and expected tables.
- A Google Cloud project with permission to write to the configured GCS bucket
  and create/read BigQuery objects.
- Google Cloud Application Default Credentials (ADC).
- The GCS bucket `airbnb-raw-bucket`.
- BigQuery datasets `raw_data`, `staging_data`, and `analytics_airbnb` in
  `asia-southeast1`.

## Setup and Run

### 1. Create a Python environment

From the repository root:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r data-stream-gcs/requirements.txt
```

Install Jupyter separately when regenerating the relational CSV files:

```bash
python -m pip install jupyter
jupyter notebook data_form.ipynb
```

Run the notebook cells in order from the repository root. They overwrite the
CSV files under `db-airbnb/`.

### 2. Prepare PostgreSQL

Create and populate `airbnb-db` so the table and column names match the five
files under `db-airbnb/`. Then expose the database password only for the process
that runs ingestion:

```bash
export PG_PASSWORD='your-postgres-password'
```

### 3. Authenticate to Google Cloud

```bash
gcloud auth application-default login
gcloud config set project airbnb-485004
```

### 4. Upload PostgreSQL tables to GCS (legacy Python path)

```bash
cd data-stream-gcs
python main.py
```

The current implementation loads a whole table into memory before uploading
it. For significantly larger tables, replace this with chunked extraction or a
database-native export.

### 5. Run the Airflow ELT DAG

The DAG replaces the former manual GCS-to-BigQuery handoff and runs dbt after
all raw tables are loaded. Follow [`etl-airbnb/README.md`](etl-airbnb/README.md)
for installation and Airflow connection setup, then trigger it with:

```bash
export AIRFLOW_HOME="$PWD/etl-airbnb/.airflow"
airflow dags unpause airbnb_csv_to_elt
airflow dags trigger airbnb_csv_to_elt
```

### 6. Configure and run dbt manually

There is a checked-in profile-name mismatch: `dbt_project.yml` requests
`airbnb_pipeline`, while `elt/dbt/profiles.yml` currently defines
`airbnb_dbt`. Before running dbt, rename the top-level key in `profiles.yml` to
`airbnb_pipeline` or change the project's `profile` value to `airbnb_dbt`.

Then run:

```bash
cd data-stream-gcs/elt/airbnb_pipeline
dbt debug --profiles-dir ../dbt
dbt build --profiles-dir ../dbt
```

Useful narrower commands are:

```bash
dbt run --select staging --profiles-dir ../dbt
dbt run --select tag:dimension --profiles-dir ../dbt
dbt run --select tag:fact --profiles-dir ../dbt
dbt test --profiles-dir ../dbt
```

## Known Gaps

- PostgreSQL table creation and CSV loading are manual.
- The Airflow DAG assumes the five prepared CSVs and existing BigQuery datasets
  are available; it does not create the source PostgreSQL tables or GCP bucket.
- `review_stats` is disabled in the Python table list but required by dbt.
- The dbt project and profile names do not currently match.
- The core schema file declares sources named `dim_host`, `dim_room`, and
  others, while the built model names include `dim_hosts`; it also spells the
  source schema `analytis_airbnb` instead of `analytics_airbnb`. These source
  declarations do not currently document/test the generated core models as
  intended.
- There are no Python unit tests, custom dbt singular tests, or CI workflow.
- `.python-version` declares 3.14, while the checked-in environments/notebook
  metadata use Python 3.10 or 3.11.

## Security Notes

- Do not commit PostgreSQL passwords, Google service-account JSON files, or
  other credentials. Use `PG_PASSWORD` and ADC.
- The root-level `key` and `key.pub` files are not referenced by the pipeline.
  Treat private-key material as sensitive, remove it from version control, and
  rotate it if it has ever been used.
- Local virtual environments and generated dbt artifacts should remain
  untracked; recreate them from requirements instead of sharing them.
