# Architecture

Three deployable units share one database. The bot does the thinking, the API owns the data, and a small VM client feeds it positions from the brokerage.

```mermaid
flowchart TD
    User([Telegram])

    subgraph CR["GCP Cloud Run"]
        BOT["trade-compass-bot<br/>LangGraph agents<br/>Telegram webhook<br/>/push endpoint"]
        API["trade-compass-api<br/>FastAPI + Motor<br/>X-API-Key auth"]
    end

    subgraph GCE["GCP Compute Engine (e2-micro)"]
        VM["Moomoo OpenD<br/>sync/main.py via cron"]
    end

    DB[("MongoDB Atlas M0<br/>holdings, quotes, preferences, cache")]
    LOG[("Cloud Logging to BigQuery<br/>decision records")]
    SCHED["Cloud Scheduler<br/>5 jobs/day"]
    FMP["Financial Modeling Prep"]
    EDGAR["SEC EDGAR"]
    NEWS["Nasdaq RSS"]
    LLM["Gemini API"]

    User <-->|webhook| BOT
    SCHED -->|POST /push| BOT
    BOT --> FMP
    BOT --> EDGAR
    BOT --> NEWS
    BOT --> LLM
    BOT -->|JSON line per verdict| LOG
    BOT <-->|REST| API
    API <--> DB
    VM -->|POST /holdings + /quotes| API
```

| Unit | Runs on | Responsibility |
|---|---|---|
| `bot/` | Cloud Run | LangGraph agents, Telegram webhook, scheduled pushes |
| `api/` | Cloud Run | FastAPI data layer over MongoDB: holdings, quotes, preferences, cache |
| `sync/` | Compute Engine | Moomoo OpenD client; cron-driven position and quote push |

## Why it is split this way

- **The VM exists only because OpenD must run next to a logged-in brokerage session.** It cannot run on Cloud Run, so the VM is the one stateful, manually finished piece. Everything else is stateless and deployed by CI.
- **The bot never touches MongoDB.** It reads and writes through the API, so there is one place that knows the schema and one key (`X-API-Key`) guarding it.
- **Cloud Run scales to zero.** The first command after an idle period pays a cold start of a few seconds. Cost stays near zero between the five scheduled pushes.

## Technology stack

| Layer | Technology |
|---|---|
| Agent orchestration | LangGraph |
| LLM client | LangChain `ChatOpenAI`, pointed at Gemini's OpenAI-compatible endpoint |
| Telegram bot | python-telegram-bot, webhook mode |
| REST API | FastAPI with Motor (async MongoDB driver) |
| Brokerage sync | `futu-api` against Moomoo OpenD |
| Database | MongoDB Atlas M0 |
| Infrastructure | Terraform on GCP; GitHub Actions for CD |
| Decision log | Cloud Logging to BigQuery |

## Cost

Designed to run at roughly zero:

| Component | Cost |
|---|---|
| Cloud Run (bot and API) | scales to zero; personal usage fits the free allowance |
| Compute Engine e2-micro | GCP always-free tier |
| MongoDB Atlas M0 | free tier |
| Gemini API | free tier on the current key; see [Observed behaviour](Observed-behaviour#cost) for a paid estimate |
| Terraform state bucket | under a cent a month |

Small items that are not itemised or measured here: Secret Manager, Cloud Scheduler beyond its free jobs, and BigQuery storage for the decision log.

## Request paths

- **Interactive.** A Telegram message reaches `/webhook`. The bot runs a single-stock analysis (`/decide`) or a portfolio sweep (`/portfolio`) and replies.
- **Scheduled.** Cloud Scheduler POSTs to `/push` five times each weekday. The bot runs a portfolio sweep inside that request and sends the result to the configured chat. Because the sweep runs inside the request, it is bounded by Cloud Run's request timeout; see [Observed behaviour](Observed-behaviour).
- **Sync.** Cron on the VM pushes positions and an OpenD price snapshot to the API every five minutes during market hours.
