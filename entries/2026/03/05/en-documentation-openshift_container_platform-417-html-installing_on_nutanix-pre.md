---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_nutanix/preparing-to-install-on-nutanix
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_nutanix-pre.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:52

## Overview
This page covers the prerequisites and preparation steps for installing OpenShift Container Platform 4.17 on Nutanix infrastructure. It details version requirements, account privileges, resource needs, networking configuration, and the setup of the Cloud Credential Operator (CCO) utility (`ccoctl`) required for manual credential management.

## Key Concepts
- **Nutanix AOS** and **Prism Central** are the two infrastructure components with minimum version requirements
- OpenShift can be installed on **on-premise Nutanix**, **NC2 on AWS**, or **NC2 on Azure**
- A **Custom Cloud Native role** can be created in Prism Central for least-privilege access instead of using a full admin account
- The CCO must be set to **manual mode** for Nutanix installations — this is not optional
- **AHV IPAM** or **DHCP** must provide persistent IP addresses to cluster machines
- **Nutanix Flow Virtual Networking** is supported but must be enabled on AHV before installation
- A standard installation creates: 1 bootstrap node (temporary), 3 control plane nodes, 3 compute machines, 1 disk image, 1 label
- Minimum **800 GB storage** required; installation uses **856 GB** (reduced after bootstrap teardown)

## Commands and Syntax
**Extracting and configuring `ccoctl`:**
```bash
# Get release image
RELEASE_IMAGE=$(./openshift-install version | awk '/release image/ {print $3}')

# Get CCO image
CCO_IMAGE=$(oc adm release info --image-for='cloud-credential-operator' $RELEASE_IMAGE -a ~/.pull-secret)

# Extract ccoctl binary (use rhel8 or rhel9)
oc image extract $CCO_IMAGE \
  --file="/usr/bin/ccoctl.<rhel_version>" \
  -a ~/.pull-secret

# Make executable
chmod 775 ccoctl
```

**DNS records required:**
| Record | Format |
|--------|--------|
| API VIP | `api.<cluster_name>.<base_domain>.` |
| Ingress VIP | `*.apps.<cluster_name>.<base_domain>.` |

## Relationships
- **Cloud Credential Operator (CCO)**: Nutanix requires manual mode, connecting to the broader CCO framework used across AWS, Azure, GCP, IBM Cloud
- **Installer-Provisioned Infrastructure (IPI)**: This is the IPI flow for Nutanix; the installer manages VM creation
- **Networking**: Ties into standard OCP networking (API VIP, Ingress VIP, DNS) consistent across all platforms
- **NTP**: Recommended for clock synchronization — same concern as other on-prem platforms (vSphere, bare metal)
- **`ccoctl` utility**: Shared tool across multiple cloud providers; the `nutanix` subcommand is Nutanix-specific

## Exam-Relevant Points
- **Minimum versions**: Nutanix AOS **6.5.2.7+**, Prism Central **pc.2022.6+**
- **CCO mode for Nutanix is always manual** — this is a distinguishing requirement vs. other platforms
- **Two VIPs required**: one for API, one for Ingress — specified at install time
- **DNS A/AAAA or CNAME** records: `api.<cluster>.<domain>` and `*.apps.<cluster>.<domain>` must be resolvable both externally and from within the cluster
- **Standard cluster**: 3 control plane + 3 compute + 1 temporary bootstrap = 7 VMs during install, 6 after
- **800 GB minimum storage** for a standard cluster
- **`ccoctl` is a Linux-only binary** — must run in a Linux environment
- The `ccoctl` binary defaults to `ccoctl.rhel8` if no RHEL version is specified
- NTP server access via DHCP is **recommended but not required**

