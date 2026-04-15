# Mission Control Deployment (AWS EKS + Terraform)

This repository provisions a fully functional DataStax Mission Control environment on AWS EKS using Terraform and Helm.

---

## 🚀 What This Deploys

- AWS EKS cluster (Amazon Linux 2023 node groups)
- cert-manager
- DataStax Mission Control (v1.18.0)
- Supporting services:
  - Dex (authentication)
  - Mimir (metrics)
  - Loki (logging)
  - MinIO (object storage)

---

## 📋 Prerequisites

### Required tools

- Terraform >= 1.5
- AWS CLI configured (`aws configure`)
- kubectl
- Helm

### AWS Permissions

The user/role must be able to:
- Create EKS clusters
- Create IAM roles/policies
- Create VPC resources
- Create EBS volumes

---

## ⚙️ Configuration

Create a `terraform.tfvars` file:

```hcl
cluster_name = "your-cluster-name"
user_email   = "your-email@example.com"
license_id   = "your-replicated-license-id"



----------------------

## ▶️ Deployment

### 1. Initialize Terraform

```bash
terraform init
```

### 2. Apply Infrastructure

```bash
terraform apply
```

---

## ✅ Validation

After deployment completes:

### Check Helm status

```bash
helm status mission-control -n mission-control
```

Expected:

```text
STATUS: deployed
```

---

### Check pods

```bash
kubectl get pods -n mission-control
```

Expected:

* All long-running pods → `1/1 Running`
* Some jobs → `Completed`

---

## ⚠️ Notes

* TLS for Mimir is configured using a placeholder secret (`mimir-tls`)
* `ruler-config` ConfigMap is automatically created via Terraform
* This deployment is intended for **POC / non-production use**

---

## 🧹 Cleanup

To destroy all resources:

```bash
terraform destroy
```

---

## 📌 Known Considerations

* First deployment may take several minutes for all pods to stabilize
* Metrics Server / dashboard components are optional and may require cleanup if namespace conflicts occur
* For production use:

  * Replace dummy TLS secrets
  * Configure proper ingress + certificates
  * Integrate external identity provider for Dex

---

## 📞 Support

For issues, review:

```bash
kubectl get pods -n mission-control
kubectl logs -n mission-control <pod-name>
```

---

````

---

# 🎯 Final sanity check before shipping

Make sure:

```bash
terraform apply   ✅ no errors
helm status       ✅ deployed
kubectl pods      ✅ all running
````

---
