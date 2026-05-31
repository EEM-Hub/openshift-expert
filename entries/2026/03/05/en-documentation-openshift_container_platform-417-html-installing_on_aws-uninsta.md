---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_aws/uninstalling-cluster-aws
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_aws-uninsta.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:44

## Overview
This page covers the procedures for removing an OpenShift Container Platform cluster deployed on Amazon Web Services (AWS), including standard installer-provisioned infrastructure teardown, cleanup of short-term credential resources created by the Cloud Credential Operator utility (ccoctl), and deletion of clusters using AWS Local Zone infrastructure with CloudFormation stacks.

## Key Concepts
- **`openshift-install destroy cluster`** is the primary command for removing an IPI (installer-provisioned infrastructure) cluster from AWS
- The installer requires the **`metadata.json`** file in the installation directory to identify and delete cluster resources
- After uninstallation, **manually verify** that all cloud resources were removed — especially for UPI clusters, some resources may remain
- **CCO utility (`ccoctl`)** creates AWS resources (IAM roles, policies, OIDC provider, S3 bucket) for short-term credentials (STS) that must be cleaned up separately after cluster destruction
- AWS Local Zone deployments using **CloudFormation stacks** require additional manual deletion of the Local Zone subnet stack and VPC stack after cluster destruction

## Commands and Syntax

**Standard cluster destruction:**
```bash
./openshift-install destroy cluster \
  --dir <installation_directory> --log-level info
```
- `--log-level`: `info`, `warn`, `debug`, or `error`

**Delete STS/short-term credential resources:**
```bash
ccoctl aws delete \
  --name=<name> \
  --region=<aws_region>
```
- `<name>` must match the name originally used during installation

**Delete Local Zone CloudFormation stacks:**
```bash
aws cloudformation delete-stack --stack-name <local_zone_stack_name>
aws cloudformation delete-stack --stack-name <vpc_stack_name>
```

**Verify CloudFormation stack deletion:**
```bash
aws cloudformation describe-stacks --stack-name <stack_name>
```

## Relationships
- **Cloud Credential Operator (CCO)**: Clusters using STS (short-term credentials) require a separate ccoctl cleanup step after cluster destruction
- **AWS Local Zones**: Clusters deployed into existing VPCs with Local Zone subnets (via CloudFormation) need manual stack deletion
- **IPI vs UPI**: UPI clusters are more likely to leave orphaned resources; IPI cleanup is more automated but still requires verification
- **Installation program**: The same `openshift-install` binary used for installation is required for destruction

## Exam-Relevant Points
- The `metadata.json` file in the installation directory is **required** for cluster deletion — without it, the installer cannot identify resources to remove
- You must use the **same installation program and directory** used during installation to destroy the cluster
- `ccoctl aws delete` is a **separate step** from `openshift-install destroy cluster` — it handles IAM roles, policies, OIDC provider, and S3 bucket created for STS
- For Local Zone deployments, delete order matters: **cluster first**, then **Local Zone stack**, then **VPC stack**
- Always verify resource cleanup in the cloud provider console or CLI after uninstallation
- Log level options: `error`, `warn`, `info`, `debug`

