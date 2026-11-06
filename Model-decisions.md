# Model decisions

Why the LLM layer looks the way it does.

## Leaving OpenRouter's free models

The decision step originally ran on OpenRouter `:free` models. Two problems:

- The free pool is shared by every OpenRouter user, so it answers `429` without warning when it saturates.
- The daily cap is 50 requests unless the account holds 10 or more credits (then 1000). The bot makes dozens of calls a day, so the low cap is close to the limit.

## Choosing Gemini

- Google's Gemini Developer API has a free tier that covers the Flash and Flash-Lite models, so the cost stays at zero.
- The OpenAI-compatible endpoint means the existing LangChain client keeps working; the change is configuration, not new code.
- The free tier on the Developer API is separate from Vertex AI, where no standing free tier was found. Vertex is the better fit if the prompts ever need a no-training guarantee, at a price.

### Privacy trade-off

On the free tier, Google may use prompts and responses to improve its products. The prompts contain position data (weight, shares, cost basis, unrealised P&L). The paid tier does not use content that way. This was accepted knowingly: the same data was already leaving to a third-party model provider before, and the project is a personal tool. If that changes, the options are paying for the Developer API or moving to Vertex AI.

## Choosing the default

`gemini-3.8-flash` is the default, with 3.6 Flash and 3.1 Flash-Lite behind it.

After the switch, `3.8-flash` showed the most variable response time and occasional `503` high-demand errors. The data cannot attribute slowness to a particular model, because the log does not record which model answered (see [Observability](Observability)). Occasional `503`s are normal and the fallback exists for them, so the default was kept rather than changed on thin evidence.

## What does not matter much

- **Price.** The free tier is free for all three models. On the paid tier, 3.8 Flash and 3.6 Flash cost the same, and both double on 2027-01-01 (input from $0.75 to $1.50 and output from $3.75 to $7.50 per million tokens). Flash-Lite is cheaper.
- **Thinking tokens.** They are billed as output on the paid tier and are not logged, which is the main uncertainty in any cost estimate.

## What it cannot tell us

Whether a verdict is *correct*. There are no labels, and the corpus is too short to see outcomes. Comparing models offline can show reliability, consistency and speed, not whether a BUY makes money. See [Observability](Observability) for what is recorded.
