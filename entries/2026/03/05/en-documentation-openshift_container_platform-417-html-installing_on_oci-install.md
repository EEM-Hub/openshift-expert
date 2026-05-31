---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_oci/installing-oci-agent-based-installer
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_oci-install.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:53

## Overview
This page covers installing an OpenShift Container Platform 4.17 cluster on Oracle Cloud Infrastructure (OCI) using the Agent-based Installer. The Agent-based Installer provides Assisted Installation capabilities for both connected and disconnected environments, supporting VMs and bare-metal machines on OCI. The process involves creating OCI resources, generating an agent ISO image from configuration files, uploading it to OCI Object Storage, and booting compute instances to form the cluster.

## Key Concepts
- **Agent-based Installer** combines the ease of Assisted Installation with the ability to install in connected or disconnected environments
- **External platform type**: OCI is set as `platformName: oci` under `platform.external` in `install-config.yaml`, with `cloudControllerManager: External`
- **Minimal ISO vs Full ISO**: Minimal ISO is < 150 MB (excludes rootfs); full ISO is > 1 GB (includes rootfs). Disconnected environments use the minimal ISO + separately hosted rootfs
- **rootfs image**: Required for booting, recovering, and repairing RHCOS; downloaded into system memory at boot time
- **rendezvousIP**: An IPv4 address from the VCN CIDR that must match at least one booted instance's IP
- **OCI Compute flexible shapes**: Customizable OCPUs and memory resources for VMs
- **Block Volume VPUs (Volume Performance Units)**: Sizing guidance — test: 100 GB / 20-30 VPUs; basic: 500 GB / 60 VPUs; heavy production: 500+ GB / 100+ VPUs
- **Boot disk recommendation**: NVMe or SSD for low latency and high throughput
- **Supported architectures**: 64-bit x86 (`amd64`) and 64-bit ARM (`arm64`)
- **OCI Dedicated Region**: Treated the same as any standard OCI region for deployment
- **UEFI boot mode**: Custom image must be configured to boot in UEFI mode

## Commands and Syntax

**Create installation directory:**
```bash
mkdir ~/<directory_name>
```

**Generate agent ISO image:**
```bash
./openshift-install agent create image --log-level debug
```
This creates `auth/kubeadmin-password`, `auth/kubeconfig`, and the rendezvousIP file.

**Check openshift-install binary version (important for disconnected):**
```bash
./openshift-install version
```

**install-config.yaml (key sections):**
```yaml
platform:
  external:
    platformName: oci
    cloudControllerManager: External
networking:
  networkType: OVNKubernetes
  machineNetwork:
  - cidr: <ip_address_from_cidr>
controlPlane:
  architecture: amd64  # or arm64
  replicas: 3
compute:
  - architecture: amd64
    replicas: 0
```

**agent-config.yaml:**
```yaml
apiVersion: v1beta1
metadata:
  name: <cluster_name>
  namespace: <cluster_namespace>
rendezvousIP: <ip_address_from_CIDR>
bootArtifactsBaseURL: <server_URL>  # disconnected only
```

**DNS records required (A records):**
- `api.<cluster_name>.<base_domain>` → apiVIP (API load balancer)
- `api-int.<cluster_name>.<base_domain>` → apiVIP (API load balancer)
- `*.apps.<cluster_name>.<base_domain>` → ingressVIP (Ingress load balancer)

## Relationships
- **Agent-based Installer**: General-purpose installer also used for on-premise bare metal; OCI is one target platform
- **External platform**: OCI uses the same `platform.external` mechanism as other non-integrated cloud providers
- **OVNKubernetes**: Default network type used for OCI installations
- **RHCOS**: The underlying OS for all cluster nodes
- **Zero Touch Provisioning (ZTP)**: Agent-based Installer can generate or accept ZTP custom resources
- **Disconnected environments**: Requires mirror registry, rootfs hosted on a web server, and specific firewall rules
- **Firewall configuration**: Shares the same registry allowlist requirements as other OCP installations (quay.io, registry.redhat.io, etc.)
- **Terraform**: OCI resources can be provisioned via Oracle-provided Terraform stacks

## Exam-Relevant Points
- Platform type for OCI is `external` with `platformName: oci` and `cloudControllerManager: External` — not a native integrated platform
- DNS records must be type `A` records; `api`, `api-int`, and `*.apps` records are all required
- The `rendezvousIP` must match an actual instance IP from the VCN CIDR
- Supported cluster topologies on OCI: single-node, HA (3 control plane + 2 compute minimum), compact 3-node (3 control plane only)
- Disconnected installs require `bootArtifactsBaseURL` in `agent-config.yaml` and separate rootfs upload
- Custom manifests go in an `openshift/` subdirectory; do NOT move `install-config.yaml` or `agent-config.yaml` into it
- The `openshift-install` binary must reference your local mirror registry (not a shared registry) for disconnected installs
- Firewall allowlist must include `registry.redhat.io`, `quay.io`, `cdn.quay.io` (or `*.quay.io`), and Telemetry URLs unless Telemetry is disabled
- ISO must boot in UEFI mode on OCI
- VPU sizing for block volumes is critical for performance — reserve additional VPUs for updates and scaling

