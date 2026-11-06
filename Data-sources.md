# Data sources

| Source | Feeds | Key needed | Reference |
|---|---|---|---|
| Financial Modeling Prep (FMP) | price, company profile, key metrics | yes | [API docs](https://site.financialmodelingprep.com/developer/docs) |
| SEC EDGAR | quarterly and annual filings; the basis of the TTM figures and both scores | no, but a contact email is required | [EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) |
| Nasdaq RSS | per-symbol news headlines | no | [Nasdaq RSS feeds](https://www.nasdaq.com/nasdaq-RSS-Feeds) |
| Moomoo OpenD | positions, and a price snapshot used as a fallback | brokerage login | [OpenAPI docs](https://openapi.moomoo.com/moomoo-api-doc/en/) |

## FMP

Reference: [FMP API documentation](https://site.financialmodelingprep.com/developer/docs). The bot calls the `stable` endpoints at `https://financialmodelingprep.com/stable`.

FMP's free tier serves only a fixed allowlist of symbols. Anything outside it answers `402`, and so does a symbol that does not exist, so the two cannot be told apart. The list has no derivable rule and the endpoint that would list it is itself paid. This, not the 250 requests per day cap, is the real constraint.

A restricted symbol is still analysed: price falls back to the OpenD snapshot and statements to EDGAR. It just loses the FMP-only ratios.

## SEC EDGAR

Reference: [EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). The bot reads the XBRL company-facts endpoint (`https://data.sec.gov/api/xbrl/companyfacts/`).

EDGAR returns `403` to any request whose User-Agent carries no email address, so `SEC_CONTACT` is required. Filings are matched by form type; an early bug that silently dropped every non-10-K filing left fundamentals about a year stale, which is why the TTM logic is covered by unit tests.

## Nasdaq RSS

Reference: [Nasdaq RSS feeds](https://www.nasdaq.com/nasdaq-RSS-Feeds). The bot reads the per-symbol feed at `https://www.nasdaq.com/feed/rssoutbound`.

The per-symbol feed falls back to a generic market feed for a symbol it does not cover. Items are therefore filtered by the tickers each one declares, and a holding with no genuinely related coverage gets no headlines rather than unrelated ones.

## Moomoo OpenD

Reference: [Moomoo OpenAPI documentation](https://openapi.moomoo.com/moomoo-api-doc/en/).

- Positions come from OpenD's trade context, restricted to the US market. The market filter is load-bearing: without it other markets' positions leak in.
- `cost_price` comes back as 0 on cash accounts. `average_cost` carries the real cost basis, so the sync reads it first.
- `security_type` is OpenD's own classification. Non-stock positions (ETFs, funds, bonds, warrants) are skipped by `/portfolio`, while `/decide` on an ETF ticker still works through a fundamentals-free prompt.
