# Project Overview

Designed and deployed an Azure Blob Storage backup and disaster recovery soltuion using Terraform for a fictional organization.

The project focuses on protecting business-critical data, enabling recovery from accidential deletion or modification, and optimizing storage costs through automated lifecycle management

## Business Problem

Businesses rely on critical files such as documents, application data, and database backups. Accidental deletion, File modification, and inefficient storage management can lead to data loss, operational disruption, and increased costs.

The goal was to build a centralized, secure, and cost-efficient backup storage solution that provides data protection and recovery capabilites.

## Architecture

The infrastructure was provisied using terraform and organized into reusable modules.

Technologies: 
- Microsoft Azure
- Blob Storage
- Terraform
- PowerShell

Infrastructure Components:
- Azure Resource Group
- Azure Storage Account
- Three Blob Storage containers:
  - Business Documents
  - Application Files
  - Database Backups
- Blob Versioning
- Blob Soft Delete
- Container Soft Delete
- Blob Change Feed
- Storage Lifecycle Management

## Solutions Implemented
- Data Recovery: Enabled Blob Versioning to recover previous file versions and Soft Delete to restore accidentally deleted blobs and containers.
- Storage Optimization: Configured lifecycle management to automatically transition blobs from Hot to Cool after 30 days and Archive after 90 days.
- Security: Enforced HTTPS-only traffic, TLS 1.2, disabled anonymous public blob access, and disabled local user authentication.
- Infrastructure as Code: Used reusable Terraform modules, variables, outputs, and resource dependencies to provision and manage Azure infrastrucutre.
- Validation and Testing: Deployed the Infra, Tested data protection and recovery capabilities, and documented the results.
