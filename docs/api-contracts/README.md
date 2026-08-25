# Backend API Contract Snapshots

Snapshot date: **2026-08-25**

These files are frozen copies of the live OpenAPI specs served by the deployed
backend services. They were captured while all three services were healthy
(HTTP 200) so that the API contract survives any loss of access to the backend
repos or GCP project.

**Treat these specs plus `packages/domain-types` and `packages/api-clients` as
the source of truth for any backend rebuild.** A new backend that implements
these contracts requires zero frontend changes.

## Snapshot files

| File | Service | Version | Live spec URL |
|---|---|---|---|
| `gravii-landing-api.openapi.json` | Landing API (gravii.io waitlist) | 0.1.0 | https://gravii-landing-api-1077809741476.europe-west6.run.app/openapi.json |
| `gravii-user-api.openapi.json` | User API (app.gravii.io) | 0.3.0 | https://gravii-user-api-1077809741476.europe-west6.run.app/openapi.json |
| `gravii-partner-api.openapi.json` | Partner API (partner.gravii.io) | 0.3.0 | https://gravii-partner-api-1077809741476.europe-west6.run.app/openapi.json |

Deployment: Google Cloud Run, region `europe-west6`, project number `1077809741476`.
Source repos (GitHub, access status unverified as of snapshot date):
`Gravii-Dev/gravii-landing-api`, `Gravii-Dev/gravii-user-api`,
`Gravii-Dev/gravii-partner-api`. See also the root [`api-docs.md`](../../api-docs.md).

## Auth models (as deployed)

- **Landing API**: public, no auth. Wallet signature verified server-side where relevant.
- **User API**: wallet-signature auth — `GET /api/v1/auth/challenge` →
  client signs → `POST /api/v1/auth/verify` → session via `GET /api/v1/auth/session`.
- **Partner API**: email OAuth (Google) → Firebase Auth JWT verified by middleware.
  `POST /api/v1/auth/google`, `GET /api/v1/auth/session`, `GET /api/v1/auth/me`.

## Contract gaps: what the frontend calls that the deployed specs do NOT serve

A backend rebuild must cover both the snapshot specs **and** the gaps below
(these are endpoints already wired in `packages/api-clients` that currently
404 or were never deployed).

### Partner API (`packages/api-clients/src/partner.ts`)

Missing from the deployed spec:

- `POST /api/v1/auth/provider/exchange`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`
- `GET /api/v1/dashboard/overview/summary`
- `GET /api/v1/dashboard/labels`, `GET /api/v1/dashboard/labels/filter`
- `GET /api/v1/dashboard/analytics/dex-protocols`, `GET /api/v1/dashboard/analytics/group-stats`
- `GET /api/v1/dashboard/risk/overview`, `GET /api/v1/dashboard/risk/alerts`, `GET /api/v1/dashboard/risk/sybil-clusters`
- `GET|POST /api/v1/populations`, `GET|DELETE /api/v1/populations/{id}`,
  `POST /api/v1/populations/{id}/enrich`, `GET /api/v1/populations/{id}/status`

The partner app currently shows preview/status callouts on the routes backed by
these endpoints. Expected shapes live in `packages/domain-types`
(`analytics.ts`, `labels.ts`, `risk.ts`, `population.ts`, `campaign.ts`).

### User API (`packages/api-clients/src/user.ts`)

Missing from the deployed spec:

- `POST /api/v1/verify/telegram`
- `POST /api/v1/wallet/analyze`, `POST /api/v1/wallet/analyze-evm-kaia`
  (these exist in the legacy monolith repo `Gravii-Dev/gravii-api`, local copy at
  `~/Gravii/gravii-api`, last commit 2026-03-07)

Present in the deployed spec but not yet called by the frontend:
`POST /api/v1/me/xray/checkout-session`.

### Admin API (`packages/api-clients/src/admin.ts`)

**No admin backend is deployed at all.** The backoffice app uses seeded
app-local auth. The frontend client already expects:

- `POST /api/v1/auth/google/exchange`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`
- `GET /api/v1/auth/session`, `GET /api/v1/me`

## Rebuild handoff notes

- Stack of the existing backends: TypeScript, Hono, `@hono/zod-openapi`
  (specs are generated from Zod schemas), `firebase-admin`, `ethers`,
  deployed as containers on Cloud Run. Matching this stack keeps the
  spec-generation workflow, but any stack honoring the contracts works.
- Unknowns that must be recovered or re-provisioned, in priority order:
  GitHub org access, GCP project access (deploy + billing), Firebase project
  (partner auth breaks without it), runtime secrets/env vars
  (data-provider API keys are not documented anywhere in this repo).
- Frontend verification: `bun run check` / `bun run verify` at the repo root,
  plus Playwright E2E (`bun run test:e2e`) act as acceptance tests as
  endpoints come online.

## Refreshing these snapshots

While the services remain reachable:

```bash
for u in landing user partner; do
  curl -s "https://gravii-$u-api-1077809741476.europe-west6.run.app/openapi.json" \
    | python3 -m json.tool > "docs/api-contracts/gravii-$u-api.openapi.json"
done
```
