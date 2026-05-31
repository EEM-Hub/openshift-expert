---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_ibm_cloud/uninstalling-cluster-ibm-cloud
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_ibm_cloud-u.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:49

## Overview
This page covers the procedure for removing an OpenShift Container Platform cluster deployed on IBM Cloud using installer-provisioned infrastructure (IPI). It details prerequisites, cleanup of persistent volume claims, API key export, cluster destruction, and CCO credential removal.

## Key Concepts
- Cluster uninstallation on IBM Cloud requires the original installation program and generated installation files (including `metadata.json`)
- PVCs created after cluster deployment are **not** automatically removed during uninstallation
- If the installer created the resource group and PVCs exist, the resource group deletion may fail unless PVCs are manually deleted first
- The `IC_API_KEY` environment variable must be set exactly by name — the installer uses it to remove service IDs created during installation
- After `destroy cluster`, manual CCO (Cloud Credential Operator) credentials must be separately deleted using `ccoctl`
- Always check the cloud provider post-uninstall for leftover resources, especially with UPI clusters

## Commands and Syntax

**List volumes in the installer-created resource group:**
```bash
ibmcloud is volumes --resource-group-name <infrastructure_id>
```

**Delete a volume (PVC):**
```bash
ibmcloud is volume-delete --force <volume_id>
```

**Export API key:**
```bash
export IC_API_KEY=<api_key>
```

**Destroy the cluster:**
```bash
./openshift-install destroy cluster \
  --dir <installation_directory> --log-level info
```
- Log levels: `info`, `warn`, `debug`, `error`

**Delete CCO service IDs:**
```bash
ccoctl ibmcloud delete-service-id \
  --credentials-requests-dir <path_to_credential_requests_directory> \
  --name <cluster_name>
```
- Add `--enable-tech-preview` if `TechPreviewNoUpgrade` feature set was enabled

## Relationships
- **Cloud Credential Operator (CCO):** `ccoctl` manages IBM Cloud service IDs for credential requests — ties to CCO and manual credential mode
- **Installer-Provisioned Infrastructure (IPI) vs UPI:** Uninstall process differs; UPI may leave more orphaned resources
- **Persistent Volumes:** IBM Cloud VPC volumes tied to PVCs must be cleaned up separately, connecting to storage and VPC infrastructure topics
- **Resource Groups:** IBM Cloud resource groups scope cluster resources; PVC leftovers can block group deletion

## Exam-Relevant Points
- The `metadata.json` file in the installation directory is **required** for cluster deletion
- The environment variable must be named exactly `IC_API_KEY` — not a generic name
- PVCs created post-install are **not** cleaned up by `openshift-install destroy cluster`
- CCO credential cleanup (`ccoctl ibmcloud delete-service-id`) is a **separate manual step** after cluster destruction
- The `--enable-tech-preview` flag on `ccoctl` is required when `TechPreviewNoUpgrade` features were used
- Post-uninstall verification of cloud resources is recommended, especially for UPI

