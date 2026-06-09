# PayRam on Render — Blueprint

One-click [Render Blueprint](https://render.com/docs/blueprint-spec) for deploying [PayRam](https://payram.com) — a self-hosted crypto payment gateway — to [Render.com](https://render.com).

This repo contains a single `render.yaml` that provisions everything PayRam needs: a managed PostgreSQL database, a containerized PayRam web service, a persistent disk, and all the wiring between them.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/amitsaini0001/payram-render-blueprint)

You don't need to fork this repo — point Render's Blueprint flow at `https://github.com/amitsaini0001/payram-render-blueprint` directly and it will read `render.yaml` from here.

## What gets deployed

| Component | Spec | Purpose |
|---|---|---|
| `payram` (web service) | Docker `payramapp/payram:latest`, 2 vCPU / 4 GB RAM (Pro), Singapore | The PayRam payment gateway |
| `payram-db` (Postgres) | Basic-4GB plan, 2 CPU / 4 GB RAM, Singapore | Application database |
| `payram-data` (disk) | 50 GB, mounted at `/root/payram` | Persistent storage for wallets, keys, logs |

The Blueprint also auto-wires the Postgres connection (`POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DATABASE`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD`) into the PayRam service, sets `SSL_CERT_PATH=""` so Render terminates TLS at its edge, and configures the health check at `/api/v1/health`.

## How it works

1. Render reads `render.yaml` from the root of your repo.
2. It creates the Postgres database first, then the web service.
3. Render pulls the `payramapp/payram` Docker image and runs it.
4. Database credentials are injected as environment variables — you never see or set them manually.
5. You provide one secret at deploy time: `AES_KEY` (the AES-256 encryption key for hot wallets).
6. Render attaches the 50 GB persistent disk and the service comes online behind a `*.onrender.com` URL.

The `autoDeploy: false` flag is intentional — PayRam handles real funds, so new image tags should never roll out automatically. You deploy each version deliberately from the Render dashboard.

## Deploy to Render

### Prerequisites

- A [Render account](https://dashboard.render.com/register) (free to sign up; the Pro plan + Basic-4GB Postgres are paid)
- `openssl` installed locally (for generating the AES key)

### Step 1 — Generate your AES key

PayRam encrypts hot-wallet private keys with AES-256. Generate a key locally — **do not commit it anywhere**:

```bash
openssl rand -hex 32
```

Copy the 64-character hex string. You'll paste it into Render in the next step.

### Step 2 — Create the Blueprint on Render

1. Go to the [Render Dashboard](https://dashboard.render.com).
2. Click **New +** → **Blueprint**.
3. Connect your GitHub account and select this repository: **`amitsaini0001/payram-render-blueprint`**.
   - If it doesn't appear, click **Configure GitHub App** and grant Render access to the repo (it's public, so you can also paste the URL directly: `https://github.com/amitsaini0001/payram-render-blueprint`).
4. Render parses `render.yaml` from this repo and shows you the resources it will create (`payram` web service + `payram-db` Postgres + 50 GB disk).
5. When prompted for `AES_KEY`, paste the value from Step 1.
6. Click **Apply** / **Deploy**.

Render will provision the database, pull the Docker image, attach the disk, and start the service. First boot typically takes 3–5 minutes.

### Step 3 — Verify and configure

Once the service is `Live`, open the service URL Render assigns (e.g. `https://payram-xxxx.onrender.com`) and complete the PayRam setup wizard. When the wizard asks about SSL, choose **Option 3 — External SSL** (Render terminates TLS for you).

Full setup guide: [docs.payram.com/deployment-guide/quick-setup](https://docs.payram.com/deployment-guide/quick-setup)

### Want to customize first?

If you want to change the region, image tag, plan size, or any other setting before deploying, fork this repo, edit `render.yaml` in your fork, and point Render at your fork instead of this one.

## Customizing the blueprint

Fork this repo and edit `render.yaml` in your fork, then point Render's Blueprint flow at your fork. Common things to change:

- **`region`** — change from `singapore` to `oregon`, `frankfurt`, `ohio`, `virginia`, etc. See [Render regions](https://render.com/docs/regions). Both the database and web service should be in the same region.
- **`image.url`** — pin to a specific version tag (e.g. `payramapp/payram:1.2.3`) instead of `:latest` for production. Check [Docker Hub](https://hub.docker.com/r/payramapp/payram/tags) for available tags.
- **`BLOCKCHAIN_NETWORK_TYPE`** — set to `testnet` if you want to evaluate PayRam without touching mainnet funds.
- **`disk.sizeGB`** — increase if you expect heavy log/wallet volume.
- **`plan`** — `pro` is the PayRam minimum. Upgrade to `pro-plus` or higher if you need more CPU/RAM.

## Environment variables

These are set automatically by the blueprint:

| Variable | Source | Notes |
|---|---|---|
| `SERVER` | `PRODUCTION` | PayRam runtime mode |
| `BLOCKCHAIN_NETWORK_TYPE` | `mainnet` | Or `testnet` |
| `AES_KEY` | **You provide at deploy time** | Hot-wallet encryption key — keep this safe |
| `POSTGRES_HOST` / `PORT` / `DATABASE` / `USERNAME` / `PASSWORD` | Auto-wired from `payram-db` | Don't override |
| `POSTGRES_SSLMODE` | `require` | TLS to the managed database |
| `SSL_CERT_PATH` | `""` | Empty — Render handles TLS at the edge |
| `PAYMENTS_APP_SERVER_URL` | `https://x.payram.com` | PayRam's hosted control plane |

## Security notes

- **Never commit `AES_KEY`** to Git. It is configured with `sync: false` so Render prompts for it interactively and stores it encrypted.
- **Back up `AES_KEY` securely** (password manager, KMS, etc.). If you lose it, hot-wallet funds become unrecoverable.
- **Pin the image tag** in production. `:latest` is fine for evaluation but unsafe for a payment gateway.
- **Keep `autoDeploy: false`**. Deploy new versions manually so you can verify each release.
- **Enable database backups** in the Render dashboard once the database is provisioned.

## Links

- This repo — https://github.com/amitsaini0001/payram-render-blueprint
- PayRam website — https://payram.com
- PayRam docs — https://docs.payram.com
- Quick setup guide — https://docs.payram.com/deployment-guide/quick-setup
- PayRam Docker image — https://hub.docker.com/r/payramapp/payram
- Render Blueprint spec — https://render.com/docs/blueprint-spec
- Render dashboard — https://dashboard.render.com

## License

This blueprint is provided as-is for use with PayRam. PayRam itself is governed by its own license — see [payram.com](https://payram.com) for terms.
