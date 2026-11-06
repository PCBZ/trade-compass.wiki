# Data sources

| Source | Feeds | Key needed |
|---|---|---|
| Financial Modeling Prep (FMP) | price, company profile, key metrics | yes |
| SEC EDGAR | quarterly and annual filings; the basis of the TTM figures and both scores | no, but a contact email is required |
| Nasdaq RSS | per-symbol news headlines | no |
| Moomoo OpenD | positions, and a price snapshot used as a fallback | brokerage login |

## FMP

FMP's free tier serves only a fixed allowlist of symbols. Anything outside it answers `402`, and so does a symbol that does not exist, so the two cannot be told apart. The list has no derivable rule and the endpoint that would list it is itself paid. This, not the 250 requests per day cap, is the real constraint.

A restricted symbol is still analysed: price falls back to the OpenD snapshot and statements to EDGAR. It just loses the FMP-only ratios.

## SEC EDGAR

EDGAR returns `403` to any request whose User-Agent carries no email address, so `SEC_CONTACT` is required. Filings are matched by form type; an early bug that silently dropped every non-10-K filing left fundamentals about a year stale, which is why the TTM logic is covered by unit tests.

## Nasdaq RSS

The per-symbol feed falls back to a generic market feed for a symbol it does not cover. Items are therefore filtered by the tickers each one declares, and a holding with no genuinely related coverage gets no headlines rather than unrelated ones.

## Moomoo OpenD

- Positions come from OpenD's trade context, restricted to the US market. The market filter is load-bearing: without it other markets' positions leak in.
- `cost_price` comes back as 0 on cash accounts. `average_cost` carries the real cost basis, so the sync reads it first.
- `security_type` is OpenD's own classification. Non-stock positions (ETFs, funds, bonds, warrants) are skipped by `/portfolio`, while `/decide` on an ETF ticker still works through a fundamentals-free prompt.

## Caching

The bot caches upstream responses through the API's `/cache` endpoint.

| What | TTL |
|---|---|
| FMP `/profile` | 30 days |
| FMP `/key-metrics` | 7 days |
| EDGAR filings | 7 days |
| Ticker-to-CIK map | 30 days |
| Empty answers | 24 hours |

Caching empty answers stops a restricted symbol from being re-asked five times a day. In steady state a scheduled push costs roughly one FMP request per holding.
