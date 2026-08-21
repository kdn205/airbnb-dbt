# Airflow CSV-to-ELT pipeline

`dags/airbnb_csv_to_elt.py` orchestrates the prepared files under
`../db-airbnb/`:

1. Validate each CSV header and every row width.
2. Upload each file to `gs://airbnb-raw-bucket/<table>/<table>.csv`.
3. Load each object into `airbnb-485004.raw_data.<table>` in BigQuery.
4. Run the existing dbt project to build staging views and analytics tables.

The five input files and their columns are the contract documented in the
project [README](../README.md). The raw BigQuery tables are replaced on each
successful run, so rerunning a logical date is idempotent.

## Local setup

Airflow supports Python 3.10-3.12 for the version below; use Python 3.11 for
this repository because the dbt dependencies are not compatible with Python
3.14. From the repository root:

```bash
python3.11 -m venv .airflow-venv
source .airflow-venv/bin/activate
python -m pip install --upgrade pip
python -m pip install \
  "apache-airflow==2.10.5" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.10.5/constraints-3.11.txt"
python -m pip install -r etl-airbnb/requirements.txt
python -m pip install -r data-stream-gcs/elt/requirements.txt
```

Initialize the local Airflow metadata database and create an administrator:

```bash
export AIRFLOW_HOME="$PWD/etl-airbnb/.airflow"
airflow db migrate
airflow users create \
  --username admin \
  --firstname Airflow \
  --lastname Admin \
  --role Admin \
  --email admin@example.com
```

Set up the Google connection using Application Default Credentials (ADC):

```bash
gcloud auth application-default login
airflow connections add google_cloud_default \
  --conn-type google_cloud_platform \
  --conn-extra '{"project":"airbnb-485004"}'
```

The DAG defaults match the checked-in project. Override them when workers use
different mount points or cloud resources:

| Variable | Default |
| --- | --- |
| `AIRBNB_DATA_DIR` | `<repository>/db-airbnb` |
| `AIRBNB_GCS_BUCKET` | `airbnb-raw-bucket` |
| `AIRBNB_GCP_PROJECT` | `airbnb-485004` |
| `AIRBNB_BQ_LOCATION` | `asia-southeast1` |
| `AIRFLOW_GCP_CONN_ID` | `google_cloud_default` |
| `AIRBNB_DBT_PROJECT_DIR` | `<repository>/data-stream-gcs/elt/airbnb_pipeline` |
| `AIRBNB_DBT_PROFILES_DIR` | `<repository>/data-stream-gcs/elt/dbt` |
| `AIRBNB_DBT_PROFILE` | `airbnb_dbt` |
| `AIRBNB_DBT_BIN` | `dbt` |

The checked-in dbt project declares the profile name `airbnb_pipeline` while
the checked-in profiles file uses `airbnb_dbt`. The DAG passes the profile
explicitly; set `AIRBNB_DBT_PROFILE=airbnb_pipeline` if the profiles file is
renamed to match the project.

Run the scheduler and webserver in separate shells:

```bash
export AIRFLOW_HOME="$PWD/etl-airbnb/.airflow"
airflow scheduler
airflow webserver --port 8080
```

Enable `airbnb_csv_to_elt` in the Airflow UI, or with the CLI:

```bash
airflow dags unpause airbnb_csv_to_elt
airflow dags trigger airbnb_csv_to_elt
```

The Airflow worker must be able to read the CSV directory and execute the
`dbt` binary. In a distributed deployment, mount `db-airbnb/` and the dbt
project/profile directories at the same paths on workers, or set the path
environment variables above.
