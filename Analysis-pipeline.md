# Analysis pipeline

The pipeline is a LangGraph graph. Exactly one node calls an LLM; the rest are plain Python.

| Node | Kind | Does |
|---|---|---|
| `data_agent` | I/O, no LLM | Fetches 8 sources in parallel: 3 FMP endpoints, SEC EDGAR, Nasdaq RSS, and 3 calls to the API |
| `fundamental_agent` | deterministic | Organises valuation, trailing-twelve-month growth and quality ratios; computes Piotroski F-Score and Altman Z-Score |
| `sentiment_agent` | deterministic | Organises the 52-week position and news headlines |
| `decision_agent` | **LLM** | Synthesises everything into a structured verdict |
| `portfolio_agent` | orchestrator, no LLM of its own | Runs the single-stock subgraph once per holding, then scores concentration |

`fundamental_agent` and `sentiment_agent` run in parallel after `data_agent`, and both feed `decision_agent`. The topology diagram in the README is generated from the code (`bot/scripts/draw_graph.py`), so it cannot drift.

## Design choices

1. **Only `decision_agent` calls the LLM.** One analysis costs one LLM call. A portfolio sweep costs one per holding. More calls happen only when a model fails and the next configured one is tried.
2. **Scores are rule-based, not model-inferred.** Piotroski and Altman are computed from SEC filings. The verdict is forced through a Pydantic schema with `with_structured_output`, so the model returns fields, not prose.
3. **Altman Z is capped in the prompt.** For a low-debt large-cap the score grows without bound, and a raw number like 40 would read to the model as extraordinary health. The prompt shows `>10` instead.
4. **Fundamentals are trailing-twelve-month.** Annual filings alone can be a year stale, so quarterly filings are decomposed into TTM figures. Q4 is never filed on its own, so it is derived from the annual total. Cash-flow facts arrive year-to-date and are differenced; share counts are not.
5. **Portfolio sweeps are sequential.** One holding at a time keeps the FMP free tier's request rate down, and it is also why sweep time grows linearly with the number of holdings.

## The decision schema

`decision_agent` returns a `DecisionOutput`:

| Field | Values |
|---|---|
| `verdict` | `BUY`, `HOLD`, `SELL`, `INSUFFICIENT_DATA` |
| `confidence` | `low`, `medium`, `medium-high`, `high` |
| `thesis` | 2 to 3 sentences |
| `key_assumptions` | 2 to 3 items |
| `stop_loss`, `target_price` | optional numbers |

The schema constrains the shape of the answer, not its content. There are no validators: a `BUY` with a target below the current price would pass. Position-sizing guidance reaches the model as prose in the prompt (a position over the configured cap is a reason to trim), not as code.

## Graph structure

Two graphs are compiled over the same agents: `graph`, which routes on `mode`, and `single_stock_graph`, which omits `portfolio_agent`. The second exists so that `portfolio_agent` can invoke the single-stock path per holding without being able to route back into itself. Routing lives in conditional edges, and either branch short-circuits to the end if the state carries an error.
