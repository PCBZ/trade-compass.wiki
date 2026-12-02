# Data models

MongoDB holds eight collections, all owned by the API (`api/src/models.py`). The bot and the sync client never talk to the database directly.

| Collection | Written by | Read by | Shape |
|---|---|---|---|
| `holdings` | sync | bot | one document per position |
| `quotes` | sync | bot (`data_agent`) | one document per held symbol |
| `preferences` | user, through `PUT /preferences` and `/model` | bot | a single document |
| `fmp_cache` | bot | bot | one document per cached upstream response (the name is historical; it now holds EDGAR and other responses too) |
| `verdicts` | bot, scheduled sweeps only, through `PUT /decisions` | the paper-trading executor, through `GET /decisions` | one document per trading date, run and stock |
| `experiments` | the seed and the executor, through `/experiment` | the executor, the daily valuation | the current paper-trading experiment, plus retired ones |
| `paper_orders` | the executor, through `PUT /experiment/orders` | the executor, the daily valuation | one document per experiment and verdict acted on |
| `daily_reports` | the daily valuation, through `PUT /experiment/reports` | the bot's `/report` and report page | one document per experiment and trading day |

Every decision, scheduled or manual, is also logged with its full prompt and routed to BigQuery; see [Observability](Observability). That log is for evaluating the model. `verdicts` keeps only what a trade needs, from scheduled runs only, in a form the VM can read.

The original design had a `decisions` collection, and one may still exist in the cluster from that time. Nothing writes to it, and it is deliberately not reused: its documents lack the fields of the unique index below, so building that index there could fail and stop the API from starting.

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

`expires_at` marks logical freshness only. Entries are deliberately kept past it so a caller can serve a stale copy when an upstream is down, and a TTL index on `fetched_at` deletes them for real after 90 days.

## Verdict record

One holding's verdict from one scheduled push, kept as input for the paper-trading experiment. Stored in `verdicts`, served at `/decisions`.

| Field | Meaning |
|---|---|
| `symbol` | ticker, upper-case |
| `trade_date` | the US Eastern trading date, `YYYY-MM-DD`; a post-market verdict written after midnight UTC still belongs to that session |
| `run_type` | which push produced it: `pre_market`, `morning`, `noon`, `afternoon` or `post_market` |
| `verdict` | `BUY`, `HOLD`, `SELL` or `INSUFFICIENT_DATA` |
| `confidence` | `low`, `medium`, `medium-high` or `high` |
| `stop_loss`, `target_price` | the model's levels; empty when it gave none |
| `price` | the holding's market value divided by its quantity at the last sync; empty when either is missing |
| `thesis` | the model's reasoning |
| `decided_at` | when the verdict was produced, UTC |

**One per date, run and stock.** A unique index enforces it, and a write replaces the earlier record. Cloud Scheduler retries a push that was cut off, so a retried push overwrites rather than duplicates.

**Written as the sweep goes**, one holding at a time, so a push cut off by its deadline keeps the verdicts it finished. A failed analysis is stored as `INSUFFICIENT_DATA`, keeping one record per stock holding.

**Only scheduled pushes write.** `/decide` and `/portfolio` are questions, not instructions to trade, and store nothing.

**A failed write never affects the analysis.** It is logged at ERROR and the sweep moves on; it is not retried.

`GET /decisions` requires a date and can be narrowed to one run. Records are never deleted by the API.

## Experiment

The paper-trading experiment: its seed and its own cash. See [Paper trading](Paper-trading). Stored in `experiments`, served at `/experiment`.

| Field | Meaning |
|---|---|
| `experiment_id` | chosen by the seeder; `current` is reserved |
| `status` | `seeding` until the mirroring buys are recorded, then `active` |
| `seeded_on`, `seeded_at` | the US Eastern date of the seed, and when it started (UTC) |
| `seed_cash` | the real accounts' USD cash at the seed |
| `cash` | the experiment's own cash, worked out from the seed and the fills; starts at `seed_cash` |
| `spy_price` | SPY's price at the seed, the daily report's benchmark; empty if it could not be read |
| `positions` | one entry per real position at the seed, below |

Each position:

| Field | Meaning |
|---|---|
| `symbol`, `security_type`, `qty`, `price` | the real position at the seed; `price` is market value divided by quantity |
| `mirrored_qty` | whole shares bought in the simulated account |
| `fill_price`, `order_id` | the mirroring buy's average fill price and order |
| `note` | why it was not fully mirrored, for example another security type or a partial fill |

**One current experiment at a time.** Creating one while another is current is refused. Retiring keeps the old record under its own id, so earlier experiments stay readable.

The simulated account holds about USD 1M of play money, so `cash` is the experiment's own record and the account's balance is never used.

## Paper order

One verdict the executor acted on, and what came of it. Stored in `paper_orders`, served at `/experiment/orders`.

| Field | Meaning |
|---|---|
| `order_key` | `tc-{trade_date}-{run_type}-{SYMBOL}`, derived from the verdict; also the order's remark in OpenD |
| `experiment_id` | the experiment it belongs to |
| `trade_date`, `run_type`, `symbol`, `side`, `verdict_decided_at` | the verdict it acts on |
| `qty`, `price` | shares ordered, and the snapshot price they were sized on; `qty` is 0 when skipped or refused |
| `status` | `skipped`, `refused`, `waiting`, `sending`, `unsure` or `lost` when set by the executor, otherwise OpenD's own order status |
| `opend_order_id` | OpenD's order id |
| `dealt_qty`, `dealt_avg_price` | shares filled so far, and their average price |
| `fee` | the fee charged to the cash record: Moomoo Canada's rates on what filled ([Fees](Paper-trading#fees)) |
| `reason` | why it was skipped, refused or held back |

**At most one per verdict.** The key comes from the verdict, and the API rejects a key that does not match the record's own date, run and stock. Only the current experiment takes new orders.

**Positions and cash are derived from these records**, so they keep every fill.

## Daily report

One trading day's valuation of an experiment. Stored in `daily_reports`, served at `/experiment/reports`.

| Field | Meaning |
|---|---|
| `experiment_id`, `trade_date` | the experiment and the US Eastern trading date |
| `start_value` | where all three portfolios began: the mirrored shares at their fill prices, plus the seed cash |
| `verdicts`, `untouched`, `spy` | each portfolio's `value`, `day_return` and `total_return`; `spy` is empty without a SPY price |
| `cash` | the experiment's cash at the close |
| `max_drawdown` | the largest fall of the verdicts portfolio from a previous high so far, as a fraction (0 or negative) |
| `fills` | the day's filled orders: side, stock, shares, average price |
| `not_done` | the day's verdicts that led to no fill: side, stock, status, reason |
| `prices` | the closing prices used |
| `valued_at` | when it was valued, UTC |

Returns are fractions. The day return is against the previous report, or the start for the first one. **One per experiment and day**; a rerun replaces it. Only the current experiment takes new reports.

