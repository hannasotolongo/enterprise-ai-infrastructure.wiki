# Docker & Kubernetes

## Overview

The inference service is containerized with Docker and deployed through Kubernetes.

The container packages the FastAPI application, trained PyTorch model, and required Python dependencies into a reproducible runtime environment.

## Docker

The Docker configuration is located at:

`docker/Dockerfile`

Build the image locally with:

```bash
docker build -f docker/Dockerfile -t enterprise-ai-inference .