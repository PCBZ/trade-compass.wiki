# Runbook

Symptom first, then what to check.

## Holdings look stale

Nothing alerts when the sync stops, so this is the first thing to suspect when positions are out of date.

1. SSH to the VM and run `sudo crontab -l`. It should list three entries.
2. Check that `/var/log/trade-compass-sync.log` exists and is recent.
3. Check OpenD: `sudo systemctl status moomoo-opend`.

The cron is **not installed by the VM bootstrap**. It is a manual step (`sudo bash /opt/trade-compass/sync/setup_cron.sh` after OpenD is configured). Without it the sync only runs when run by hand and holdings freeze at the last push. Re-check it after any VM recreate: changing `bootstrap.sh` replaces the instance, which wipes the crontab and the OpenD login config with it.

The cron runs every 5 minutes, 13:30 to 20:00 UTC, Monday to Friday. Outside those hours stale data is expected.

## The VM runs old sync code

The sync code reaches the VM through an object in the state bucket (Terraform uploads it, the VM reads it). The VM therefore runs whatever copy it last pulled, which can lag the repository. If a sync fix is not taking effect, check which copy the VM has before assuming the code is wrong.

## A position shows a cost basis of zero

OpenD returns `cost_price` as 0 on cash accounts; `average_cost` holds the real figure and the sync prefers it. A zero cost basis means that fallback was not applied, or the sync on the VM is out of date (see above).

## `/push` did not deliver, or delivered partial results

- A sweep that runs past Cloud Run's 300 s limit is cut off with `504`, and holdings not yet reached get no decision that run. Look at the request latency for `/push` in Cloud Run logs. See [Observed behaviour](Observed-behaviour).
- Cloud Scheduler's attempt deadline is 180 s, shorter than Cloud Run's limit, so Scheduler may record a failure for a request that is still running.
- A `/push` where every holding says `Analysis failed: 503` means Gemini was busy for all configured models. It is transient; the next scheduled push usually recovers.

## `Analysis failed: ...` in a verdict

The text after the colon is the last error raised. See [Fallback and failure modes](Fallback-and-failure-modes) for what each status means.

| Error | Likely cause |
|---|---|
| `503 ... high demand` | Gemini overloaded; transient |
| `429` | free-tier quota reached; wait for it to reset |
| `402 ... prepayment credits are depleted` | the key's project is linked to a prepaid billing account at zero; use a key from a project with no billing account |
| `404` | a configured model was retired; update `config.json` |

## Gemini key rejected after a deploy

A missing `GEMINI_API_KEY` GitHub secret fails the Terraform plan before anything changes. If the plan passed but the bot cannot reach Gemini, confirm the secret holds the intended key, then re-deploy. Cloud Run instances read the secret when they start, so an old warm instance can hold the previous value.

## The deploy fails in `bootstrap`

On a repository whose remote `bootstrap` state is empty, the job tries to create a bucket that already exists and fails, which blocks the whole release. Check `gcloud storage ls gs://trade-compass-tfstate-<project>/bootstrap/`: if it is empty, the local state has not been migrated yet. The migration steps are in `docs/DEPLOY.md`.

## The bot does not answer in Telegram

- The webhook is registered by the last step of `deploy.sh`. If the bot URL changed, re-register it.
- After idle time the first reply is slow because Cloud Run scales to zero. Wait a few seconds before concluding it is down.
