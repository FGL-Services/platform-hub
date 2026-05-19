# Roadmap — platform-hub

> This file is the source of truth for this repo's roadmap. `platform-hub` aggregates these into the org-wide view.

## Current focus

Bring the Hugo site online with the minimum viable structure: services catalog, platform catalog, ADR index, roadmap aggregation, placeholder status page. Theme selection and prettification come later.

## Up next

1. Enable GitHub Pages on this repo and confirm the Actions deploy succeeds.
2. Pick a theme (PaperMod) and wire it up as a submodule or Hugo Module.
3. Write a script (or GitHub Action) that pulls per-repo `ROADMAP.md` files into `content/roadmap/`.
4. Add a second ADR documenting the choice of Go for `platform-api` and Python for pipelines.
5. Add a basic custom domain (e.g., `hub.futuregadgetlabs.com`) — decide whether to use it.

## Backlog

- RSS/Atom feed on the roadmap page.
- Search (Hugo's built-in or Pagefind).
- Dark mode polish.
- Per-service architecture diagrams (Mermaid).
- Embed live service status from a real health check endpoint.

## Done

- 2026-05-19: Initial scaffold.

## Won't do

- **Static site generators other than Hugo.** Decision made; revisit only if Hugo becomes a bottleneck.
- **Hosting marketing content.** Brand site lives at futuregadgetlabs.com.
