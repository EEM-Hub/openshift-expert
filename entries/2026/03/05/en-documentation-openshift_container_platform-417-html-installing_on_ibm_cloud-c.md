---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_ibm_cloud/configuring-iam-ibm-cloud
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_ibm_cloud-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:48

## Overview
This page covers configuring Identity and Access Management (IAM) for IBM Cloud when installing OpenShift Container Platform 4.17. Because IBM Cloud does not support storing administrator-level credential secrets in the `kube-system` project, the Cloud Credential Operator (CCO) must be set to **Manual mode**. The page details how to extract and configure the `ccoctl` utility for managing cloud credentials outside the cluster.

## Key Concepts
- **Cloud Credential Operator (CCO)** manages cloud provider credentials as Kubernetes CRDs
- **Manual mode** is the **only supported `credentialsMode`** for IBM Cloud — administrator-level secrets in `kube-system` are not supported
- Manual mode provides **least-privilege** credentials: each cluster component gets only the permissions it requires
- Manual mode also works for environments with **no connectivity to the cloud provider's public IAM endpoint**
- Trade-offs of manual mode: you must **manually reconcile permissions with every upgrade** and **manually supply credentials** for every requesting component
- The `credentialsMode` parameter is set in `install-config.yaml`

## Commands and Syntax

**Extracting the `ccoctl` binary:**

```bash
# 1. Set release image variable
RELEASE_IMAGE=$(./openshift-install version | awk '/release image/ {print $3}')

# 2. Get CCO container image
CCO_IMAGE=$(oc adm release info --image-for='cloud-credential-operator' $RELEASE_IMAGE -a ~/.pull-secret)

# 3. Extract ccoctl binary (use rhel8 or rhel9)
oc image extract $CCO_IMAGE \
  --file="/usr/bin/ccoctl.<rhel_version>" \
  -a ~/.pull-secret

# 4. Make executable
chmod 775 ccoctl

# 5. Verify
./ccoctl
```

- `ccoctl` is a **Linux-only binary** — must run in a Linux environment
- Default extraction uses `ccoctl.rhel8`; specify `rhel9` for RHEL 9 hosts
- The binary is created in the **current directory**, not `/usr/bin/` — must rename or move it
- `$RELEASE_IMAGE` architecture must match the `ccoctl` host architecture

**`ccoctl` supported cloud subcommands:** `aws`, `azure`, `gcp`, `ibmcloud`, `nutanix`

## Relationships
- **Cloud Credential Operator (CCO)** — central component; this page is a prerequisite configuration for IBM Cloud installs
- **install-config.yaml** — where `credentialsMode: Manual` is set
- **Cluster upgrades** — manual mode requires credential reconciliation at each upgrade (see: "Preparing to update a cluster with manually maintained credentials")
- **Post-installation** — API key rotation for IBM Cloud is a related operational task
- **Next step** — leads to "Installing a cluster on IBM Cloud with customizations"

## Exam-Relevant Points
- IBM Cloud **requires** `credentialsMode: Manual` — this is non-negotiable, not optional
- The `ccoctl` utility manages credentials **outside the cluster** when CCO is in manual mode
- `ccoctl` is **Linux-only** and must match the release image architecture
- Manual mode means **no admin-level secret stored in the cluster** — a security benefit
- Manual mode requires **manual credential reconciliation on every upgrade**
- Prerequisites for `ccoctl`: cluster admin access + OpenShift CLI (`oc`) installed

