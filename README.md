# Google Online Boutique — AWS DevOps Project

This repository uses Google's Online Boutique cloud-native microservices demo as the application workload and the team's AWS infrastructure as the deployment target.

## Application
- Source application: [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Application code, Dockerfiles, Kubernetes manifests and supporting demo files are kept under `microservices/`.
- Review the existing Docker and Kubernetes files before adapting image registries, tags, ports, probes, or AWS-specific settings.

## AWS infrastructure
The transferred AWS Terraform configuration is under `infrastructure/terraform/` and describes the team's existing AWS foundation (VPC, subnets, EKS, node group, ECR, ALB, IAM and CloudWatch).

**Important:** This is a migration copy for review. Do not run `terraform apply` until the team verifies the backend/state, resource names, ECR repository names for Online Boutique, and the plan against the existing AWS resources. The original infrastructure remains in the source repository/branch.

## Intended delivery flow
1. Review and build the service images from the Dockerfiles.
2. Push the required images to Amazon ECR.
3. Update Kubernetes manifests to use the ECR image URIs and confirm EKS can pull private images.
4. Deploy/sync the manifests to the existing EKS cluster (Argo CD/GitOps can be added after manifests are validated).
5. Verify the frontend and service health, then add Prometheus/Grafana monitoring.

## Local development
Follow the upstream Online Boutique README for its supported local setup and prerequisites:
https://github.com/GoogleCloudPlatform/microservices-demo

## Team note
This branch is a migration workspace. Docker and Kubernetes files are retained for review; the old root-level Terraform modules and Jenkinsfile have been removed from this branch.
