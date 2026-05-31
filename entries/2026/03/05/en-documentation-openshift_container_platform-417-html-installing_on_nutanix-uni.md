---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_nutanix/uninstalling-cluster-nutanix
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_nutanix-uni.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:52

## Overview
This page covers the procedure for uninstalling an OpenShift Container Platform cluster deployed on Nutanix using installer-provisioned infrastructure (IPI). It describes the single command needed to tear down all cluster resources and the prerequisites for doing so.

## Key Concepts
- Cluster uninstallation uses the same `openshift-install` binary that was used to deploy the cluster
- The installation directory (containing `metadata.json`) is required for the destroy operation — without it, the installer cannot identify which resources to remove
- After uninstallation, cloud resources may remain — especially for User Provisioned Infrastructure (UPI) clusters — and should be manually verified
- The installer may not be able to remove resources it didn't create or doesn't have access to

## Commands and Syntax
**Destroy a cluster:**
```bash
./openshift-install destroy cluster \
  --dir <installation_directory> --log-level info
```
- `--dir` — path to the directory containing installation files (must include `metadata.json`)
- `--log-level` — controls verbosity: `info`, `warn`, `debug`, or `error`

**Post-destroy cleanup (optional):**
- Delete the `<installation_directory>` and the `openshift-install` binary

## Relationships
- **Installation on Nutanix** — this is the teardown counterpart to the Nutanix IPI installation process
- **IPI vs UPI** — the destroy command is designed for IPI; UPI clusters require extra manual cleanup
- **metadata.json** — generated during install, critical for destroy; links the installation workflow to the uninstallation workflow
- **General cluster lifecycle** — same `destroy cluster` pattern applies across all IPI platforms (AWS, vSphere, Nutanix, etc.)

## Exam-Relevant Points
- The `openshift-install destroy cluster` command requires the original installation directory with `metadata.json`
- You must use the same version of the installer that was used to create the cluster
- UPI clusters may leave behind resources that require manual cleanup after destroy
- Log level options: `info`, `warn`, `debug`, `error`
- Deleting the installation directory and binary after destroy is optional, not automatic

