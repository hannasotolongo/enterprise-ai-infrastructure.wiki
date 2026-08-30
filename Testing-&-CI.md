# Testing & Continuous Integration

The project uses pytest and GitHub Actions to automatically validate application behavior and container builds.

## Automated Testing

API tests are located in:

`tests/test_api.py`

The test suite validates core inference-service behavior, including:

- Health endpoint availability
- Prediction requests
- Prediction response types
- Invalid request handling
- Runtime metrics

Tests can be executed locally with:

`pytest -q`

## GitHub Actions

Continuous integration is configured in:

`.github/workflows/ci.yml`

The workflow runs automatically for changes pushed to the `main` branch and for pull requests targeting `main`.

## CI Pipeline

Each workflow run performs the following sequence:

Code Change  
↓  
Repository Checkout  
↓  
Python Environment Setup  
↓  
Dependency Installation  
↓  
pytest Test Suite  
↓  
Docker Image Build Validation

## Docker Build Validation

After the automated tests pass, the workflow builds the inference Docker image.

This verifies that changes to the application, dependencies, or container configuration do not prevent the service from being packaged successfully.

## Current CI Scope

The current pipeline provides continuous integration rather than continuous deployment.

It validates application behavior and Docker image construction but does not automatically deploy the application to Kubernetes or AWS.

Deployment automation can be added separately as the infrastructure evolves.