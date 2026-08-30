# Performance Benchmarking

The project includes a lightweight benchmark for measuring inference API response latency.

The benchmark is located in:

`benchmarks/benchmark_api.py`

## Benchmark Method

The benchmark sends repeated HTTP prediction requests to the running inference service and records the response time for each request.

It reports:

- Number of requests
- Average response time
- Fastest response time
- Slowest response time

## Running the Benchmark

The inference service must first be running and accessible on port 8000.

The benchmark can then be executed with:

`python benchmarks/benchmark_api.py`

## Local Benchmark Results

A warm local Kubernetes benchmark using 20 prediction requests produced approximately:

- Requests: 20
- Average response time: 0.0025 seconds
- Fastest response time: 0.0015 seconds
- Slowest response time: 0.0179 seconds

An earlier run included a slower initial request, demonstrating the difference between startup or cold-request behavior and subsequent warm inference requests.

## Interpreting the Results

These measurements were collected in a local development environment and are intended to validate the inference pipeline and provide a basic performance baseline.

They should not be interpreted as production or cloud performance measurements.

Network conditions, hardware, workload size, concurrency, container resources, and deployment architecture can significantly affect production inference latency.

## Future Benchmarking

The benchmarking layer can be expanded to evaluate:

- Concurrent requests
- Throughput
- Percentile latency such as p50, p95, and p99
- Sustained load
- Kubernetes scaling behavior
- Cloud deployment performance

These measurements would provide a more complete view of service performance under realistic workloads.