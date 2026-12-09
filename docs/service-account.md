# Runtime service accounts

Two deployments of the same code in project `mixpanel-gtm-training`, region `us-central1`:

| Deploy script | Cloud resource | Account |
|---|---|---|
| `scripts/deploy_cloud_functions.sh` | Function `ga4-mixpanel-func` (gen2) | `ga4-mixpanel-func-prod-ak` |
| `scripts/deploy_cloud_run.sh` | Cloud Run `ga4-mixpanel-run` | `ga4-mixpanel-run-prod-ak` |

Accounts are `{id}@mixpanel-gtm-training.iam.gserviceaccount.com`. Until 2026-12-08 both ran as the default compute
account (`1078767167468-compute@developer.gserviceaccount.com`). A token for that account was stolen on 2026-12-08
(incident: `mixpanel-power-tools/research/incident-2026-12-08-api-scan/`), and the account is now disabled.

Both deploy scripts pass `--service-account`, so a redeploy keeps the account.

On 2026-12-08 the accounts were set with `gcloud run services update ... --service-account`, not a redeploy:
`main` holds commits newer than both live revisions (the function was deployed 2024-04-17 with 4 GB / 2 CPU, the
Cloud Run service 2024-01-02). The function resource (`gcloud functions describe`) may still show the old account
until the next `scripts/deploy_cloud_functions.sh` run.

## What it calls with its runtime identity (ADC)
The deployed services have no env config, so every call passes `project`, `dataset`, `bucket` (and optional `url`)
as query parameters (`index.js:517-524`). Grants below cover the dataset in the local `.env.yaml`. Any other
dataset or bucket a caller passes needs the same grants on that resource.

- BigQuery query jobs in `GCP_PROJECT` (`index.js:148-150,370`), result to an anonymous temp table, then an extract
  job to GCS (`index.js:381`). Roles: `roles/bigquery.jobUser` on project `mixpanel-gtm-training`; dataset READER
  (dataViewer) on `mixpanel-gtm-training:ga4_caesars`.
- Cloud Storage list, read and delete of temp files in `GCS_BUCKET` (`index.js:280,315,380-390`). The configured
  bucket `caesars-ga4` no longer exists, so no bucket grant was made. A caller's bucket needs `roles/storage.objectUser`.
- Outbound ID token to itself to fan out file workers (`index.js:455-461,636`). Role: `roles/run.invoker` on its
  own Cloud Run service only (`ga4-mixpanel-func` or `ga4-mixpanel-run`).
- Mixpanel uses `MP_TOKEN` / `MP_SECRET` from the request or env, not Google identity.

## Callers
- No Cloud Scheduler job and no known caller in `~/code`. No external `run.invoker` bindings.

## Local runs, no keys
AK holds `roles/iam.serviceAccountTokenCreator` on both accounts. `.env` (gitignored) has:
```
GCP_SERVICE_ACCOUNT=ga4-mixpanel-func-prod-ak@mixpanel-gtm-training.iam.gserviceaccount.com
# gcloud auth application-default login --impersonate-service-account=$GCP_SERVICE_ACCOUNT
```

## Follow-ups (not done in this pass)
- Plain env secrets to move into Secret Manager: none deployed. Local `.env.yaml` / `.env` carry `MP_TOKEN`, `MP_SECRET`.
- No key-file credentials in env.
- Redeploy both from `main` with the scripts so config matches (and decide on 2 GB vs the live 4 GB for the function).
- `gcr.io` images are deprecated; move `deploy_cloud_run.sh` to Artifact Registry on the next deploy.
