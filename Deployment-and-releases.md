# Deployment and releases

`terraform/deploy.sh` provisions everything once. After that, **pushing a `v*` tag deploys**; merging to `main` does not.

```bash
git tag v1.2.3
git push origin v1.2.3
```

[`deploy.yml`](https://github.com/PCBZ/trade-compass/blob/main/.github/workflows/deploy.yml) runs three jobs in order: `bootstrap` (project APIs and the deployer's IAM roles), `deploy-api`, then `deploy-bot`. Bootstrap runs alone first because a role granted and used in the same apply races IAM propagation. The bot waits for the API because it reads the API's URL from its remote state. Both services apply on every tag, which is cheap: images are tagged by a hash of their source, so unchanged code rebuilds nothing.

GitHub Actions authenticates with Workload Identity Federation, so there is no service-account key. Setup is in [`docs/DEPLOY.md`](https://github.com/PCBZ/trade-compass/blob/main/docs/DEPLOY.md).

The VM and Atlas are not part of CD; they stay with `deploy.sh`. See [Runbook](Runbook) and [Known limits](Known-limits).
