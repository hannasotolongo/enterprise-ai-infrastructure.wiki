# Monitoring & Prometheus

The inference service includes application-level instrumentation for monitoring request activity and model inference latency.

## Application Metrics

The FastAPI service tracks operational statistics during inference.

The application records:

- Total prediction requests
- Successful predictions
- Average prediction latency
- Active compute device

These statistics are available through:

`GET /metrics`

## Prometheus Instrumentation

The service also exposes metrics using the Prometheus exposition format.

Endpoint:

`GET /metrics/prometheus`

Prometheus instrumentation is implemented with the Python `prometheus-client` library.

## Metrics

The current instrumentation includes:

### Inference Requests

`inference_requests_total`

Counts the total number of requests sent to the prediction endpoint.

### Successful Predictions

`inference_successes_total`

Counts prediction requests that successfully complete model inference.

### Inference Latency

`inference_latency_seconds`

Records inference latency using a Prometheus histogram.

The histogram provides:

- Latency buckets
- Total observation count
- Cumulative inference time

This structure allows latency distributions to be analyzed rather than tracking only a single average.

## Request Flow

A prediction request follows this instrumentation path:

Client Request  
↓  
FastAPI `/predict`  
↓  
Request Counter Incremented  
↓  
PyTorch Model Inference  
↓  
Latency Recorded  
↓  
Success Counter Incremented  
↓  
Prediction Returned

## Prometheus Integration

The `/metrics/prometheus` endpoint can be scraped by a Prometheus server.

The current project implements the application instrumentation and Prometheus-compatible endpoint. A standalone Prometheus server and visualization platform are not currently deployed as part of the project.

This separation allows the inference service to remain monitoring-compatible without requiring a complete observability stack for local development.