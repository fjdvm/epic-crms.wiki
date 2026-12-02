# Deployment

Production runs on **Azure Container Apps**; the database is on **Neon**. (Not Vercel.)

## Pipeline (`.github/workflows/container.yml`)

```mermaid
flowchart LR
  PR[Pull request] --> C[changes: docs-only or code]
  C --> K[checks: typegen, tsc, tests]
  K --> S[container smoke test]
  S --> G[ci-gate ✓ required]
  M[Push to main] --> I[build & push image to GHCR]
  I --> D[deploy: new revision, wait Healthy, curl /api/health]
```

1. **changes** — classifies the change as docs-only or code.
2. **checks** (code) — Node 24, `npm ci`, `next typegen`, `tsc --noEmit`, `npm test`.
3. **container-smoke** (pull requests) — builds the image (size limit 450 MiB) and checks: `/api/health` is 200; a page without a session redirects to sign-in; `/api/portal/login` redirects to the Portal; a cron route refuses without its secret.
4. **ci-gate** — the required check for merging.
5. **production-image** (push to `main`) — builds and pushes `ghcr.io/fjdvm/epic-crms:<sha>`.
6. **deploy** — logs into Azure with OIDC, renders the Container App manifest from secrets (it fails naming any missing secret, never its value), rolls out a new revision with probes (startup and liveness on `/api/health`, readiness on `/api/ready`), and waits until it is Healthy.

Pull requests and manual runs never deploy. Deploys never cancel each other. 1–2 replicas, 0.5 vCPU / 1 GiB each.

## Docker image

Three stages on a pinned `node:24-bookworm-slim`: install, build (Next.js standalone output), runtime as user `node` on port 3000 with a `HEALTHCHECK` on `/api/health`. No secrets are baked in; server configuration is read at runtime.

## Secrets

Every key in `.env.example` is a GitHub Actions secret, turned into a Container Apps secret at deploy time, except the public values the workflow fixes. After changing a secret, push to `main` or re-run the workflow to roll it out. Secrets are not rolled back with revisions.

## Rolling back

- **`rollback.yml`** (manual, `main` only): give a commit SHA or image reference; it resolves the image digest, updates only the image, and waits for the revision to be healthy.
- Or reactivate one of the last 10 revisions with `az containerapp revision activate`.

Azure keeps the previous revision running if a deploy fails, and GitHub emails the owner about a failed workflow. Nobody needs to wait for production deployment.

## Database migrations

Applied by hand from `docs/db/*.sql`; see [[Database]].
