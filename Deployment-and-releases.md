# Deployment and releases

`terraform/deploy.sh` provisions everything once. After that, **pushing a `v*` tag deploys**; merging to `main` does not.

## Releasing

```bash
git tag v1.2.3
git push origin v1.2.3
```

Creating a GitHub release for a new tag (`gh release create vX.Y.Z --target main`) also creates the tag and so triggers the same workflow. Add `--prerelease` to mark it as one. A deploy can also be started by hand from the Actions tab (`workflow_dispatch`) to deploy the current ref without tagging.

## What a tag runs

[`deploy.yml`](https://github.com/PCBZ/trade-compass/blob/main/.github/workflows/deploy.yml) runs three jobs in order:

```
bootstrap  ->  deploy-api  ->  deploy-bot
```

| Job | Module | Does |
|---|---|---|
| `bootstrap` | `terraform/bootstrap` | Enables project APIs and applies the deployer's own IAM roles |
| `deploy-api` | `terraform/cloud_run` | Builds and deploys the API |
| `deploy-bot` | `terraform/bot` | Builds and deploys the bot, plus its secrets, scheduler jobs and decision-log sink |

Design points:

- **Both services apply on every tag.** That is cheap: each image is tagged with a hash of its source, so a component whose code did not change rebuilds nothing and gets no new revision.
- **`bootstrap` runs first and alone.** Granting a role and using it in the same apply races IAM propagation, which is eventually consistent. Putting the grant a whole job earlier removes the race without a sleep. The `serviceusage` grant is also a direct Terraform dependency of the API-enabling resources.
- **`deploy-bot` waits for `deploy-api`** because the bot module reads the API's Cloud Run URL from its remote state.
- **One deploy at a time.** A `concurrency` group named `deploy` serialises runs, since every tag targets the same project and state. In-progress runs are not cancelled.

## Authentication

GitHub Actions authenticates to GCP with Workload Identity Federation, so there is no service-account key anywhere. The pool trusts only this repository, and the workflow impersonates the `gh-deployer` service account. The one-time setup commands are in [`docs/DEPLOY.md`](https://github.com/PCBZ/trade-compass/blob/main/docs/DEPLOY.md).

## What is not automated

- **The VM and Atlas.** They stay with `deploy.sh`. OpenD needs interactive credentials, so the VM is finished by hand; see [Runbook](Runbook).
- **A brand-new project.** `terraform/bootstrap` keeps its state in the bucket it creates, so on an empty project its first `init` fails. The first apply is local, then the state is migrated in. This is documented in `docs/DEPLOY.md`, and it currently breaks a from-scratch `deploy.sh` at step 1 (see [Known limits](Known-limits)).

## After a deploy

Nothing in the pipeline checks that the bot works. After a release, send `/decide` for a holding and look at the next scheduled `/push` latency; see [Observed behaviour](Observed-behaviour) for what normal looks like.
