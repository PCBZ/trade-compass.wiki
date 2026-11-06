# Observability

## The decision log

Every verdict is also written to stdout as **one flat JSON line**. Cloud Run parses a line that is entirely valid JSON into `jsonPayload`, so the record is structured in Cloud Logging. A log sink routes records with `event_type="decision"` for the bot service to BigQuery.

```
bot -> stdout JSON line -> Cloud Logging -> log sink -> BigQuery
```

| Piece | Detail |
|---|---|
| Emitter | `bot/src/tools/eval_log.py`, called once from `decision_agent` |
| Sink and dataset | defined in `terraform/bot/main.tf`; dataset `trade_compass_eval` |
| Table | `run_googleapis_com_stdout`, partitioned by `timestamp` |
| Filter | Cloud Run revision of the bot service, `jsonPayload.event_type="decision"` |

A record carries the flattened decision (`verdict`, `confidence`, `thesis`, `key_assumptions`, `stop_loss`, `target_price`) plus `ticker`, `ts`, `event_type` and the **full prompt**. The prompt holds the inputs (price, headlines, TTM figures, the user's position) as they were at that moment, which cannot be reconstructed later; that is why they are captured as decisions happen.

Failures are logged too: a failed analysis is recorded with the `Analysis failed: ...` thesis and whatever prompt was built before the failure. If capturing a record itself fails, the decision still goes out and a warning is logged with the exception type and ticker only, never the record.

## Retention and access

- Cloud Logging's `_Default` bucket keeps 30 days. The BigQuery table keeps what the sink has delivered.
- Sinks are not retroactive: records from before the sink existed are gone.
- The sink's writer identity needs `roles/bigquery.dataEditor` on the dataset. Without it the sink fails silently, so this grant is part of the Terraform.
- **The prompt contains the user's positions.** The dataset is private to the GCP project; treat it like the database.

Query with an explicit project, since `bq` may default to a different one:

```bash
bq query --project_id=<project> --use_legacy_sql=false 'SELECT ... FROM trade_compass_eval.run_googleapis_com_stdout WHERE timestamp >= ...'
```

## What is not logged

| Missing | Consequence |
|---|---|
| Which model answered | slowness and errors cannot be attributed to a model |
| Per-call latency | only whole-request latency (from Cloud Run request logs) is available |
| Token counts, including thinking tokens | cost can only be estimated |
| Fallback activity | the "answered by fallback model" and "model failed" warnings do not appear in Cloud Logging, so how often the fallback saved a call is unknown |

These were noticed while measuring the Gemini switch ([Observed behaviour](Observed-behaviour)). Adding `model_answered` and `latency_ms` to the record is a small change that would close the first two gaps; it has not been done.

## Other signals

- **Cloud Run request logs** give `/push` latency and status (`200`, `504`).
- **Cloud Scheduler** shows the last attempt's status per job.
- **Sync health** has no signal at all today; see [Known limits](Known-limits).
