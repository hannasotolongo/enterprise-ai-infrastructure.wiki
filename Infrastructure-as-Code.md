# Infrastructure as Code

## Overview

Terraform is used to define the AWS infrastructure foundation for the inference service.

The configuration separates infrastructure definitions from application code and allows cloud resources to be managed through version-controlled configuration.

## Terraform Configuration

Terraform files are located in:

```text
terraform/
├── main.tf
├── variables.tf
└── outputs.tf
```

## AWS Resources

The current Terraform configuration defines:

- AWS provider configuration
- EC2 compute instance
- security group for inference traffic
- configurable AWS region
- configurable EC2 instance type
- infrastructure outputs

The security group permits traffic to the inference API on port `8000`.

Direct public SSH access is not configured.

## Variables

Infrastructure settings are configurable through Terraform variables, including:

- AWS region
- EC2 instance type

This allows infrastructure parameters to be changed without modifying the primary resource definitions.

## Outputs

Terraform exposes infrastructure information including:

- EC2 instance ID
- public IP address
- security group ID

## Validation

The Terraform configuration has been successfully initialized, formatted, and validated with the Terraform CLI.

Commands used:

```bash
terraform init
terraform fmt
terraform validate
```

The configuration passes Terraform validation.

## Current Scope

The Terraform configuration defines an AWS compute and networking foundation but has **not been applied to AWS**.

The current project therefore demonstrates validated infrastructure-as-code configuration without claiming a live AWS deployment.

A production architecture could extend this configuration with components such as load balancing, private networking, managed Kubernetes, centralized monitoring, and more restrictive network controls.