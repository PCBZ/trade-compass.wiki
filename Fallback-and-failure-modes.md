# Fallback and failure modes

`decision_agent` calls `ainvoke_with_fallback` in `bot/src/tools/llm.py`. It tries the preferred model, then every other configured model in file order, and raises the last error only if all of them fail.

## What it covers

It covers calls that **raise an exception**. Retrying the same model is usually pointless: an exhausted free-tier quota stays exhausted until it resets, and a retired model answers `404` forever. Another model's quota is what is likely to work right now.

| Status | Meaning | Whose problem | What happens |
|---|---|---|---|
| `429` | rate or quota limit hit | us | next model is tried |
| `503` | "model is currently experiencing high demand" | Gemini | the client retries twice on its own, then the next model is tried |
| `404` | model retired or unavailable | config | next model is tried |
| `402` | billing: prepaid balance is zero | account | every model fails; see [LLM provider](LLM-provider#free-tier-and-billing-tier) |
| `504` | Cloud Run cut the request at its 1800 s limit | duration | not an LLM error; see below |

A `503` is transient and normal. It becomes visible to the user only when every model in the chain returns it.

## When everything fails

`decision_agent` catches the exception and returns a decision instead of failing the run:

- `verdict` is `INSUFFICIENT_DATA`, `confidence` is `low`
- `thesis` is `Analysis failed: <error>`, so the error text is in the delivered message and in the decision log

The model can also choose `INSUFFICIENT_DATA` itself, when the price or news is missing. Telling the two apart means reading the thesis: only the first starts with "Analysis failed".

## What it does not cover

**A call that succeeds slowly is not a failure**, so it never falls through. There is deliberately no per-call timeout: if a model takes 50 seconds, the run waits. The consequences chain together:

1. A portfolio sweep runs holdings one after another inside the `/push` request.
2. Cloud Run's request limit for the bot is 1800 s, and Cloud Scheduler's attempt deadline for `/push` matches it. It was 300 s until the slower Gemini models cut every push on 2026-11-09 off before its message was sent.
3. A sweep slow enough to pass 1800 s is cut off and Cloud Run answers `504`. Holdings not yet reached get no decision that run, but the verdicts finished before it are already stored.

Adding a timeout that treats slowness as failure is a small change in `ainvoke_with_fallback`; it was considered and left out on purpose.
