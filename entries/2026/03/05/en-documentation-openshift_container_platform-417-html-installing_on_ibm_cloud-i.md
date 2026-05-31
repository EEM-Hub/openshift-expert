---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_ibm_cloud/installation-config-parameters-ibm-cloud-vpc
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_ibm_cloud-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:48

## Overview
This page documents all installation configuration parameters available when deploying an OpenShift Container Platform 4.17 cluster on IBM Cloud VPC. Parameters are specified in the `install-config.yaml` file before deployment and cannot be changed after installation. They are organized into required, network, optional, and IBM Cloud-specific categories.

## Key Concepts
- The `install-config.yaml` file is the primary configuration artifact for cluster installation; parameters are **immutable after installation**
- The cluster's full DNS name follows the pattern `<metadata.name>.<baseDomain>`
- A **pull secret** from Red Hat OpenShift Cluster Manager is required to authenticate container image downloads from Quay.io
- Only **IPv4** addresses are supported for networking on IBM Cloud
- The default network plugin is **OVNKubernetes** (a CNI plugin supporting Linux and hybrid Linux/Windows networks)
- Default cluster network: `10.128.0.0/14` with `/23` host prefix (510 pod IPs per node)
- Default service network: `172.30.0.0/16` (OVN-Kubernetes supports only a single service network block)
- Default machine network: `10.0.0.0/16` (except libvirt: `192.168.126.0/24`, Power VS: `192.168.0.0/24`)
- Compute node default replicas: **3** (minimum 2); control plane replicas: **3** (or 1 for SNO)
- **FIPS mode** must be enabled from a RHEL machine already operating in FIPS mode; incompatible with Azure File storage
- Resource groups should be used for **a single cluster only** — the cluster assumes ownership of all resources in the group
- Installer-created resource groups are deleted on uninstall; user-provided resource groups are preserved (only installer-provisioned resources removed)

## Commands and Syntax
**Required parameters:**
```yaml
apiVersion: v1
baseDomain: example.com
metadata:
  name: dev
platform:
  ibmcloud: {}
pullSecret: '{"auths":{"cloud.openshift.com":{"auth":"b3Blb=","email":"you@example.com"},"quay.io":{"auth":"b3Blb=","email":"you@example.com"}}}'
```

**Network configuration:**
```yaml
networking:
  networkType: OVNKubernetes
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  serviceNetwork:
  - 172.30.0.0/16
  machineNetwork:
  - cidr: 10.0.0.0/16
```

**IBM Cloud-specific (boot volume encryption, existing VPC, dedicated hosts):**
```yaml
platform:
  ibmcloud:
    resourceGroupName: existing_resource_group
    networkResourceGroupName: existing_network_resource_group
    vpcName: my-existing-vpc
    controlPlaneSubnets:
    - subnet-1
    computeSubnets:
    - subnet-2
    defaultMachinePlatform:
      bootVolume:
        encryptionKey: "crn:v1:..."
    type: bx2-8x32
    dedicatedHosts:
      profile: cx2-host-152x304
    serviceEndpoints:
    - name: VPC
      url: https://...
```

**Private cluster:**
```yaml
publish: Internal
```

## Relationships
- **Cloud Credential Operator (CCO):** `credentialsMode` controls how cloud credentials are managed (Mint, Passthrough, Manual)
- **Cluster capabilities:** `capabilities.baselineCapabilitySet` controls optional component installation (relates to cluster footprint reduction)
- **Workload partitioning:** `cpuPartitioningMode: AllNodes` isolates platform workloads to reserved CPUs (relates to Scalability and Performance)
- **IBM Key Protect:** Boot volume encryption uses Key Protect root keys via CRN references
- **Existing VPC deployment:** Requires `vpcName`, `controlPlaneSubnets`, `computeSubnets`, and `networkResourceGroupName`; machine network CIDR must contain these subnets
- **Service endpoints:** Can override default public endpoints for IBM Cloud services (COS, DNS, IAM, VPC, etc.) when network restrictions exist

## Exam-Relevant Points
- Parameters in `install-config.yaml` **cannot be changed after installation** — networking parameters especially
- DNS naming convention: `<metadata.name>.<baseDomain>`
- Default network CIDRs: cluster `10.128.0.0/14`, service `172.30.0.0/16`, machine `10.0.0.0/16`
- `hostPrefix: 23` gives **510 pod IPs** per node (2^(32-23) - 2)
- Control plane replicas: **3** (or 1 for SNO); compute replicas: minimum **2**, default **3**
- `compute.platform` must match `controlPlane.platform`
- Control plane machine pool name is `master`; compute machine pool name is `worker`
- `publish: Internal` creates a **private cluster** inaccessible from the internet
- FIPS mode requires the installer to run from a **FIPS-enabled RHEL machine**
- Resource group behavior on uninstall: user-provided groups **preserved**, installer-created groups **deleted**
- `networkResourceGroupName` is required when deploying to an **existing VPC**
- Only **subnet names** (not IDs) are supported for `computeSubnets`
- `serviceEndpoints` allows overriding public endpoints for 9 specific IBM Cloud services

