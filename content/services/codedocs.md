---
title: "Codebase Documentation"
date: 2026-05-19
summary: "Point at a repo, get back a markdown documentation bundle."
status: "coming-soon"
---

## What it does

Customer provides a GitHub repo URL (with auth token if private). The pipeline clones, analyzes structure, and produces a markdown bundle:

- Top-level `README.md` synthesis.
- An architecture overview document.
- Per-module documentation pages.

Output is uploaded to GCS; the customer receives a signed URL.

## Repo

[codedocs-pipeline](https://github.com/FGL-Services/codedocs-pipeline) *(private)*.

## Runtime

Cloud Run job, triggered by a Pub/Sub message from `platform-api`. Sequential per-job execution — cheaper than Dataflow for the volume.
