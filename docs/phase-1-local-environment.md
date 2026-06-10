# Phase 1: Local Environment Setup

## Goal

Prepare the local machine to provision AWS infrastructure, generate Kubernetes certificates, and interact with the cluster.

## Required Tools

- AWS CLI v2
- Terraform
- kubectl
- OpenSSL
- CFSSL and cfssljson
- jq
- Git

## Local Tool Path

This workstation could not install Homebrew because the current macOS user does not have Administrator/sudo rights. The required tools were installed into the project-local `.local/bin` directory instead.

Before running Phase 1 or Phase 2 commands from this repository, activate the local tool path:

```bash
. scripts/use-local-tools.sh
```

Then verify the tools:

```bash
aws --version
terraform version
kubectl version --client
cfssl version
cfssljson --version
```

## Current Setup Notes

Use these checks before moving to Phase 2:

```bash
aws --version
terraform version
kubectl version --client
openssl version
cfssl version
cfssljson --version
jq --version
git --version
aws sts get-caller-identity
aws configure get region
git status
```

## AWS CLI Configuration

Configure AWS credentials manually after installing the AWS CLI:

```bash
. scripts/use-local-tools.sh
aws configure
```

Use an IAM user intended for this learning project. For a learning environment, `AdministratorAccess` is the simplest policy, but production setups should use least privilege.

Never commit AWS credentials, private keys, Terraform state, or kubeconfig secrets.

Recommended values for this lab:

```text
Default region name: us-east-1
Default output format: json
```

After configuration, confirm the identity:

```bash
aws sts get-caller-identity
aws configure get region
```

## Phase 1 Completion Criteria

- AWS CLI is installed.
- Terraform is installed.
- kubectl is installed.
- OpenSSL is installed.
- CFSSL and cfssljson are installed.
- jq is installed.
- Git repository is initialized.
- `aws sts get-caller-identity` returns the expected AWS account and IAM user.
- `aws configure get region` returns the intended region.

## Phase 2 Preview

Phase 2 provisions the AWS infrastructure:

1. Select the AWS region and availability zones.
2. Define the VPC CIDR.
3. Create public subnets.
4. Add an internet gateway.
5. Add route tables.
6. Create security groups for SSH, Kubernetes API, etcd, kubelet, and node-to-node traffic.
7. Create or import an EC2 key pair.
8. Create controller and worker EC2 instances.
9. Verify SSH access to every instance.
10. Commit Terraform and documentation changes.
