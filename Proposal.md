# trade-compass — US Stock Investment Decision System
## Design Document

---

## Overview

trade-compass is a personal investment decision assistant built on top of OpenClaw. The goal is not to aggregate financial data, but to deliver a clear, actionable verdict on any given stock: **Buy, Hold, or Sell** — with reasoning.

Holdings are automatically synced from the user's Futu brokerage account via Futu OpenD, eliminating manual portfolio maintenance.

---

## System Architecture

```mermaid
flowchart TD
    subgraph GCP VM e2-micro
        OD[Futu OpenD\nport 11111]
        Sync[Sync Script\nPython]
        OD --> Sync
    end

    subgraph MongoDB Atlas
        H[(holdings)]
        D[(decisions)]
        P[(preferences)]
    end

    subgraph GCP Cloud Run
        API[REST API Service]
        OC[OpenClaw Agent\nexisting]
    end

    Sync -->|POST holdings| API
    API --- H & D & P
    OC -->|GET holdings / decisions| API
    OC <-->|Telegram| User([User])
```

---

## Components

| Component | Responsibility | Location |
|-----------|---------------|----------|
| Futu OpenD | Exposes real-time brokerage positions | GCP VM (e2-micro, free tier) |
| Sync script | Periodically pushes holdings snapshots to database | GCP VM (same as OpenD) |
| MongoDB Atlas | Persistent storage | MongoDB cloud (free tier, 512MB) |
| REST API | Single gateway into MongoDB — read and write | GCP Cloud Run (new service) |
| OpenClaw | AI reasoning, analysis, Telegram interaction | GCP Cloud Run (existing) |

**Why GCP VM for OpenD:**
Futu OpenD is a persistent daemon that requires a one-time manual login (Futu account + 2FA). A VM stays running indefinitely after login, whereas Cloud Run is stateless and would require re-authentication on every container restart.

**Data flow principle:**
- Sync script → **write only** (holdings snapshots)
- OpenClaw → **read only** (holdings + decision history)
- OpenClaw never touches the database directly; all access goes through the REST API

---

## Repository Structure

```
trade-compass/
  ├── api/        # REST API (Cloud Run)
  ├── sync/       # Futu OpenD sync script (GCP VM)
  └── agents/     # AGENTS.md — OpenClaw persona & commands
```

OpenClaw itself is a separate platform (`OpenClaw_Docker` repo). trade-compass plugs into it — AGENTS.md is deployed into OpenClaw's workspace, and the REST API is called by OpenClaw via `web.fetch`.

---

## REST API Endpoints

| Method | Endpoint | Caller | Purpose |
|--------|----------|--------|---------|
| GET | `/holdings` | OpenClaw | Fetch current positions for analysis |
| POST | `/holdings` | Sync script | Push latest holdings snapshot |
| GET | `/decisions` | OpenClaw | Retrieve decision history for review |
| POST | `/decisions` | Sync script | Persist a confirmed BUY/HOLD/SELL record |
| GET | `/preferences` | OpenClaw | Read user preferences |
| PUT | `/preferences` | One-time setup | Write user preference configuration |

---

## Data Models

### `holdings`
```json
{
  "synced_at": "2026-05-08T09:25:00Z",
  "positions": [
    {
      "ticker": "NVDA",
      "qty": 100,
      "cost_price": 650.00,
      "market_price": 892.00,
      "unrealized_pl": 24200.00,
      "unrealized_pl_ratio": 0.372
    }
  ]
}
```

### `decisions`
```json
{
  "ticker": "NVDA",
  "date": "2026-05-08",
  "verdict": "BUY",
  "confidence": "medium-high",
  "thesis": "Blackwell supply ramp + cloud capex upcycle",
  "key_assumptions": [
    "Blackwell shipments on track",
    "China export restrictions stabilize"
  ],
  "stop_loss": 820.00,
  "target_price": 1024.00
}
```

### `preferences`
```json
{
  "style": "growth",
  "horizon": "medium",
  "risk": "moderate"
}
```

---

## Decision Framework: Five-Dimension Scorecard

Every analysis runs through the same framework for consistency and traceability:

| Dimension | What is evaluated | Data source |
|-----------|------------------|-------------|
| Valuation | P/E vs historical average vs peers | Yahoo Finance |
| Growth | Revenue / EPS trajectory | Yahoo Finance Financials |
| Quality | Gross margin, free cash flow, moat | Yahoo Finance / SEC EDGAR |
| Sentiment | Analyst ratings, price targets, news tone | Yahoo Finance / Brave Search |
| Timing | 52-week price position, recent trend | Yahoo Finance |

Weights are dynamically adjusted based on user preferences.

---

## User-Facing Features

### `/decide <TICKER>` — Single Stock Decision
Fetches Yahoo Finance fundamentals + recent news → runs five-dimension scoring → outputs:
- Scorecard with per-dimension ratings
- BUY / HOLD / SELL verdict with confidence level
- Supporting thesis (2-3 sentences)
- Stop-loss reference and analyst price target range
- Variables to monitor going forward

### `/choose <TICKER1> <TICKER2>` — Comparative Selection
Evaluates both stocks under the same framework and delivers a relative recommendation — not two independent reports, but a direct answer to "which one is better right now and why."

### `/portfolio` — Holdings Review
Reads real Futu positions from REST API → analyzes each holding → outputs:
- Per-position verdict (add / hold / trim)
- Sector concentration risk
- Overall portfolio health summary

### Daily Brief — Automated Push
A cron job on the GCP VM fires before market open (9:25 AM ET) and triggers OpenClaw via the Gateway API to check:
- Any holdings reporting earnings today?
- Any price moves > 3%?
- Any material news?

Pushes to Telegram only when there is something actionable. Silent otherwise.

---

## Thesis Tracking

OpenClaw stores the reasoning behind every decision. On follow-up, it compares the original assumptions against current reality.

```mermaid
flowchart LR
    A[Decision made\nThesis stored in DB] -->|Time passes| B[User asks:\nDoes the thesis still hold?]
    B --> C[OpenClaw reads\nhistoric thesis]
    C --> D[Fetches current data]
    D --> E{Compare}
    E -->|Assumptions intact| F[✅ Maintain position]
    E -->|Partially changed| G[⚠️ Reassess sizing]
    E -->|Thesis broken| H[📕 Consider exit]
```

---

## User Preferences (One-Time Setup)

Collected on first interaction, stored in MongoDB, applied to every subsequent analysis:

| Preference | Options |
|------------|---------|
| Investment style | Value / Growth / Blend |
| Holding horizon | Short-term < 3mo / Medium 3–12mo / Long-term > 1yr |
| Risk tolerance | Conservative / Moderate / Aggressive |

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| AI agent & Telegram bot | OpenClaw (existing, Cloud Run) |
| LLM | Claude / GPT-4 / Gemini via OpenRouter |
| Market data | Yahoo Finance (web.fetch), Brave Search |
| Brokerage integration | Futu OpenD + Python sync script (GCP VM) |
| Database | MongoDB Atlas (free tier, 512MB) |
| REST API | GCP Cloud Run (new service) |
| Agent memory & state | Cloudflare R2 (OpenClaw native, unchanged) |

---

## Open Questions

- REST API language: Node.js or Python (align with sync script)?
- Sync script frequency: every 5 minutes / market hours only / once before open?
- Daily brief trigger: cron on GCP VM calling OpenClaw Gateway API?
- Decision write path: automatic after each `/decide`, or only on user confirmation?