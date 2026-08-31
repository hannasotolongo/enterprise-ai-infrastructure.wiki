# Testing & CI

## Overview

The project uses pytest for automated API testing and GitHub Actions for continuous integration and container publishing.

Tests validate the inference service before updated container images are published.

## Automated Testing

The test suite is located in:

`tests/test_api.py`

The suite currently includes seven tests covering:

- service health
- prediction requests
- prediction response types
- malformed input
- incorrect feature dimensions
- runtime metrics
- Prometheus-compatible metrics

Run the test suite locally with:

```bash
pytest -q
```

Expected result:

```text
7 passed
```

## GitHub Actions

The CI workflow is defined in:

`.github/workflows/ci.yml`

The workflow runs automatically on pushes and pull requests to the main branch.

The pipeline:

```text
Code Push
   │
   ▼
GitHub Actions
   │
   ▼
Install Dependencies
   │
   ▼
Run pytest
   │
   ▼
Build Docker Image
   │
   ▼
Publish Image to GHCR
```

Container publishing occurs on successful pushes to the main branch.

## Container Registry

The resulting inference image is published to GitHub Container Registry:

`ghcr.io/hannasotolongo/enterprise-ai-inference:latest`

The Kubernetes Deployment references this image and retrieves it from GHCR when creating or updating inference pods.

This workflow has been verified through a successful CI run and Kubernetes rollout.

## Current Scope

The workflow provides continuous integration and automated container publishing.

Deployment to Kubernetes is currently performed separately and is not presented as an automated continuous deployment pipeline.