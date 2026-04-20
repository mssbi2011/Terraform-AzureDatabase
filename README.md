# Azure SQL Single Database - SERVODS

## Introduction

This repository contains Terraform infrastructure-as-code for deploying Azure SQL Single Databases across multiple environments (dev, qa, uat, prod) using Azure DevOps Pipelines.

## Getting Started

### Prerequisites

- [Terraform](https://www.terraform.io/downloads) >= 1.5.0
- [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
- Azure DevOps project with service connections configured

### Repository Structure

```
.
├── .github/
├── Azure/
│   └── SQLDB-SERVODS/
│       ├── azure-pipeline.yaml   # Azure DevOps pipeline
│       ├── backend.tf            # Remote state configuration
│       ├── data.tf               # Data sources
│       ├── main.tf               # Core resources
│       ├── outputs.tf            # Output values
│       ├── variables.tf          # Variable definitions
│       ├── dev.tfvars            # Dev environment values
│       ├── qa.tfvars             # QA environment values
│       ├── uat.tfvars            # UAT environment values
│       └── prod.tfvars           # Prod environment values
└── README.md
```

### Environments

| Environment | SKU | Storage | Zone Redundant |
|-------------|-----|---------|----------------|
| uat         | S3  | 128 GB  | No             |
| prod        | P1  | 256 GB  | Yes            |

## Pipeline Setup

1. Create an Azure DevOps service connection per environment named:
   - `AzureServiceConnection-UAT`
   - `AzureServiceConnection-Prod`

2. Add a pipeline secret variable `SQL_ADMIN_PASSWORD` in Azure DevOps.

3. Ensure a storage account exists for Terraform remote state and update these pipeline variables:
   - `backendResourceGroup`
   - `backendStorageAccount`
   - `backendContainer`

## Deployment Flow

```
Validate → UAT → Prod
```

Each stage depends on the previous one succeeding.
