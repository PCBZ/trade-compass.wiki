# Configuration

The [README](https://github.com/PCBZ/trade-compass#configuration) is the canonical reference for the full tables. This page is the short version plus the reasoning.

## Environment

| Variable | Used by | Notes |
|---|---|---|
| `GCP_PROJECT_ID` | `deploy.sh` | root `.env` |
| `API_URL`, `API_KEY` | bot, sync | written by `deploy.sh` |
| `MONGODB_URI` | api | from the Atlas module |
| `FMP_API_KEY` | bot | Financial Modeling Prep |
| `GEMINI_API_KEY` | bot | Gemini API; see [Secrets](Secrets) and [LLM provider](LLM-provider) |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | bot | BotFather; push destination |
| `SEC_CONTACT` | bot | contact email; EDGAR returns `403` without one |
| `OPEND_HOST`, `OPEND_PORT` | sync | default `127.0.0.1:11111` |

In production these come from [Secrets](Secrets), not from `.env`. `bot/.env` is for local runs and for `deploy.sh`.

## `bot/src/config.json`

Holds two things:

- `llm_base_url`: the OpenAI-compatible endpoint the client calls.
- `llm_models`: the selectable models. Each has `id`, `name`, `description` and `default`. Exactly one entry must be `"default": true`. List order is the fallback order after the preferred model.

`/model` builds its keyboard from this list, so adding a model here makes it selectable with no other change. `id` must be a valid Gemini model code.

## Preferences

Stored through the API and read by the bot on every analysis:

| Field | Meaning |
|---|---|
| `risk_tolerance` | `low`, `medium`, `high`; goes into the prompt |
| `sectors` | sectors of interest; goes into the prompt |
| `max_position_size` | position cap as a fraction of the portfolio, default `0.1`; used by the concentration check and stated in the prompt |
| `llm_model` | preferred model, set by `/model` |

They are changed with `PUT /preferences`.
