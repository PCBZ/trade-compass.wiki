# Data models

MongoDB holds four collections, all owned by the API (`api/src/models.py`). The bot and the sync client never talk to the database directly.

| Collection | Written by | Read by | Shape |
|---|---|---|---|
| `holdings` | sync | bot | one document per position |
| `quotes` | sync | bot (`data_agent`) | one document per held symbol |
| `preferences` | user, through `PUT /preferences` and `/model` | bot | a single document |
| `fmp_cache` | bot | bot | one document per cached upstream response (the name is historical; it now holds EDGAR and other responses too) |

Decisions are **not** stored in MongoDB. They are logged and routed to BigQuery; see [Observability](Observability). The original design had a `decisions` collection, and one may still exist in the cluster from that time; nothing writes to it.

## Holding

One position as the brokerage reports it. `POST /holdings` replaces the whole snapshot, so the collection always mirrors the latest sync.

| Field | Notes |
|---|---|
| `symbol` | ticker |
| `name` | company name |
| `qty` | shares held |
| `avg_cost` | average cost per share; the real cost basis (OpenD's `cost_price` is 0 on cash accounts) |
| `market_value` | current value in the position's currency |
| `security_type` | `STOCK`, `ETF`, `FUND`, `BOND`, `WARRANT`, `FUTURE` or `NONE`; only `STOCK` is analysed by `/portfolio` |
| `currency` | default `USD` |
| `account` | account label, for example a cash or registered account |
| `updated_at` | last sync, UTC |

## Quote

A live market snapshot pushed by the sync client from OpenD. It exists because FMP's free tier refuses most symbols, while OpenD covers every holding.

Fields: `symbol`, `name`, `current_price`, `fifty_two_week_high`, `fifty_two_week_low`, `market_cap`, `volume`, `change_pct`, `pe_ratio`, `pe_ttm_ratio`, `pb_ratio`, `eps`, `net_asset_per_share`, `updated_at`. Everything except `symbol` and `updated_at` is optional: OpenD leaves fields unset when they do not apply, for example an ETF has no PE or PB.

## Preferences

| Field | Default | Meaning |
|---|---|---|
| `risk_tolerance` | `medium` | `low`, `medium` or `high` |
| `sectors` | empty | sectors of interest |
| `max_position_size` | `0.1` | largest single position as a fraction of the portfolio |
| `llm_model` | empty | preferred model, set by `/model`; empty means the configured default |

These feed the decision prompt and the concentration-risk check. See [Configuration](Configuration).

## Cache entry

A cached upstream response shared across Cloud Run instances.

| Field | Meaning |
|---|---|
| `key` | the request, for example a profile or key-metrics query for one symbol |
| `payload` | the response, stored verbatim |
| `fetched_at` | when it was retrieved |
| `expires_at` | when it stops being *fresh* |

The bot scales to zero, so an in-process cache would almost never hit: pushes are far apart and each request asks about a different symbol. This collection is the shared memory instead.

`expires_at` marks logical freshness only. Entries are deliberately kept past it so a caller can serve a stale copy when an upstream is down, and a TTL index on `fetched_at` deletes them for real after 90 days. Per-source freshness windows are listed in [Data sources](Data-sources#caching).
