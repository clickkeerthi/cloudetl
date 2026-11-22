Pub/Sub -> BigQuery (Python pull worker)

What this use case implements

Pub/Sub topic -> Python pull worker -> validate/normalize -> GCS NDJSON
batch landing -> BigQuery staging load job -> idempotent BigQuery MERGE
-> ACK.

Malformed messages are sent to a dead-letter topic before the original
message is ACKed.

This implementation is intentionally different from a native BigQuery
subscription: it uses Python so you can add custom validation,
transformations, enrichment and routing. For schema-compatible no-code
ingestion, a native BigQuery subscription is simpler. For
high-throughput managed stream processing, consider Dataflow/Apache
Beam.

Folder structure

pubsub_to_bigquery.txt Python pull worker publish_sample_events.txt
Sample publisher config/dev.yaml DEV configuration config/qa.yaml QA
template config/prod.yaml PROD template sample_data/events.jsonl Sample
events sql/verify_queries.sql.txt BigQuery verification queries
DEPLOYMENT_AND_IAM.md IAM and operations notes requirements.txt Python
dependencies

1. APIs and resources

Set your DEV project: gcloud config set project
project-5967f285-2cf3-4932-895

Enable APIs: gcloud services enable pubsub.googleapis.com
bigquery.googleapis.com storage.googleapis.com

Create resources (run once): gcloud pubsub topics create customer-events
gcloud pubsub topics create customer-events-dlq gcloud pubsub
subscriptions create customer-events-bq-worker –topic=customer-events bq
–location=US mk –dataset streaming_demo bq –location=US mk –dataset
streaming_staging

DEV config reuses your existing bucket:
project-5967f285-2cf3-4932-895-sales-demo Confirm it exists and that it
is in US/multi-region US. The BigQuery datasets and bucket must use
compatible locations.

2. Authentication and permissions

For a local/Cloud Shell learning run: gcloud auth application-default
login

The signed-in identity needs the resource-level roles described in
DEPLOYMENT_AND_IAM.md. Do not use Owner or Editor for the runtime
identity. In production, use a dedicated service account attached to the
runtime environment and Workload Identity where suitable.

3. Install

python3 -m venv .venv source .venv/bin/activate python -m pip install
–upgrade pip pip install -r requirements.txt

4. Publish sample events

python3 publish_sample_events.txt –env dev –input
sample_data/events.jsonl

The sample event_id values are stable. Re-publishing the same sample
file is useful for testing deduplication.

5. Run the worker

One-batch smoke test: python3 pubsub_to_bigquery.txt –env dev
–max-batches 1

Continuous polling worker: python3 pubsub_to_bigquery.txt –env dev

Stop continuous mode with Ctrl+C.

The worker pulls up to batch_size messages, validates them, writes valid
events to a run-specific GCS NDJSON object, loads that object into a
run-specific BigQuery staging table, MERGEs by event_id, then ACKs. If
processing fails, valid messages remain unacked and Pub/Sub can
redeliver them.

6. Verify

Use the SQL in sql/verify_queries.sql.txt. Replace YOUR_PROJECT_ID with
your project ID.

Expected initial sample count: 3 unique event_ids. Re-publish the same
sample and process another batch: the target should remain at 3 rows
because MERGE deduplicates by event_id.

7. DEV -> QA -> PROD

No Python code changes are required. Update config/qa.yaml and
config/prod.yaml with: - the target project ID - environment-specific
topic/subscription/DLQ names - globally unique GCS bucket - BigQuery
datasets - location and batch sizing

Create resources and grant environment-specific service account
permissions separately. Use GitHub Actions or another CI/CD system to
test and promote the same code artifact. Protect PROD with approval
gates. Never commit credentials or secrets.

8. Important production notes

This is a production-oriented starter pattern, not a turnkey enterprise
streaming platform. It uses at-least-once Pub/Sub delivery with
idempotent BigQuery MERGE. Keep event_id stable at the producer. It has
bounded batches and extends the ACK deadline once before processing; for
large batches or long-running operations, add periodic lease extension,
concurrency limits, backpressure and shutdown draining.

For true production high-volume streaming, Dataflow is usually the
stronger managed choice. For simple direct ingestion, use the native
BigQuery subscription. This Python worker is useful when you need custom
code and want to learn/own the processing logic.

Add infrastructure-as-code, alert policies, dashboards, automated tests,
retention, schema evolution controls, and a replay/runbook process
before production go-live.
