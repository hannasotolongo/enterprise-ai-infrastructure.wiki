# Enterprise AI Infrastructure Platform

The Enterprise AI Infrastructure Platform is a machine learning infrastructure project for training, packaging, deploying, testing, and monitoring model inference workloads.

The system combines PyTorch model development with MLflow experiment tracking, FastAPI inference, Docker containerization, Kubernetes orchestration, automated testing, GitHub Actions CI, Prometheus compatible metrics, and Terraform infrastructure configuration.

## Architecture

The platform follows this workflow:

PyTorch Model Training  
↓  
MLflow Experiment Tracking  
↓  
Model Artifact  
↓  
FastAPI Inference Service  
↓  
Docker Container  
↓  
Kubernetes Deployment  
↓  
Inference Monitoring & Prometheus Metrics

GitHub Actions provides automated testing and Docker build validation for changes pushed to the repository.

## Documentation

Detailed documentation is organized into the following sections:

- **Architecture** — system components and data flow
- **Model Training & MLflow** — training pipeline and experiment tracking
- **Inference API** — model serving and API endpoints
- **Docker & Kubernetes** — containerization and workload orchestration
- **Monitoring & Prometheus** — inference metrics and observability
- **Testing & CI** — automated testing and GitHub Actions
- **Infrastructure as Code** — Terraform-based AWS infrastructure configuration
- **Performance Benchmarking** — local inference benchmark methodology and results
- **Development Guide** — running and testing the platform locally

## Current Implementation

The current implementation includes:

- PyTorch model training with device-aware execution
- MLflow experiment and artifact tracking
- FastAPI model inference service
- Dockerized inference runtime
- Kubernetes Deployment and Service configuration
- Kubernetes readiness and liveness probes
- CPU and memory resource configuration
- Runtime inference metrics
- Prometheus-compatible metrics endpoint
- Automated API tests with pytest
- GitHub Actions CI with test and Docker build validation
- Local inference performance benchmarking
- Terraform configuration for AWS infrastructure

The project is currently designed as a local infrastructure implementation with cloud infrastructure defined through Terraform. AWS deployment is not assumed unless the Terraform configuration is explicitly applied and validated.