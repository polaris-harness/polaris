---

title: "Configuration"
description: "Environment variables understood by the Polaris API and control tower."
---

# Configuration

All configuration is environment-based. The canonical template is
[`.env.example`](https://github.com/claudioed/polaris/blob/main/.env.example).

## Required secrets

| Variable | Default | Description |
| --- | --- | --- |
| `POLARIS_OIDC_CLIENT_ID` | — | Google OAuth 2.0 client ID. **Required**; the process refuses to start without it. |
| `POLARIS_INGEST_SECRET_KEY` | — | Shared secret for the two ingest endpoints (`X-API-Key`). **Required**. |

## Core runtime

| Variable | Default | Description |
| --- | --- | --- |
| `POLARIS_DATABASE_URL` | `postgres://polaris:polaris@localhost:5432/polaris?sslmode=disable` | PostgreSQL system-of-record connection string. Migrations run automatically at boot. |
| `POLARIS_HTTP_ADDRESS` | `:8080` | Listen address for the HTTP API. |
| `POLARIS_WORKER_INTERVAL_SECONDS` | `10` | Tick interval of the scheduled-collection worker. |

## Identity and authorization

| Variable | Default | Description |
| --- | --- | --- |
| `POLARIS_OIDC_ISSUER` | `https://accounts.google.com` | OIDC issuer used for discovery and JWKS. Startup fails fast if unreachable. |
| `POLARIS_AUTHORIZED_EMAIL` | `claudioed.oliveira@gmail.com` | The only verified Google email authorized on business endpoints. |

## Prometheus provider

| Variable | Default | Description |
| --- | --- | --- |
| `POLARIS_PROMETHEUS_MAX_RESPONSE_BYTES` | `4194304` (4 MiB) | Caps Prometheus query-response size to bound memory use. |

## Docker Compose host ports

Only the *host* side changes; container ports and service-to-service addresses are fixed. Published ports bind to loopback only, so nothing is reachable beyond the host; expose a public domain through the [edge](#edge-caddy) instead.

| Variable | Default |
| --- | --- |
| `POLARIS_POSTGRES_PORT` | `5432` |
| `POLARIS_HTTP_PORT` | `8080` |
| `POLARIS_CONTROL_TOWER_PORT` | `3000` |
| `POLARIS_LANDING_PAGE_PORT` | `8081` |
| `POLARIS_ECOSYSTEM_PORT` | `8082` |
| `POLARIS_ASSETS_CONTROL_PORT` | `8083` (UI at `/assets-control/`, REST at `/api/iqvo-assets-control/`) |
| `POLARIS_ASSETS_CONTROL_MCP_PORT` | `8084` (MCP at `/mcp`) |

The warehouse (IQVO) images are pinned to GitHub release tags and overridable with `LANDING_PAGE_TAG`, `ECOSYSTEM_TAG` and `ASSETS_CONTROL_TAG` (with `ASSETS_CONTROL_MCP_VERSION`, the bare version the MCP card reports). The iqvo-assets-control importer needs a GitHub token for its first import; pass it at start time only: `GITHUB_TOKEN=$(gh auth token) docker compose up -d`.

## Edge (Caddy)

Only active with `docker compose --profile edge up`; see [Deployment](deployment) for the full domain setup.

| Variable | Default | Description |
| --- | --- | --- |
| `POLARIS_DOMAIN` | `polaris-harness.cloud` | Public domain Caddy serves with automatic TLS. DNS must point at the host. |
| `IQVO_DOMAIN` | `iqvo.cloud` | Second public domain on the same edge: the landing page at the root, `/assets` redirecting to the assets-control UI, and the `/assets-control/` + `/api/iqvo-assets-control/` prefixes. DNS must point at the host. |
| `IQVO_ALIAS_DOMAINS` | `iqvo.blog, iqvo.space` | Comma-separated extra hosts that serve the identical IQVO site (same routes as `IQVO_DOMAIN`). DNS must point at the host; Caddy gets a certificate for each. Canonical URLs stay `IQVO_DOMAIN`. |
| `IQVO_WWW_DOMAINS` | `www.iqvo.cloud, www.iqvo.blog, www.iqvo.space` | Comma-separated `www.` hosts that redirect (301) to their apex (two-label domains). DNS must point at the host. |
| `POLARIS_EDGE_HTTP_PORT` | `80` | Host port for HTTP (ACME challenges, redirect to HTTPS). |
| `POLARIS_EDGE_HTTPS_PORT` | `443` | Host port for HTTPS. |

## Control tower (build time)

| Variable | Description |
| --- | --- |
| `VITE_GOOGLE_CLIENT_ID` | Same Google client ID, baked into the Vite build. Compose passes `POLARIS_OIDC_CLIENT_ID` here automatically. |

## Test-only

| Variable | Description |
| --- | --- |
| `POLARIS_SKIP_INTEGRATION` | Set to `1` to skip integration suites. |
| `POLARIS_TEST_DATABASE_URL` | Point integration suites at an already-migrated database instead of testcontainers. |
