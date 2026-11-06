# Observed behaviour

Measured after the switch to Gemini (release v1.0.2, live from 2026-10-28 18:07 UTC) against the OpenRouter release before it (2026-10-18 to 2026-10-28). Sources: Cloud Run request logs and the decision records in BigQuery, read on 2026-11-05. Small samples; read the trends, not the decimals.

## Response time

`POST /push` is a full portfolio sweep, so its latency is the sum of its LLM calls.

| | OpenRouter | Gemini |
|---|---|---|
| Sweeps | 38 | 32 |
| Median | 149 s | **241 s** |
| p90 | 271 s | 300 s |
| Over 180 s | 12 | **18** |
| Cut off by Cloud Run's 300 s limit (`504`) | 3 (8%) | **15 (47%)** |

It improved over time. The first days were the worst, and by early November the median was back near 150 s:

| Date | Sweeps | `504`s | Median |
|---|---|---|---|
| 2026-10-28 (partial) | 2 | 2 | 300 s |
| 2026-10-29 | 5 | 3 | 300 s |
| 2026-10-30 | 5 | 2 | 237 s |
| 2026-11-02 | 5 | 4 | 300 s |
| 2026-11-03 | 5 | 0 | 156 s |
| 2026-11-04 | 5 | 2 | 143 s |
| 2026-11-05 | 5 | 2 | 159 s |

A sweep cut off at 300 s records fewer decisions: 24 and 22 on the two worst days, against 35 normally.

A single call varies a lot. In ad-hoc probes with the same prompt, `gemini-3.8-flash` took between 5 and 51 seconds, `gemini-3.6-flash` 4 to 17, and `gemini-3.1-flash-lite` 1 to 12. Too few runs to rank the models.

## Errors

| | Count |
|---|---|
| Decisions logged after the switch | 190 |
| `Analysis failed: 503 ... high demand` (every model in the chain failed) | 13 (6.8%) |
| `INSUFFICIENT_DATA` chosen by the model | 4 |

- Before the switch there were no failed analyses in the six trading days from 2026-10-20 to 2026-10-27 (209 decisions).
- Ten of the thirteen failures fell on 2026-11-03, a day Gemini was busy across all three models.
- The four model-chosen `INSUFFICIENT_DATA` verdicts cited missing price or news. One asserted that a held company had been acquired and was no longer listed, which contradicts the data it was given: the model's older training knowledge overrode the prompt.

Not visible: how often the fallback rescued a call, and which model answered. See [Observability](Observability).

## Cost

- **Actual: $0.** The key is on the free tier.
- **If it were paid:** an average prompt is about 2,200 characters (roughly 750 tokens with the schema) and the visible answer about 200 tokens. Thinking tokens are billed as output and are not logged; assuming 500 to 2,000 of them, a call costs about $0.003 to $0.008. At roughly 25 decisions a day that is about **$3 to $7 a month**, and about $6 to $14 after the 2027-01-01 price change. This is an estimate, and the thinking-token assumption dominates it.
