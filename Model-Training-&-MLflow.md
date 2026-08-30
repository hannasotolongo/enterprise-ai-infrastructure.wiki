# Model Training & MLflow

## Training Pipeline

Model training is implemented in PyTorch and separated from the inference service so that training and serving can operate independently.

The training pipeline:

- Initializes the PyTorch model
- Selects the available compute device
- Executes the training loop
- Records training loss
- Saves the trained model artifact
- Logs experiment information to MLflow

The trained model is saved to:

`models/model.pth`

This artifact is later loaded by the FastAPI inference service.

## Compute Device Selection

The training pipeline detects available hardware and selects an appropriate PyTorch device.

On supported Apple Silicon systems, training can use Apple's Metal Performance Shaders (MPS) backend. The architecture can also support CUDA-enabled or CPU execution depending on the environment.

## MLflow Experiment Tracking

MLflow is used to record training experiments under:

`enterprise-ai-training`

Each tracked run records information including:

- Number of training epochs
- Learning rate
- Compute device
- Training loss
- Training execution time
- Trained model artifact

This provides a persistent record of model training rather than relying only on terminal output.

## Model Artifact

After training completes, the model state is serialized as a PyTorch artifact.

The artifact is also logged through MLflow and is consumed by the inference layer when the API service starts.

This separates the model development lifecycle from the infrastructure responsible for serving predictions.

## Current Scope

The current model uses a small synthetic classification workload. The purpose of the model is to provide a reproducible workload for developing and testing the surrounding ML infrastructure rather than to optimize predictive performance for a production dataset.