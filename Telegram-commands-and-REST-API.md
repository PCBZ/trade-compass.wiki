# Telegram commands and REST API

The README has the complete tables. Here is how the pieces fit.

## Telegram commands

| Command | Effect |
|---|---|
| `/decide TICKER` | full analysis of one stock |
| `/portfolio` | analyse every STOCK holding, then score concentration |
| `/model` | pick the preferred LLM |
| `/help`, `/start` | command list |

Telegram reaches the bot by webhook (`/webhook`), registered at the end of `deploy.sh`.

## Scheduled pushes

Cloud Scheduler POSTs `{"type": ...}` to `/push` on weekdays; the bot runs a portfolio sweep and sends the result to `TELEGRAM_CHAT_ID`.

| Type | ET | Cron (America/New_York) |
|---|---|---|
| `pre_market` | 9:25 | `25 9 * * 1-5` |
| `morning` | 11:00 | `0 11 * * 1-5` |
| `noon` | 12:30 | `30 12 * * 1-5` |
| `afternoon` | 2:30 pm | `30 14 * * 1-5` |
| `post_market` | 4:05 pm | `5 16 * * 1-5` |

Schedules are set in Eastern time, so they follow the market through daylight saving. They still fire on market holidays. The VM's position sync runs every 5 minutes from the open to the close, also judged in Eastern time, and skips holidays. Each job has an attempt deadline of 180 s. The sweep runs inside the request; see [Fallback and failure modes](Fallback-and-failure-modes) for what happens when it runs long.

## REST API

All routes require an `X-API-Key` header; interactive docs are at `/docs`.

| Resource | Methods | Caller | Purpose |
|---|---|---|---|
| `/holdings` | `GET`, `POST` | bot reads, sync writes | current positions; `POST` replaces the snapshot |
| `/quotes`, `/quotes/{symbol}` | `GET`, `POST` | `data_agent` reads, sync writes | OpenD price snapshot |
| `/preferences` | `GET`, `PUT` | bot | risk, sectors, position cap, model |
| `/cache` | `GET`, `PUT` | bot | cached upstream responses |
| `/decisions` | `GET`, `PUT` | bot writes, paper-trading executor reads (planned) | scheduled verdicts, one per date, run and stock; see [Data models](Data-models#verdict-record) |
| `/health` | `GET` | Cloud Run | liveness |

Pydantic models are in `api/src/models.py`.

`POST /holdings` and `POST /quotes` *replace* the snapshot rather than merging, so a sync that pushes a partial list drops the positions it omitted.
