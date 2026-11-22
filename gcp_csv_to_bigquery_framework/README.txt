CSV -> BigQuery framework: setup and run guide

1. What this pipeline does

Local CSV -> Cloud Storage immutable landing object -> BigQuery
run-specific staging table -> SQL validation + transformations ->
curated BigQuery MERGE.

Transformations: - Trim names and combine first_name + last_name into
full_name. - Normalize email to lowercase. - Normalize region to
uppercase. - Parse signup_date from YYYY-MM-DD or MM/DD/YYYY into
BigQuery DATE. - Deduplicate each customer_id using latest
source_updated_at. - MERGE by customer_id; unchanged records are not
rewritten (record_hash).

The staging table and GCS landing object are retained for audit/replay.
Add lifecycle policies to the bucket and retention/cleanup automation
for staging tables in production.

2. Folder contents

load_csv_to_bq.txt Python source (run directly with python3)
config/dev.yaml DEV configuration config/qa.yaml QA configuration
template config/prod.yaml PROD configuration template
sample_data/customers.csv requirements.txt sql/rls_example.sql.txt
Optional row-level security example sql/cls_policy_tags.md Column-level
security setup notes

3. GCP resources and APIs

For DEV, this example uses the existing project:
project-5967f285-2cf3-4932-895

The DEV config expects: - GCS bucket:
project-5967f285-2cf3-4932-895-sales-demo - BigQuery dataset:
customer_demo - BigQuery staging dataset: customer_staging - BigQuery
location: US

Run in Cloud Shell:

gcloud config set project project-5967f285-2cf3-4932-895

gcloud services enable bigquery.googleapis.com storage.googleapis.com

Create datasets (if they do not exist): bq –location=US mk –dataset
customer_demo bq –location=US mk –dataset customer_staging

The bucket already exists based on the earlier exercise. Confirm: gcloud
storage ls gs://project-5967f285-2cf3-4932-895-sales-demo/

4. Authentication and IAM

Cloud Shell normally uses the signed-in user’s credentials for gcloud
commands. Python client libraries use Application Default Credentials.
In Cloud Shell, run:

gcloud auth application-default login

If prompted, complete browser authentication.

For a production deployment, do not use a human user’s credentials.
Attach a dedicated runtime service account to Cloud Run, Composer, or
the execution environment and grant only the required permissions.

Typical permissions (scope them to the relevant resources): - Storage
object creator on the landing bucket (storage.objects.create). -
BigQuery Job User on the job execution project
(roles/bigquery.jobUser). - BigQuery Data Editor on the staging and
target datasets (roles/bigquery.dataEditor). - Dataset/table metadata
read permissions as needed.

Avoid Project Editor/Owner for runtime identities. Separate deployment
permissions from runtime permissions. If the same project hosts bucket
and datasets, keep permissions resource-scoped where possible.

5. Install dependencies

From the folder containing this README:

python3 -m venv .venv source .venv/bin/activate python -m pip install
–upgrade pip pip install -r requirements.txt

If using Cloud Shell, upload/extract this package into a folder, then cd
into it.

6. Run DEV

python3 load_csv_to_bq.txt –env dev –input sample_data/customers.csv

Optional stable run ID: python3 load_csv_to_bq.txt –env dev –input
sample_data/customers.csv –run-id dev_customers_20261122_01

Run the same file twice to test idempotency. The target should contain
one row per customer_id, not duplicate rows. A new run-specific staging
table and landing object are created each time.

7. Verify in BigQuery

SELECT customer_id, full_name, email, region, signup_date,
source_updated_at FROM
project-5967f285-2cf3-4932-895.customer_demo.customers ORDER BY
customer_id;

SELECT COUNT(*) AS customer_count FROM
project-5967f285-2cf3-4932-895.customer_demo.customers;

Expected initial count: 5.

Inspect staging tables: SELECT table_name FROM
project-5967f285-2cf3-4932-895.customer_staging.INFORMATION_SCHEMA.TABLES
ORDER BY creation_time DESC;

8. Promote DEV -> QA -> PROD

Do not change Python code between environments. Change only config and
runtime identity.

1.  Create separate QA and PROD projects (recommended) or isolated
    datasets/buckets.
2.  Edit config/qa.yaml and config/prod.yaml with their project IDs,
    bucket names, dataset names and locations.
3.  Create the bucket and datasets in each environment. Bucket and
    BigQuery dataset locations must be compatible; this example uses US
    for both.
4.  Grant the QA/PROD runtime service account the resource-scoped
    permissions listed above.
5.  Run: python3 load_csv_to_bq.txt –env qa –input
    sample_data/customers.csv python3 load_csv_to_bq.txt –env prod
    –input sample_data/customers.csv
6.  Promote code through source control and CI/CD; protect PROD with
    approvals. Do not store credentials or secrets in YAML or source
    control.

9. Security: RLS and CLS

RLS example is in sql/rls_example.sql.txt. Replace the example group
emails with real Google Groups and apply only after validating the
region-to-group mapping.

For CLS, use BigQuery policy tags (Data Catalog taxonomy). See
sql/cls_policy_tags.md. Policy tags require taxonomy creation and IAM
grants to the relevant groups. Do not assume that hiding a column in a
dashboard is equivalent to column-level security.

Important: RLS/CLS are separate security controls. Apply least-privilege
dataset/table IAM as well. Test access using representative user
identities before production rollout.

10. Production hardening checklist

-   Put code in Git; use pull requests and protected branches.
-   Use separate projects and service accounts for DEV/QA/PROD.
-   Use Secret Manager only for actual secrets; do not put secrets in
    YAML.
-   Add Cloud Logging/Monitoring dashboards and alert policies for
    failures, duration, input row count, rejected rows and stale data.
-   Add a control/audit table with run_id, source URI, row counts,
    status, job IDs and timestamps.
-   Add a quarantine/reject path instead of silently dropping invalid
    records.
-   Define source contract/schema versioning and backward-compatibility
    rules.
-   Configure GCS lifecycle management and staging-table retention.
-   Consider CMEK, VPC Service Controls, audit log retention and data
    residency where required.
-   For large files, prefer GCS-to-BigQuery load jobs over reading CSV
    into Python memory.
-   For very large or complex transformations, keep transformations in
    BigQuery SQL or use Dataflow/Spark where justified.

11. Known scope of this starter

This is a strong learning and project starter, not a fully managed
enterprise platform. It validates the CSV header and required fields,
fails before MERGE on invalid keys/dates, and keeps run-specific
staging. For a high-volume production service, add a reject table,
central run-control table, alerting, deployment automation, schema
compatibility tests, and operational ownership/runbooks before go-live.
