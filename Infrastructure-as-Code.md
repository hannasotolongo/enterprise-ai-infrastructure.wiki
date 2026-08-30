# Infrastructure as Code

The project includes Terraform configuration for defining cloud infrastructure for the AI inference service on AWS.

Terraform files are located in:

`terraform/`

## Terraform Configuration

The infrastructure is separated into:

- `main.tf` — provider and infrastructure resources
- `variables.tf` — configurable infrastructure values
- `outputs.tf` — infrastructure outputs

## AWS Provider

The configuration uses the Terraform AWS provider.

The AWS region is configurable through:

`aws_region`

The current default region is:

`us-east-1`

## Compute Infrastructure

The configuration defines an Amazon EC2 instance as the compute foundation for the inference workload.

The instance type is configurable through:

`instance_type`

The current default is:

`t3.micro`

An Amazon Linux 2023 AMI is selected dynamically rather than using a fixed AMI identifier.

## Network Security

A security group defines inbound and outbound network rules for the instance.

The current configuration includes access for:

- SSH
- FastAPI inference traffic on port 8000

The security configuration is intended for development and requires additional hardening before use in a production environment.

## Terraform Outputs

The configuration exposes infrastructure information including:

- EC2 instance ID
- Public IP address
- Security group ID

## Intended Workflow

Once Terraform tooling and AWS credentials are configured, the infrastructure can follow the standard workflow:

`terraform init`

`terraform validate`

`terraform plan`

Infrastructure creation would then require an explicit:

`terraform apply`

## Current Status

The Terraform configuration has been written as the cloud infrastructure foundation for the project.

It has not yet been validated with the Terraform CLI or applied to an AWS account.

The current configuration therefore represents infrastructure-as-code development rather than a deployed AWS environment.

Before deployment, the security rules should also be hardened and the Terraform configuration validated.