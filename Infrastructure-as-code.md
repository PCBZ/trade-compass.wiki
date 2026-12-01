# Infrastructure as code

Everything is Terraform under `terraform/`. Each module keeps its own state in one GCS bucket, under its own prefix.

```mermaid
flowchart TD
    subgraph CD["GitHub Actions, on a v* tag"]
        B["bootstrap<br/>project APIs, state bucket,<br/>deployer IAM roles"]
        A["cloud_run<br/>API service"]
        T["bot<br/>bot service, secrets,<br/>scheduler and its account,<br/>BigQuery sink"]
        B --> A --> T
    end

    subgraph HAND["deploy.sh, by hand"]
        V["compute_engine<br/>OpenD VM"]
        M["atlas<br/>MongoDB cluster"]
    end

    S[("GCS state bucket<br/>one prefix per module")]

    B -. creates .-> S
    CD -. state .-> S
    HAND -. state .-> S
```

| Module | Why it is separate |
|---|---|
| `bootstrap` | Must finish first: a role granted and used in the same apply races IAM propagation |
| `cloud_run` | The bot reads its URL from this module's state |
| `bot` | Depends on `cloud_run` |
| `compute_engine`, `atlas` | Hold state or need interactive credentials, so CD leaves them alone |

## Rules

- **Deployer roles are code**, in `google_project_iam_member.deployer` in `terraform/bootstrap/main.tf`. Add a role there, never with a one-off `gcloud` grant; the doc that used to list them drifted. Bindings are additive, so an apply never removes a role added by hand.
- **Images are tagged by a hash of their source.** Applying unchanged code is a no-op.
- **Secret values pass through state.** See [Secrets](Secrets).
