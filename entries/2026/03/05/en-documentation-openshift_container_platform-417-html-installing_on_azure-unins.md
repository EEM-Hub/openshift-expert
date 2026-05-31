---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_azure/uninstalling-cluster-azure
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_azure-unins.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:46

## Overview
This page covers the procedures for removing an OpenShift Container Platform cluster deployed on Microsoft Azure, including both the standard cluster teardown using the installer and the cleanup of short-term credential resources created by the Cloud Credential Operator utility (`ccoctl`).

## Key Concepts
- **Installer-provisioned infrastructure (IPI)** clusters can be removed using the same `openshift-install` binary that created them
- The installer requires the original `metadata.json` file from the installation directory to identify and delete cluster resources
- **User Provisioned Infrastructure (UPI)** clusters may leave behind resources the installer cannot access or did not create — manual verification is required
- **Short-term credentials** managed outside the cluster (via `ccoctl`) create additional Azure resources (OIDC resource groups, etc.) that are **not** removed by the standard uninstall and require separate cleanup
- After uninstallation, always verify in the Azure portal/CLI that all resources were properly deleted

## Commands and Syntax

**Standard cluster teardown:**
```bash
./openshift-install destroy cluster \
  --dir <installation_directory> --log-level info
```
- `--dir` — path to the directory containing cluster definition files (must include `metadata.json`)
- `--log-level` — accepts `info`, `warn`, `debug`, or `error`

**Cleaning up ccoctl-managed Azure resources:**
```bash
ccoctl azure delete \
  --name=<name> \
  --region=<azure_region> \
  --subscription-id=<azure_subscription_id> \
  --delete-oidc-resource-group
```
- `--name` — must match the name originally used during installation
- `--region` — Azure region where resources were created
- `--subscription-id` — Azure subscription ID
- `--delete-oidc-resource-group` — removes the OIDC resource group created for short-term credentials

## Relationships
- **Installation process** — uses the same `openshift-install` binary and installation directory artifacts produced during cluster creation
- **Cloud Credential Operator (CCO)** — when Azure AD Workload Identity (short-term credentials) is used, `ccoctl` creates resources that outlive the cluster and must be separately deleted
- **UPI vs IPI** — UPI clusters have higher risk of orphaned resources since the installer didn't create all of them
- **Azure resource management** — ties into Azure subscription, resource group, and OIDC configuration concepts

## Exam-Relevant Points
- The `openshift-install destroy cluster` command requires the **original installation directory** containing `metadata.json` — without it, the cluster cannot be programmatically removed
- UPI clusters may leave orphaned resources that require **manual cleanup** in the cloud provider
- When short-term credentials (Azure AD Workload Identity) are used, you must run `ccoctl azure delete` **after** the standard uninstall to clean up OIDC resources
- The `--log-level` flag supports four values: `info`, `warn`, `debug`, `error`
- Deleting the installation directory after teardown is optional but recommended for cleanup

