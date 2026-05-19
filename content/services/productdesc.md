---
title: "Product Description Rewrites"
date: 2026-05-19
summary: "Upload product CSV, get rewritten SEO-optimized descriptions back."
status: "coming-soon"
---

## What it does

Customer uploads a CSV (Shopify or Amazon, auto-detected). The pipeline:

1. Detects schema and source platform.
2. Rewrites descriptions per row via Claude (parallel via Beam DoFn).
3. Emits a CSV in the original platform's expected format.

Output is uploaded to GCS; the customer receives a signed URL.

## Repo

[productdesc-pipeline](https://github.com/FGL-Services/productdesc-pipeline) *(private)*.

## Runtime

Dataflow Flex Template — parallel batch processing scales with row count.
