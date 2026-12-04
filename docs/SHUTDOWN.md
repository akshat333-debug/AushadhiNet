# Shutdown record and how to restart (2026-12-04)

The hackathon is over, so every billable Google Cloud resource of project `aushadhinet`
(region `asia-south1`, billing account `015608-C9EB4A-B5CB80`) was removed on 2026-12-04.
The code is complete in this repo at the commit that adds this file; nothing needed to rebuild is lost.

## What was running, and what happened to it

| Resource | State before | Action |
|---|---|---|
| Cloud Run `aushadhinet-backend` (image `backend:d463997`, 1 vCPU, 2 GiB, min 1 instance) | Live | Deleted |
| Cloud Run `aushadhinet-frontend` (image `frontend:d463997`, 512 MiB) | Live | Deleted |
| Cloud Scheduler `keep-render-warm` (every 5 min) | Enabled | Deleted |
| GitHub workflow `.github/workflows/keep-render-warm.yml` | Enabled | Removed from the repo |
| Artifact Registry repo `aushadhinet` (50 images, 12.2 GB) | Stored | Deleted |
| Pub/Sub topic `ingest.raw_message` + subscription `ingest.raw_message-sub` | Live | Deleted |
| BigQuery dataset `aushadhinet_mh` (report history copy) | Stored | Deleted |
| Firestore `(default)` (live demo state: stock, orders, contacts, voice clips) | Stored | Deleted |
| Secret Manager `gemini-api-key`, `twilio-auth-token` | Stored | Deleted (values not kept here; get a new Gemini key from Google AI Studio) |
| Cloud Storage bucket `aushadhinet_cloudbuild` (build sources) | Stored | Deleted |
| KMS key ring `aushadhinet-order-signing`, key `transfer-order-signer` | Active | Key version 1 **destroyed** (scheduled; Google keeps it 30 days). Key rings and keys cannot be deleted in GCP; with no enabled version they cost nothing. Signed orders from the demo can no longer be verified. |
| Service accounts, IAM bindings, enabled APIs | Present | Left as they are (free) |

All demo data is reproducible: Firestore state is reseeded from the sealed synthetic ledger
(`python -m backend.runtime seed`), and BigQuery history was only a copy of it.

Outside GCP: the Render blueprint and `aushadhinet-frontend` service were deleted on 2026-12-04 (the old
suspended Render `aushadhinet-backend` is left, at no cost). Billing was unlinked from the project. The
Twilio trial account is still open: rotate or close it, since its token was exposed during setup.

## How to start it again

Needs: `gcloud` signed in as the project owner and Terraform. Billing was unlinked on 2026-12-04;
link it again first:
```bash
gcloud billing projects link aushadhinet --billing-account 015608-C9EB4A-B5CB80
```

1. **Infrastructure** (Firestore, BigQuery, Pub/Sub, Artifact Registry, secrets, KMS, service accounts):
   ```bash
   cd infra/terraform/state-module
   cp variables.tfvars.example aushadhinet.tfvars   # project_id = "aushadhinet", state_code = "MH", region = "asia-south1"
   terraform init
   # The KMS key ring and key still exist (GCP never deletes them): import them before applying.
   terraform import -var-file=aushadhinet.tfvars google_kms_key_ring.order_signing projects/aushadhinet/locations/asia-south1/keyRings/aushadhinet-order-signing
   terraform import -var-file=aushadhinet.tfvars google_kms_crypto_key.order_signing_key projects/aushadhinet/locations/asia-south1/keyRings/aushadhinet-order-signing/cryptoKeys/transfer-order-signer
   terraform apply -var-file=aushadhinet.tfvars
   ```
   The local `terraform.tfstate` is not in git; if it is gone, `terraform apply` recreates everything
   except the KMS key ring/key, which must be imported as above. Firestore can take a few minutes to
   be re-creatable after a delete.
2. **A new signing key version.** Version 1 was destroyed, so create version 2 and point the app at it:
   ```bash
   gcloud kms keys versions create --key transfer-order-signer --keyring aushadhinet-order-signing --location asia-south1 --project aushadhinet
   ```
   Then change `cryptoKeyVersions/1` to `cryptoKeyVersions/2` in `SIGNING_KEY` in `infra/cloudbuild.yaml`.
3. **Secrets.** Add the Gemini key (from Google AI Studio). Paste it, then press Enter and Ctrl-D:
   ```bash
   gcloud secrets versions add gemini-api-key --project aushadhinet --data-file=-
   ```
4. **Build and deploy** both services (about 15 min; set min instances to 1 only while demoing, about Rs 5 an hour):
   ```bash
   gcloud builds submit --project aushadhinet --region asia-south1 --config infra/cloudbuild.yaml \
     --substitutions=SHORT_SHA=$(git rev-parse --short HEAD),_DEMO_MODE=true,_BACKEND_MIN_INSTANCES=0,_BACKEND_URL=https://aushadhinet-backend-449585498230.asia-south1.run.app,_FRONTEND_URL=https://aushadhinet-frontend-449585498230.asia-south1.run.app
   ```
   Cloud Run URLs are deterministic per project, so they come back the same.
5. **Pub/Sub push** to the new backend: `terraform apply -var-file=aushadhinet.tfvars -var backend_url=https://aushadhinet-backend-449585498230.asia-south1.run.app`.
6. **Seed the demo data**:
   ```bash
   AUSHADHI_MODE=cloud GCP_PROJECT=aushadhinet python -m backend.runtime seed
   AUSHADHI_MODE=cloud GCP_PROJECT=aushadhinet DEMO_MODE=true python -m backend.runtime seed-neighbour
   ```
   (Needs `data/synthetic/`: regenerate with `python -m eval.seal_generator` if missing.)
7. **Check**: open the frontend URL, then run the live e2e tests from `frontend/`:
   `E2E_BASE_URL=https://aushadhinet-frontend-449585498230.asia-south1.run.app npx playwright test --workers=1`.

Running it locally needs none of this: see "Quickstart (local, zero cloud credentials)" in the README.
