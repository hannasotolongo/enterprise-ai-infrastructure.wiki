# Inference API

The inference layer exposes the trained PyTorch model through a FastAPI application.

The service loads the model when the application starts and provides HTTP endpoints for health checks, predictions, and operational metrics.

## API Service

The application is implemented in:

`src/inference/app.py`

FastAPI provides the HTTP interface, while Uvicorn runs the application server.

The service listens on port:

`8000`

## Health Check

Endpoint:

`GET /`

The health endpoint reports whether the inference service is running and identifies the compute device being used.

Example response:

{
  "status": "healthy",
  "service": "enterprise-ai-inference",
  "device": "cpu"
}

Kubernetes also uses this endpoint for readiness and liveness checks.

## Prediction Endpoint

Endpoint:

`POST /predict`

The endpoint accepts a JSON request containing 10 numerical features.

Example request:

{
  "features": [1,2,3,4,5,6,7,8,9,10]
}

The service converts the features into a PyTorch tensor and performs inference with gradient computation disabled.

Example response:

{
  "prediction": 1,
  "device": "cpu"
}

## Runtime Metrics

Endpoint:

`GET /metrics`

This endpoint exposes application-level inference statistics including:

- Total prediction requests
- Successful predictions
- Average prediction latency
- Active compute device

## Prometheus Metrics

Endpoint:

`GET /metrics/prometheus`

The service also exposes Prometheus-compatible metrics.

Current instrumentation includes:

- Inference request count
- Successful inference count
- Inference latency histogram

The endpoint uses the Prometheus exposition format so that a Prometheus server can scrape the service in a future monitoring deployment.

## API Documentation

FastAPI automatically generates interactive OpenAPI documentation.

When the service is running locally, the Swagger interface is available at:

`http://localhost:8000/docs`

This interface can be used to inspect endpoints and submit test requests directly to the inference service.