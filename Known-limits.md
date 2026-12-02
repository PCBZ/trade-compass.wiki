# Known limits

Things that are true today and are not bugs to be surprised by. Each is either a deliberate trade-off or a known gap.

## Data

- **FMP's free tier serves a fixed allowlist of symbols.** Everything else answers `402`, and a nonexistent symbol looks the same. A restricted symbol still gets analysed through the OpenD price and EDGAR statements, but loses the FMP-only ratios. See [Data sources](Data-sources).
- **Headlines are best-effort.** A holding with no genuinely related coverage gets none rather than unrelated ones.
- **Non-stock positions are skipped** by `/portfolio` (ETFs, funds, bonds, warrants). `/decide` on an ETF ticker still works.

## LLM

- **Free-tier Gemini is rate-limited and sometimes busy.** The fallback chain covers errors; `INSUFFICIENT_DATA` with `Analysis failed` means every model failed. See [Fallback and failure modes](Fallback-and-failure-modes).
- **Slow calls are not failures.** There is no per-call timeout by choice, so a slow enough model can push a sweep past Cloud Run's 1800 s limit.
- **Free-tier prompts may be used by Google to improve its products**, and they contain positions.
- **The verdict schema has no validators.** The model can return a `BUY` with a target below the price. Position-cap guidance is prose in the prompt.
- **The model can override the prompt with older knowledge**, for instance asserting a company's corporate status contrary to the data supplied.
- **Which model answered is not recorded**, nor per-call latency or tokens. See [Observability](Observability).

## Security

- **The API is public with key-only auth.** Both Cloud Run services allow unauthenticated invocation, and `X-API-Key` is the only barrier on the data layer.
- **The bot's `/webhook` is unauthenticated.** The scheduled routes are not: `/push` and `/report` accept only Cloud Scheduler's signed calls; see [Telegram commands and REST API](Telegram-commands-and-REST-API#scheduled-calls).
- **A report link works for anyone who has it.** It is signed and unguessable, but not tied to a person.

## Operations

- **Nothing alerts when the sync stops.** If the VM's cron is missing or dies, holdings go stale with no error. Monitoring is tracked in issue #55.
- **The VM and Atlas are not deployed by CD.** They stay with `deploy.sh`, and the VM needs a manual finish.
- **A from-scratch `deploy.sh` stops at step 1.** `terraform/bootstrap` keeps its state in the bucket it creates, so on a new project its first `init` fails. The first apply has to be done by hand, as `docs/DEPLOY.md` describes. Existing deployments are unaffected. Not fixed.
- **CI does not `terraform validate` the `bot` module.** `fmt` covers it, but a broken `terraform/bot` is only found at deploy time. Not fixed.
- **Cold starts.** The first command after an idle period takes a few extra seconds.

## Paper trading

See [Paper trading](Paper-trading).

- **Fees follow the published schedule, not the account.** OpenD cannot report the real account's fees, so each fill is charged Moomoo Canada's published rates ([Fees](Paper-trading#fees)). Exchange and venue fees, which the schedule says may apply, are not charged, and nor are the lower rates for stocks under US$1.
- **Simulated fills are not real fills.** How closely the simulated account's market fills match what a real order would get is unverified.
- **Only high-confidence BUY and SELL verdicts are traded.** BUY spends all the remaining cash on one stock, and SELL sells the whole position; there is no sizing between those.
- **One order at a time.** A run that finds an order still open acts on nothing new until it settles, so a slow fill can delay later verdicts by a run or more.
- **Fractional shares and non-stock positions are not mirrored** at the seed. The untouched portfolio is the mirrored part, not the full real account.
- **No report is stored if any held stock lacks a closing price.** The evening message then says there is no report.
- **Nothing alerts when the executor or the valuation stops**, beyond the evening message saying there is no report.
- **The full report page is light only.** The template it is laid out on has no dark mode.

## Documentation

- **`DESIGN.md` is the original design document** and predates the current data sources and pipeline; where it disagrees with the README or this wiki, the README and wiki are right.
