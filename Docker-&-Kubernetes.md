# Docker & Kubernetes

The inference service is packaged with Docker and deployed as a Kubernetes workload.

## Docker Container

The Docker configuration is located at:

`docker/Dockerfile`

The image:

- Uses Python 3.12 as the runtime
- Installs project dependencies
- Copies the inference application and model artifact
- Exposes port 8000
- Starts the FastAPI service with Uvicorn

The container can be built with:

`docker build -t enterprise-ai-inference:latest -f docker/Dockerfile .`

Containerization provides a consistent environment for running the inference service independently of the host development environment.

## Kubernetes Deployment

The Kubernetes Deployment is defined in:

`kubernetes/deployment.yaml`

The Deployment manages the inference container and specifies the configuration required to run the service.

The current configuration includes:

- Inference container image
- Port 8000
- Readiness probe
- Liveness probe
- CPU resource requests and limits
- Memory resource requests and limits

## Health Probes

Kubernetes uses the FastAPI health endpoint to evaluate application health.

Readiness checks determine whether the application is ready to receive traffic.

Liveness checks determine whether the application remains operational.

Both checks use:

`GET /`

## Resource Management

The Deployment defines resource requests and limits for the inference container.

Current requests:

- CPU: 100m
- Memory: 256Mi

Current limits:

- CPU: 1
- Memory: 1Gi

These settings provide Kubernetes with information for workload scheduling and resource control.

## Kubernetes Service

The service configuration is defined in:

`kubernetes/service.yaml`

The Service selects the inference application pods and routes traffic to port 8000.

The current implementation uses a NodePort service for local Kubernetes testing.

## Local Deployment

The Kubernetes manifests can be applied with:

`kubectl apply -f kubernetes/deployment.yaml`

`kubectl apply -f kubernetes/service.yaml`

Deployment status can be inspected with:

`kubectl get pods`

`kubectl get services`

For local access, the service can be forwarded to the development machine:

`kubectl port-forward service/enterprise-ai-service 8000:8000`

The inference API can then be accessed through:

`http://localhost:8000`

## Current Deployment Scope

The Kubernetes workload has been tested using a local Kubernetes cluster.

The current Deployment references a locally built Docker image. Publishing the image to a container registry is a planned improvement that would allow Kubernetes environments to retrieve the image without requiring it to be built on the host machine.