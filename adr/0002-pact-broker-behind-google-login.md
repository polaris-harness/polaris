# ADR 0002: Pact Broker on the VPS, Google login for people and basic auth for machines

Status: Accepted
Date: 2026-12-14

## Context

The fleet wants consumer-driven contract testing with the open-source Pact Broker. It must run on the
VPS next to the other IQVO services and be reachable at https://iqvo.cloud/pact. The broker has no
OAuth of its own, only HTTP basic auth with one read-write and one read-only user. The pact CLI and CI
publishers cannot do an interactive Google login.

## Decision

- Run `pactfoundation/pact-broker` (pinned to a published release) with its own Postgres, in the
  `pact` compose profile, with no public port.
- Serve it under `/pact` on `IQVO_DOMAIN` only. The broker keeps serving at its root; `PACT_BROKER_BASE_URL`
  puts the prefix in the links it writes and the edge strips it.
- Two doors, both through Caddy:
  - Browsers: `forward_auth` to oauth2-proxy (Google, accounts in `deploy/pact-allowed-emails.txt`). After
    login the edge replaces the request's Authorization header with the broker's read-only login.
  - Machines: a request carrying `Authorization: Basic` goes straight to the broker, which enforces its own
    users. A forged or read-only header cannot write.
- Secrets default to empty so the rest of the compose stack keeps working without them (a required variable
  fails every compose command). The broker's entrypoint refuses to start while either password is empty,
  because the broker alone would run with authentication off; Postgres and oauth2-proxy refuse as well. The
  edge's read-only credential defaults to empty, which makes the broker answer 401.

## Consequences

- Two auth systems guard one service. The Authorization-header route skips the Google login by design.
- The Google OAuth client and all secrets live only in the VPS `.env`.
- Contract data is readable by whoever holds the read-only login; writes need the CI login.
