# AGENTS.md — platform-hub

## Purpose

This repo is the engineering hub for FGL-Services. It produces a Hugo static site that aggregates the org-wide roadmap, ADRs, and a catalog of services and platform repos. It exists so engineers (and AI agents) have a single landing place to orient themselves across the org.

## Where this fits in the bigger picture

FGL-Services is a platform for AI-automated services. A request flows:

1. Customer submits via drag-and-drop in `platform-web` →
2. `platform-api` (Go, Cloud Run) validates, creates a job, publishes to Pub/Sub →
3. Service-specific pipeline runs (e.g. `codedocs-pipeline`, `productdesc-pipeline`) →
4. Pipeline writes output to GCS, publishes completion event →
5. Customer receives signed URL.

`platform-hub` is **documentation only**. It does not participate in the request flow at runtime.

## Tech stack and key dependencies

- Hugo (extended).
- Theme: PaperMod (recommended) — TODO for owner.
- GitHub Actions for build/deploy: `peaceiris/actions-hugo` + `peaceiris/actions-gh-pages`.

## Conventions

- **Content layout:** `content/services/`, `content/platform/`, `content/roadmap/`, `content/status/`, `content/adr/`.
- **Naming:** kebab-case filenames; ADRs prefixed with zero-padded number (`0001-...`).
- **Front matter:** every content page has a `title`, `date`, and (where applicable) `summary`.
- **Testing approach:** none for static content. CI runs `hugo --gc --minify` and fails on build errors.
- **Error handling:** N/A (static site).
- **Logging/observability:** N/A in-repo. Org-wide expectation: every Claude API call in any service repo MUST log to BigQuery via the shared logger; pipelines must emit job state events to Pub/Sub.

## What to read first

1. `README.md`
2. `hugo.toml`
3. `content/_index.md`
4. `content/adr/0001-org-structure.md`
5. `.github/workflows/deploy.yml`

## Roadmap location

- This repo: [ROADMAP.md](./ROADMAP.md).
- Aggregated view (built from this repo): `content/roadmap/_index.md`.

## Out of scope

- Customer-facing UI or product surfaces.
- Live monitoring / paging / alerts.
- Hosting any runtime service or API.

## Cost discipline

Claude API costs are the primary variable cost across FGL-Services. This repo doesn't make Claude calls, but maintainers of *this* repo should still keep the convention in mind when documenting:

- Every Claude API call elsewhere MUST log token usage to BigQuery.
- Prefer batching where the model supports it.
- Document cost-relevant decisions as ADRs here.
