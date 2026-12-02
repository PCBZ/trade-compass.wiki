# Paper trading

Are the verdicts worth following? The high-confidence ones are traded in Moomoo's **simulated** account, starting from a copy of the real positions and cash. Each evening that portfolio is compared with the same start left untouched, and with SPY.

The real accounts are only read, for their cash, at the seed. Play money; not investment advice.

```mermaid
flowchart TB
    S["① Seed<br/>VM · once, by hand"]
    P["② Scheduled pushes<br/>bot · 5 each weekday"]
    E[("experiment")]
    V[("verdicts")]
    X["③ Executor<br/>VM · every 5 min"]
    SIM{{"Moomoo<br/>simulated account"}}
    O[("orders")]
    R["④ Valuation<br/>VM · 16:15 ET"]
    D[("daily reports")]
    T["⑤ Daily report<br/>bot · 16:30 ET"]
    TG(["Telegram"])

    S --> E
    S -. "mirror the positions" .-> SIM
    P --> V
    E --> X
    V --> X
    X -- "high BUY / SELL" --> SIM
    X --> O
    O --> R
    E --> R
    R --> D
    D --> T
    T -- "summary + link" --> TG

    classDef bot fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    classDef vm fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef store fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef sim fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    classDef tg fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    class P,T bot
    class S,X,R vm
    class V,E,O,D store
    class SIM sim
    class TG tg
```

Blue runs in the bot, green on the VM, amber are API records ([Data models](Data-models)).

| Step | Code | Issue |
|---|---|---|
| ① Seed | `sync/src/seed.py` | #86 |
| ② Store verdicts | the bot's scheduled pushes | #70 |
| ③ Trade | `sync/src/execute.py` | #87 |
| ④ Value | `sync/src/report.py` | #84 |
| ⑤ Report | the bot's `/report` | #84 |

## Only the simulated account trades

OpenD trades the **real** account when no environment is given. So every order goes through `SimulatedAccount` (`sync/src/paper.py`), which pins the simulated environment and re-checks the account before sending. Tests prove it refuses the real one.

## ① Seed

Run once, by hand, on the VM in market hours: `python seed.py`.

- **Records** every real position, the real USD cash (the experiment's own cash from then on), and SPY's price as the benchmark.
- **Buys** the same whole shares of every stock and ETF in the simulated account, and records the fills.
- **Leaves out** other security types, fractions, and anything under one share, with a note on each.
- **Safe to rerun.** It records before it buys, refuses while an experiment is current (`--new` retires it, keeping its record), and refuses unless the simulated account is empty.

The experiment is **active** once every buy has settled.

## ③ Executor

Every 5 minutes in session. It trades today's **high**-confidence **BUY** and **SELL** verdicts, oldest first:

- **SELL** sells the whole position.
- **BUY** spends the remaining cash on whole shares, after their [fees](#fees), keeping 1% back. It waits if the price snapshot is over 5 minutes old.
- **Each verdict trades at most once.** Its key is also the order's remark in OpenD, so an unrecorded order is found, not resent.
- **One order at a time**, so a BUY can spend an earlier SELL's proceeds.
- **Nothing new in the last 2 minutes** before the close.
- **Every skip or refusal records why.**

Positions and cash are recomputed from the seed and the fills on every run, and it trades nothing if they disagree with the account.

## Fees

Each filled order is charged Moomoo Canada's [fee schedule](https://www.moomoo.com/ca/support/topic10_122) for US stocks and ETFs (`sync/src/fees.py`):

| Part | Rate | Minimum per order |
|---|---|---|
| Commission | US$0.0049 a share | US$0.99 |
| Platform fee | US$0.005 a share | US$1.00 |
| SEC fee, sells only | 0.0000206 of the sale | US$0.01 |

- **Up to about 200 shares costs US$1.99;** a 1,000-share buy costs US$9.90, and a sell adds the SEC fee.
- **Each part is rounded to the cent, half to even,** as Moomoo's own calculator does. The tests check against figures read off it.
- **An order is charged once,** however many parts it fills in.
- **Only the executor's orders pay.** The seed's buys don't, so the verdicts and the untouched portfolio start from the same value.

The rates are settings ([Configuration](Configuration)), in case the schedule changes.

## ④ ⑤ Daily report

At 16:15 ET the VM values three portfolios at the close. All start from the same value, the seed's mirrored shares plus its cash:

| Portfolio | Holds |
|---|---|
| Verdicts | what the executor traded |
| Untouched | the seed, never traded |
| SPY | the start value in SPY |

At 16:30 ET the bot sends the summary to Telegram: each portfolio's day and total return, the cash, the largest drop, the trade counts, and a **Full report** link. On a day with no report it says so.

The link opens a page on the [QuantStats](https://github.com/ranaroussi/quantstats) tearsheet layout: metrics, a chart since the start, the trades, every day so far, and the worst drops.

- **The link is signed** with a key only the bot holds ([Secrets](Secrets#the-report-link-key)). A bad link is a 404. Anyone *with* a link can open it.
- **Only Cloud Scheduler can trigger** a push or the report ([details](Telegram-commands-and-REST-API#scheduled-calls)).

## Running it

| When | Do |
|---|---|
| Once, in market hours | `python seed.py` on the VM (`--new` to start over) |
| After a release that changes `sync/` | copy **every** `.py` file in `sync/src/` to the VM, rerun `setup_cron.sh` ([steps](https://github.com/PCBZ/trade-compass/issues/104)). They import each other, so one missing file stops the executor and the valuation |
| Each evening | read the Telegram summary |

Logs are in `/var/log/trade-compass-execute.log` and `/var/log/trade-compass-report.log` on the VM. Nothing alerts on a stopped cron job; a "no report" evening is the first sign.
