Resources and IAM

Create the topic, subscription and dead-letter topic: gcloud pubsub
topics create customer-events gcloud pubsub topics create
customer-events-dlq gcloud pubsub subscriptions create
customer-events-bq-worker –topic=customer-events

Create datasets: bq –location=US mk –dataset streaming_demo bq
–location=US mk –dataset streaming_staging

The GCS landing bucket in config must already exist and be in a location
compatible with the BigQuery datasets.

Runtime identity (recommended)

Use a dedicated service account per environment, not a human user. Grant
only: - Pub/Sub Subscriber on the input subscription. - Pub/Sub
Publisher on the dead-letter topic. - Storage Object Creator (and
required object metadata permissions) on landing bucket. - BigQuery Job
User on the project. - BigQuery Data Editor on the target and staging
datasets.

The sample worker creates the target table, so it needs table create
permission in the target dataset. For stricter separation, create tables
via IaC/deployment and remove runtime create permissions.

The publisher identity needs Pub/Sub Publisher on the input topic only.

Exactly-once and delivery semantics

This worker is designed for at-least-once delivery and idempotent
BigQuery writes: - event_id is the business deduplication key. -
BigQuery MERGE inserts only event_ids not already present. - Messages
are ACKed only after MERGE success. - A crash after MERGE but before ACK
can cause redelivery; MERGE prevents duplicate rows. - Invalid payloads
are sent to the DLQ before ACK.

This is not a claim of end-to-end exactly-once delivery. Keep event_id
stable across producer retries. If the producer creates a new event_id
for the same business event, the warehouse cannot recognize it as a
duplicate.

Operational considerations

-   This starter uses bounded pull batches and a 600-second ack
    deadline. Keep batch sizes small enough that GCS upload + BigQuery
    load + MERGE complete inside that deadline.
-   For long processing times, implement periodic lease extension and
    concurrency controls.
-   Configure a Pub/Sub dead-letter policy at the subscription as an
    additional safety net for repeated delivery failures; this
    application-level DLQ is specifically for malformed payloads
    detected by the worker.
-   Monitor oldest unacked message age, backlog, delivery attempts, DLQ
    volume, worker errors, BigQuery load/merge failures and end-to-end
    event latency.
-   For high throughput, autoscaling, complex transforms or low-latency
    streaming, prefer Dataflow (Apache Beam) with Pub/Sub and BigQuery
    sinks. For schema-compatible direct ingestion without custom
    validation/transforms, prefer a native BigQuery subscription.
-   Run the worker on a managed long-running compute platform (for
    example GKE or a suitable worker runtime). Cloud Shell is for
    development/smoke tests, not production.
