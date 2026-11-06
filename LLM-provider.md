# LLM provider

The bot calls the **Gemini API** through its OpenAI-compatible endpoint. The client is still LangChain's `ChatOpenAI`; only the base URL and the key differ from a stock OpenAI setup, so there is no Google-specific SDK in the bot.

| Setting | Where | Value |
|---|---|---|
| Endpoint | `llm_base_url` in `bot/src/config.json` | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| API key | `GEMINI_API_KEY` | see [Secrets](Secrets) |
| Temperature | `bot/src/tools/llm.py` | 0.2, for consistent analysis |
| Output | `with_structured_output(DecisionOutput)` | function calling |

## Models

Defined in `bot/src/config.json`. Exactly one entry has `"default": true`, and the rest are the fallback order.

| Order | Model | Role |
|---|---|---|
| 1 | `gemini-3.8-flash` | default |
| 2 | `gemini-3.6-flash` | first fallback |
| 3 | `gemini-3.1-flash-lite` | last fallback; fastest, lighter reasoning |

`/model` in Telegram lets the user pick a preferred model, saved as the `llm_model` preference. The preferred model is tried first and the others follow in file order. See [Fallback and failure modes](Fallback-and-failure-modes).

## Structured output

Gemini's compatibility endpoint accepts the `DecisionOutput` schema (optional numbers and enum strings) through function calling on all three models. Structured output guarantees the shape of the response, not that its content is sound; see [Analysis pipeline](Analysis-pipeline#the-decision-schema).

## Free tier and billing tier

The key in use belongs to a Google project on the **free tier**, which costs nothing. Two things are worth knowing:

- **Tier is set by the project, not the key.** A project linked to a billing account inherits that account's paid tier, and free-tier quota no longer applies.
- **A prepaid billing account at zero balance returns `402`** for every key in every project linked to it, until credits are added. The error text is "Your prepayment credits are depleted". It looks like a code problem but is a billing one.

For a free-tier key, create it in a project with no billing account linked. The API Keys page in Google AI Studio shows each key's project and its billing tier.

## Testing

`bot/tests/test_gemini.py` is a live integration test that needs a real key in `bot/.env`. It calls the default model once and checks that a valid `DecisionOutput` comes back. It calls the client directly, so it does not exercise the fallback, and it has no timeout: a slow model looks like a hung test.
