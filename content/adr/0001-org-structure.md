---
title: "ADR 0001 — FGL-Services repo & platform structure"
date: 2026-05-19
status: "accepted"
---

## Context

FGL-Services delivers AI-automated services. We needed a repo and platform structure that:

- Keeps the shared platform plumbing (intake, job state, billing, observability) in one place.
- Lets each service evolve at its own pace without tangling with the others.
- Stays cheap to host while we have few or no customers.
- Reads cleanly to a future engineer or AI agent.

## Decision

**One GitHub organization (`FGL-Services`).** Repos are named with a stable prefix:

- `platform-*` for shared infrastructure (api, shared, infra, web, admin, hub).
- `*-pipeline` for service-specific deliverable producers.
- `.github` for org-level community files and the landing page.

**Shared platform + thin services.** The platform owns customer-facing intake, job state, billing, and observability. Each service repo owns only its pipeline logic.

**Prompts live as a subfolder inside their pipeline repo** (e.g. `codedocs-pipeline/src/codedocs/prompts/v1/`). Folder names version them. Extracting to standalone packages requires a real reason — by default, don't.

**Deployment shape.**

- `platform-api` → Cloud Run (Go, fast cold start, single binary).
- `*-pipeline` → Cloud Run jobs (sequential) or Dataflow (parallel batch) per service needs.
- `platform-web`, `platform-admin`, `platform-hub` → GitHub Pages (free, static).

**Visibility.** Frontends are public source (no backend secrets in them); everything that holds GCP wiring or proprietary pipeline code is private.

## Consequences

- Adding a new service = new `*-pipeline` repo, not a folder inside an existing repo. Forces clean isolation.
- The platform repos are a hard dependency — any breaking change there has to be coordinated across pipelines.
- Public frontends can be redeployed by anyone with repo access without leaking secrets.
- Search across "all services" requires the org search, not a monorepo grep. Acceptable tradeoff.

## Alternatives considered

- **Monorepo.** Rejected: GCP services don't deploy cleanly from a monorepo without extra tooling, and per-service blast radius matters more here than shared refactor convenience.
- **Per-service GitHub org.** Rejected: operational overhead, fragmented branding, no shared platform repos.
- **Prompts in a dedicated repo.** Rejected for now: would force lockstep deploys with the pipelines that use them. Revisit if a prompt is genuinely shared across services.
