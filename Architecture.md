# System Architecture

The platform separates model development, inference serving, containerization, orchestration, observability, testing, and infrastructure configuration into independent components.

## Architecture Flow

PyTorch Training
      ↓
MLflow Experiment Tracking
      ↓
Trained Model Artifact
      ↓
FastAPI Inference Service
      ↓
Docker Image
      ↓
Kubernetes Deployment
      ↓
Kubernetes Service
      ↓
Prediction Requests

                    ↘
              Runtime Metrics
                    ↓
          Prometheus Endpoint


GitHub Repository
      ↓
GitHub Actions
      ↓
Automated Tests
      ↓
Docker Build Validation


Terraform
      ↓
AWS Infrastructure Configuration

## 1. Model Training

The training pipeline is implemented with PyTorch.

Training executes on an available compute device and produces a serialized model artifact that can later be loaded independently by the inference service.

MLflow records experiment information including training parameters, loss, execution time, and the resulting model artifact.

## 2. Model Serving

The trained model is loaded by a FastAPI application that provides an HTTP interface for inference.

The service exposes endpoints for:

- Health checks
- Model predictions
- Runtime inference metrics
- Prometheus-compatible metrics

Prediction requests are converted into PyTorch tensors and passed through the loaded model without gradient computation.

## 3. Containerization

The inference service is packaged into a Docker image.

The container includes the Python runtime, project dependencies, inference application, and trained model artifact.

Uvicorn runs the FastAPI application inside the container on port 8000.

## 4. Kubernetes Orchestration

Kubernetes manages the inference container through a Deployment.

The Deployment defines:

- Container image
- Application port
- Readiness probe
- Liveness probe
- CPU requests and limits
- Memory requests and limits

A Kubernetes Service exposes the inference workload and routes requests to the application pods.

## 5. Observability

The inference application records operational metrics including request volume, successful predictions, and inference latency.

A Prometheus-compatible endpoint exposes metrics using the Prometheus exposition format, allowing the service to be integrated with a Prometheus-based monitoring system.

## 6. Automated Validation

pytest provides automated API testing for health checks, prediction behavior, response types, invalid input handling, and runtime metrics.

GitHub Actions executes the test suite when changes are pushed to the main branch or submitted through a pull request.

The CI workflow also builds the Docker image to verify that the inference service remains containerizable after code changes.

## 7. Infrastructure as Code

Terraform configuration defines an AWS infrastructure foundation for the inference service.

The current configuration includes EC2 compute and network security configuration.

The Terraform configuration represents infrastructure-as-code development and has not yet been used to claim a production AWS deployment.

## Design Approach

The architecture keeps the major platform responsibilities separated:

- Training produces model artifacts.
- MLflow records experiments and artifacts.
- FastAPI provides the inference interface.
- Docker provides a reproducible application runtime.
- Kubernetes manages the containerized workload.
- Prometheus-compatible instrumentation exposes operational metrics.
- pytest validates application behavior.
- GitHub Actions automates repository validation.
- Terraform defines cloud infrastructure.

This separation allows individual components to be modified or extended without requiring the entire platform to be redesigned.