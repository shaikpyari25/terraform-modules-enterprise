# Enterprise Terraform Modules Library

## 📦 Description
A centralized library of abstracted Terraform modules designed to provision secure, compliant, and production-ready infrastructure. These modules abstract complex configurations to simplify developer consumption.

## 🏗️ Module Catalog

| Module | Provider | Description | Status |
| :--- | :--- | :--- | :--- |
| `networking-hub-spoke` | Azure | Deploys a Hub-Spoke topology with Azure Firewall and VNET Peering. | ✅ Stable |
| `aks-hardened` | Azure | Provisions a private AKS cluster with Azure CNI and Calico Network Policies. | ✅ Stable |
| `s3-encrypted` | AWS | Creates S3 buckets with default encryption (KMS) and versioning enabled. | 🚧 Beta |
| `rds-ha` | AWS | Provisions Multi-AZ RDS instances with automated backups and read replicas. | ✅ Stable |

## ⚙️ Usage
Modules are sourced directly via Git tags to ensure immutability in production environments.
