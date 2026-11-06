# Repository structure

```
trade-compass/
  api/                     FastAPI data layer (Cloud Run)
    src/
      main.py              app and router wiring
      auth.py              X-API-Key check
      database.py          Motor client and indexes
      models.py            Pydantic models: Holding, Quote, Preferences, CacheEntry
      routers/             holdings, quotes, preferences, cache
    tests/                 run against mongomock-motor

  bot/                     LangGraph agents and the Telegram bot (Cloud Run)
    src/
      main.py              FastAPI app: /webhook, /push, /health
      config.py            loads config.json
      config.json          LLM endpoint and selectable models
      state.py             the shared graph state
      agents/              data, fundamental, sentiment, decision, portfolio
      graph/workflow.py    topology and conditional edges
      tg/                  Telegram handlers, bot setup, scheduled push
      tools/               FMP and EDGAR clients, news, cache, prompt builder,
                           LLM client, decision log, API client
    tests/
      unit/                no network, no LLM; run in CI
      test_*.py            live integration tests; need a populated .env
    scripts/draw_graph.py  regenerates the README topology diagram
    docs/                  generated mermaid sources for the two graphs

  sync/                    Moomoo OpenD client (Compute Engine)
    src/main.py            pulls positions and quotes, posts them to the API
    setup_cron.sh          installs the 5-minute cron on the VM (manual step)

  terraform/
    bootstrap/             project APIs, state bucket, deployer IAM roles
    cloud_run/             the API service
    bot/                   the bot service, secrets, scheduler, BigQuery sink
    compute_engine/        the OpenD VM
    atlas/                 the MongoDB cluster
    deploy.sh              one-time provisioning of everything

  docs/DEPLOY.md           CI/CD and Workload Identity setup
  .github/workflows/       ci.yml (checks) and deploy.yml (tag-triggered release)
  README.md                quick start
  DESIGN.md                original design, outdated
```

## Conventions

- **Each unit has its own requirements and virtualenv.** `api`, `bot` and `sync` do not share dependencies.
- **Tests split by cost.** `bot/tests/unit` is free to run and is what CI executes. The `bot/tests/test_*.py` files hit real services and are run by hand when a data source changes.
- **Generated files say so.** The README graph block and `bot/docs/*.mmd` come from `bot/scripts/draw_graph.py`; run it with `--write` after changing the graph and `--check` to verify.
- **Roles and secrets are code.** Add a deployer role in `terraform/bootstrap`, never with a one-off `gcloud` command; see [Infrastructure as code](Infrastructure-as-code).
