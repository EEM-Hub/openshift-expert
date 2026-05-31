---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installation_overview/installing-fips
source: sources/en-documentation-openshift_container_platform-417-html-installation_overview-ins.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:41

## Overview
OpenShift Container Platform can be installed in FIPS mode to ensure all core components use RHEL cryptographic libraries submitted to NIST for FIPS 140-2/140-3 validation. FIPS mode must be enabled at install time — it cannot be enabled after deployment. The cluster requires a FIPS-capable installation binary and must be installed from a RHEL 9 machine already running in FIPS mode.

## Key Concepts
- **FIPS mode** applies to the entire cluster and must be enabled **before the first boot** of the OS — it cannot be enabled post-deployment
- OCP core components use **RHEL/RHCOS cryptographic libraries** (not their own implementations)
- OCP components are written in **Go** and compiled with **Red Hat's golang compiler**, which calls RHEL/RHCOS crypto libraries when FIPS is enabled
- FIPS is supported only on **x86_64, ppc64le, and s390x** architectures
- **Azure File storage** is incompatible with FIPS mode
- TLS FIPS support is **not yet complete** (planned for future releases)
- The FIPS-capable installer binary is named **`openshift-install-fips`** (distinct from the standard `openshift-install`)
- etcd encryption in FIPS mode uses the **AES CBC** algorithm (applied post-install)
- **CRI-O** is the runtime that ensures containers are aware they run on a FIPS-enabled host

## Commands and Syntax

**Extract FIPS installer from release image:**
```bash
oc adm release extract \
  --registry-config "${pullsecret_file}" \
  --command=openshift-install-fips \
  --to "${extract_dir}" \
  ${RELEASE_IMAGE}
```

**Download FIPS installer from public mirror:**
```bash
# Download
wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/latest-4.17/openshift-install-rhel9-amd64.tar.gz
# Extract
tar -xvf openshift-install-rhel9-amd64.tar.gz
```

**Enable FIPS in install-config.yaml:**
```yaml
fips: true
```

After installation, replace all `openshift-install` commands with `openshift-install-fips`.

## Relationships
- **install-config.yaml**: The `fips: true` setting in this file governs FIPS mode for RHCOS nodes
- **etcd encryption**: After FIPS install, etcd data-at-rest encryption can be applied using AES CBC
- **RHEL worker nodes**: Must have FIPS enabled at OS install time before joining the cluster
- **Storage**: Local storage should use RHEL-provided disk encryption; root filesystem encryption is configurable via node customization
- **Supported platforms**: AWS, Azure (not Azure File), bare metal, GCP, IBM Cloud/Power/Z, RHOSP, vSphere

## Exam-Relevant Points
- FIPS **cannot be enabled after cluster deployment** — must be set at install time
- The installation program must be run from a **RHEL 9 machine already in FIPS mode**
- You must use the **`openshift-install-fips`** binary, not the standard installer
- Supported architectures: **x86_64, ppc64le, s390x** only (not aarch64)
- Set **`fips: true`** in `install-config.yaml`
- **Azure File storage** cannot be used with FIPS mode
- etcd FIPS encryption uses **AES CBC** and is applied **after** cluster installation
- RHEL worker nodes must have FIPS enabled **before their initial boot**
- OCP uses **RHEL cryptographic libraries** (not standalone modules) for FIPS validation
- **CRI-O** is the container runtime that provides FIPS awareness to containers

