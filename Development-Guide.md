# Development Guide

This guide describes the local development workflow for the Enterprise AI Infrastructure Platform.

## Repository Setup

Clone the repository:

`git clone https://github.com/hannasotolongo/enterprise-ai-infrastructure.git`

Enter the project directory:

`cd enterprise-ai-infrastructure`

## Python Environment

Create a virtual environment:

`python3 -m venv .venv`

Activate it on macOS or Linux:

`source .venv/bin/activate`

Install dependencies:

`pip install -r requirements.txt`

## Train the Model

Run the training pipeline:

`python src/training/train.py`

The training process creates the model artifact used by the inference service and records experiment information through MLflow.

## Run the Inference API

Start the FastAPI service:

`uvicorn src.inference.app:app --host 127.0.0.1 --port 8000`

The API is then available at:

`http://localhost:8000`

Interactive API documentation:

`http://localhost:8000/docs`

## Run Automated Tests

Execute the test suite:

`pytest -q`

The same test suite is executed automatically through GitHub Actions.

## Build the Docker Image

Build the inference container:

`docker build -t enterprise-ai-inference:latest -f docker/Dockerfile .`

## Deploy to Local Kubernetes

Apply the Deployment:

`kubectl apply -f kubernetes/deployment.yaml`

Apply the Service:

`kubectl apply -f kubernetes/service.yaml`

Check workload status:

`kubectl get pods`

Access the service locally:

`kubectl port-forward service/enterprise-ai-service 8000:8000`

## Test a Prediction

Send a prediction request:

`curl -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d '{"features":[1,2,3,4,5,6,7,8,9,10]}'`

## View Metrics

Application metrics:

`http://localhost:8000/metrics`

Prometheus-compatible metrics:

`http://localhost:8000/metrics/prometheus`

## Run the Benchmark

With the inference service running:

`python benchmarks/benchmark_api.py`

## Development Workflow

A typical change follows this workflow:

Modify Code  
↓  
Run Tests Locally  
↓  
Build/Test Container  
↓  
Commit Changes  
↓  
Push to GitHub  
↓  
GitHub Actions CI  
↓  
Review Test and Docker Build Results

## Current Environment

The platform has been developed and tested using a local development environment with Docker and Kubernetes.

Terraform configuration for AWS infrastructure is included separately and should be validated before cloud deployment.