# platform-hub

> Engineering hub for FGL-Services: org-wide roadmap, ADRs, service catalog, status page.

[![Status](https://img.shields.io/badge/status-scaffolding-yellow)]()

Part of the [FGL-Services](https://github.com/FGL-Services) platform. This **is** the canonical engineering hub.

## What this repo does

Hosts the engineering-facing Hugo static site at <https://fgl-services.github.io/platform-hub/>. The site aggregates:

- The org-wide roadmap (rolled up from per-repo `ROADMAP.md` files).
- Architecture Decision Records (ADRs).
- A service catalog describing each customer-facing service.
- A platform catalog describing each shared infrastructure repo.
- A placeholder status page (real wiring is future work).

Per-repo `ROADMAP.md` files remain the **source of truth**. This site is the convenient aggregated view.

## What this repo does NOT do

- Not customer-facing. That's [platform-web](https://github.com/FGL-Services/platform-web).
- Not the internal ops dashboard. That's [platform-admin](https://github.com/FGL-Services/platform-admin).
- Not a marketing/brand site. That's <https://futuregadgetlabs.com>.
- No live service health monitoring yet — the status page is static placeholder content.

## Tech stack

- Hugo (extended, version pinned in `hugo.toml` once chosen — TODO)
- Theme: PaperMod (recommended). Falls back to default if installation is finicky — TODO for owner.
- Deployed via GitHub Actions to the `gh-pages` branch.

## Local development

```sh
# Install Hugo extended: https://gohugo.io/installation/
hugo server -D
# TODO: theme submodule init when PaperMod is wired up
```

## Deployment

GitHub Actions builds on push to `main` and deploys to `gh-pages`. Pages must be enabled in repo settings (Settings → Pages → Source: `gh-pages` branch).

## Related repos

- [.github](https://github.com/FGL-Services/.github) — org landing page links here.
- Every other FGL-Services repo — this site aggregates their `ROADMAP.md` files.

## Roadmap

- This repo's roadmap: [ROADMAP.md](./ROADMAP.md)
- Org-wide aggregated view: <https://fgl-services.github.io/platform-hub/roadmap/>
