# Infrastructure as code

Everything is Terraform under `terraform/`. Each module has its own state in one GCS bucket, under its own prefix.

| Module | Manages | Deployed by |
|---|---|---|
| `bootstrap` | project APIs, the state bucket, the deployer's IAM roles | CD (first job) |
| `cloud_run` | the API service, its image build and secrets | CD |
| `bot` | the bot service, its secrets, Cloud Scheduler jobs, the decision-log BigQuery dataset and sink | CD |
| `compute_engine` | the OpenD VM and its static IP | `deploy.sh`, by hand |
| `atlas` | the MongoDB Atlas cluster | `deploy.sh`, by hand |

## Bootstrap and the deployer's roles

The CD service account (`gh-deployer`) needs project-level roles to apply the other modules. Those roles are **code**, in `google_project_iam_member.deployer` in `terraform/bootstrap/main.tf`:

`artifactregistry.admin`, `bigquery.admin`, `cloudbuild.builds.editor`, `iam.serviceAccountAdmin`, `iam.serviceAccountUser`, `logging.configWriter`, `resourcemanager.projectIamAdmin`, `run.admin`, `secretmanager.admin`, `serviceusage.serviceUsageAdmin`, `storage.admin`, `viewer`.

Why they live there:

- The role list used to be prose in a doc and drifted: one role was missing from the doc for months. Code does not drift from itself.
- The bindings are additive (`_member`, not `_binding` or `_policy`), so applying them never removes a role someone added by hand.
- To add a role, add it to that list. Do not run `gcloud` grants for it; the next apply would not know about them.

A new dependency on a service or role must be applied by `bootstrap` in an earlier job than the module that needs it, because IAM changes propagate with a delay (typically about two minutes, sometimes more).

## State

- State lives in `trade-compass-tfstate-<project>`, one prefix per module (`bootstrap`, `cloud_run`, `bot`, ...).
- `bootstrap` creates the bucket that holds its own state. On a new project the first apply is local and the state is migrated afterwards; the existing deployment has already done this.
- Secret values written through Terraform are stored in state in plain text. The bucket is private to the project. See [Secrets](Secrets).

## Images

Cloud Build builds each image from source, tagged with a hash of that source. The Cloud Run service points at the hashed tag. Re-applying with unchanged code is a no-op, which is what makes "apply both on every tag" cheap.

## CI checks

`terraform fmt -check` runs over everything. `terraform validate` runs on `bootstrap`, `compute_engine`, `atlas` and `cloud_run`, but **not** on `bot`, so a broken `terraform/bot` is only caught at deploy time. See [Known limits](Known-limits).
