---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_ibm_power/installation-config-parameters-ibm-power
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_ibm_power-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:49

## Overview
This page documents the `install-config.yaml` configuration parameters used when deploying OpenShift Container Platform 4.17 on IBM Power (ppc64le) infrastructure. It covers required, network, and optional parameters that must be set before installation, as these cannot be changed post-install.

## Key Concepts
- The `install-config.yaml` is consumed before cluster deployment; parameters are **immutable after installation**
- The current API version is `v1`
- Cluster DNS follows the pattern `<metadata.name>.<baseDomain>`
- IBM Power uses the `ppc64le` architecture — heterogeneous clusters are **not supported**, so all pools must match
- OVN-Kubernetes is the default (and only listed) network plugin; it supports both IPv4 and IPv6
- Dual-stack networking requires both IP families to use the **same network interface** for the default gateway
- Do **not** install a single-stack IPv4 cluster on a host that supports dual-stack networking
- Default compute replicas: **3**; control plane replicas: **3** (or **1** for single-node OpenShift)
- FIPS mode is supported on `ppc64le` but must be installed from a FIPS-enabled RHEL machine
- Workload partitioning (`cpuPartitioningMode: AllNodes`) can only be enabled at install time
- `publish: Internal` is **not supported on non-cloud platforms**

## Commands and Syntax

**Required parameters:**
```yaml
apiVersion: v1
baseDomain: example.com
metadata:
  name: dev
platform: {}          # or powervs for Power VS
pullSecret: '{"auths":{...}}'
```

**Network configuration (with dual-stack example):**
```yaml
networking:
  networkType: OVNKubernetes
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  - cidr: fd00:10:128::/56
    hostPrefix: 64
  serviceNetwork:
  - 172.30.0.0/16
  - fd00:172:16::/112
  machineNetwork:
  - cidr: 10.0.0.0/16
```

**Machine pool configuration:**
```yaml
compute:
- architecture: ppc64le
  hyperthreading: Enabled
  name: worker
  platform: {}
  replicas: 3
controlPlane:
  architecture: ppc64le
  hyperthreading: Enabled
  name: master
  platform: {}
  replicas: 3
```

**Notable optional parameters:**
```yaml
fips: true
sshKey: ssh-ed25519 AAAA...
cpuPartitioningMode: AllNodes
additionalTrustBundle: |
  -----BEGIN CERTIFICATE-----
  ...
capabilities:
  baselineCapabilitySet: vCurrent
  additionalEnabledCapabilities: [...]
credentialsMode: Manual
featureSet: TechPreviewNoUpgrade
```

## Relationships
- **Networking** → OVN-Kubernetes network plugin docs (IPv6/dual-stack limitations)
- **Cluster capabilities** → optional component installation (reduce cluster footprint)
- **Cloud Credential Operator (CCO)** → `credentialsMode` ties to authentication/authorization
- **Workload partitioning** → Scalability and Performance documentation
- **FIPS mode** → RHEL FIPS configuration; not compatible with Azure File storage
- **Image content sources** → disconnected/mirrored installations (registry mirrors)
- **Feature gates** → `featureSet` for enabling tech preview features

## Exam-Relevant Points
- `install-config.yaml` parameters **cannot be changed after installation**
- Default cluster network: `10.128.0.0/14` with `/23` host prefix (510 pod IPs per node)
- Default service network: `172.30.0.0/16`
- Default machine network for IBM Power Virtual Server: `192.168.0.0/24` (differs from the general default `10.0.0.0/16`)
- Control plane replicas must be **3** (or **1** for SNO); compute replicas default to **3**, minimum **2**
- `compute.platform` must match `controlPlane.platform`
- Control plane pool name is `master`; compute pool name is `worker`
- OVN-Kubernetes supports only a **single** IP address block for service network
- In dual-stack, IPv4 and IPv6 must be listed in the **same order** across all network parameters
- Disabling hyperthreading **dramatically decreases** machine performance — capacity planning must account for this
- `cpuPartitioningMode` is install-time only; cannot be enabled or disabled later
- FIPS 140-2/140-3 validation applies to `x86_64`, `ppc64le`, and `s390x` architectures

