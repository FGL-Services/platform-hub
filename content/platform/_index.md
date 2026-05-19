---
title: "Platform"
date: 2026-05-19
---

Shared infrastructure that every service runs on.

| Repo | Purpose | Visibility |
| --- | --- | --- |
| [platform-api](https://github.com/FGL-Services/platform-api) | Go backend on Cloud Run; job intake, state, dispatch. | Private |
| [platform-shared](https://github.com/FGL-Services/platform-shared) | Go DTOs and the Claude→BQ logging client. | Private |
| [platform-infra](https://github.com/FGL-Services/platform-infra) | Terraform IaC for GCP. | Private |
| [platform-web](https://github.com/FGL-Services/platform-web) | Customer-facing app (Next.js → Pages). | Public |
| [platform-admin](https://github.com/FGL-Services/platform-admin) | Internal ops dashboard (Next.js → Pages, OAuth-gated). | Public |
| [platform-hub](https://github.com/FGL-Services/platform-hub) | This site. | Public |
