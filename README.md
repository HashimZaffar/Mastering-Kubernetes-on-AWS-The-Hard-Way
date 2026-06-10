# Kubernetes The Hard Way on AWS

This repository documents a manual Kubernetes cluster build on AWS.

## Phases

1. Local Environment Setup
2. AWS Infrastructure Provisioning
3. Certificate Authority and TLS Certificates
4. Kubernetes Control Plane Setup
5. Kubernetes Worker Node Setup
6. kubectl Configuration
7. Networking and CNI
8. DNS Add-on
9. Smoke Tests
10. Cleanup

## Local Project Layout

- `certs/`: TLS certificates and private keys generated during the build.
- `configs/`: Kubernetes component configuration files.
- `docs/`: Notes, command logs, and phase summaries.
- `kubeconfigs/`: kubeconfig files for users and Kubernetes components.
- `manifests/`: Kubernetes manifests used for testing and add-ons.
- `scripts/`: Small helper scripts only; the build remains manual.
- `terraform/`: AWS infrastructure definitions.

## Default Region

AWS region: `us-east-1`
