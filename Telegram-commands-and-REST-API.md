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

## Scheduled calls

Cloud Scheduler calls the bot on weekdays. A push runs a portfolio sweep and sends the result to `TELEGRAM_CHAT_ID`; the report sends the paper-trading experiment's day (see [Paper trading](Paper-trading#the-daily-report)).

| Job | Route | ET | Cron (America/New_York) |
|---|---|---|---|
| `pre_market` | `POST /push` | 9:25 | `25 9 * * 1-5` |
| `morning` | `POST /push` | 11:00 | `0 11 * * 1-5` |
| `noon` | `POST /push` | 12:30 | `30 12 * * 1-5` |
| `afternoon` | `POST /push` | 2:30 pm | `30 14 * * 1-5` |
| `post_market` | `POST /push` | 4:05 pm | `5 16 * * 1-5` |
| report | `POST /report` | 4:30 pm | `30 16 * * 1-5` |

A push sends `{"type": ...}` with the job's name. Schedules are set in Eastern time, so they follow the market through daylight saving. They still fire on market holidays. The VM's position sync runs every 5 minutes from the open to the close, also judged in Eastern time, and skips holidays.

**Deadlines.** A push's attempt deadline is 1800 s, the Scheduler's maximum, and equal to the bot's request timeout, so the Scheduler does not give up on a sweep that is still running. The sweep runs inside the request; see [Fallback and failure modes](Fallback-and-failure-modes). The report only reads and sends one record, so its deadline is 60 s.

**Only Cloud Scheduler can call them.** The bot is public, because Telegram's webhook has to reach it, so Cloud Run checks no caller. Instead, each job signs its call with a Google ID token for a service account of its own, `trade-compass-scheduler`, which has no roles. Before any work, `/push` and `/report` check:

- the token's signature, expiry and issuer;
- that it was issued for this service (a fixed audience, `trade-compass-bot-scheduled`);
- that it belongs to the Scheduler account, matched on its unique ID rather than its email.

A call with no token or an invalid one gets a 401, and a valid token from another account gets a 403. Nothing is read, analysed or sent. The webhook, `/health` and the report page are not affected.

To call `/push` by hand, for example in the live test, mint a token as the Scheduler account. This needs Service Account Token Creator on that account:

```
gcloud auth print-identity-token \
  --impersonate-service-account=trade-compass-scheduler@PROJECT.iam.gserviceaccount.com \
  --audiences=trade-compass-bot-scheduled
```

## Bot routes

| Route | Caller | Purpose |
|---|---|---|
| `POST /webhook` | Telegram | the commands above |
| `POST /push` | Cloud Scheduler, signed | scheduled sweep |
| `POST /report` | Cloud Scheduler, signed | the paper-trading daily summary |
| `GET /reports/{experiment}/{date}?sig=` | anyone with the signed link | the full report page; 404 on a bad link |
| `GET /health` | Cloud Run | liveness |

## REST API

All routes require an `X-API-Key` header; interactive docs are at `/docs`.

| Resource | Methods | Caller | Purpose |
|---|---|---|---|
| `/holdings` | `GET`, `POST` | bot reads, sync writes | current positions; `POST` replaces the snapshot |
| `/quotes`, `/quotes/{symbol}` | `GET`, `POST` | `data_agent` reads, sync writes | OpenD price snapshot |
| `/preferences` | `GET`, `PUT` | bot | risk, sectors, position cap, model |
| `/cache` | `GET`, `PUT` | bot | cached upstream responses |
| `/decisions` | `GET`, `PUT` | bot writes, paper-trading executor reads | scheduled verdicts, one per date, run and stock; see [Data models](Data-models#verdict-record) |
| `/experiment` | `GET`, `POST`, `PUT` | seed, executor, daily valuation | the current paper-trading experiment; see [Data models](Data-models#experiment) |
| `/experiment/retire` | `POST` | seed (`--new`) | retire the current experiment, keeping its record |
| `/experiment/orders` | `GET`, `PUT` | executor, daily valuation | one record per verdict acted on; see [Data models](Data-models#paper-order) |
| `/experiment/reports` | `GET`, `PUT` | daily valuation writes, bot reads | one valuation per day; see [Data models](Data-models#daily-report) |
| `/health` | `GET` | Cloud Run | liveness |

Pydantic models are in `api/src/models.py`.

`POST /holdings` and `POST /quotes` *replace* the snapshot rather than merging, so a sync that pushes a partial list drops the positions it omitted.
