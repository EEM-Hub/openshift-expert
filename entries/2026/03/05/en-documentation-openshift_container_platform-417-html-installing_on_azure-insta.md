---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_azure/installation-config-parameters-azure
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_azure-insta.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:46

## Overview
This page documents all installation configuration parameters available in the `install-config.yaml` file when deploying OpenShift Container Platform 4.17 on Microsoft Azure. Parameters are organized into required, network, optional, and Azure-specific categories. Once the cluster is installed, these parameters cannot be changed.

## Key Concepts

- **install-config.yaml** is the primary configuration file for OCP installation; values are immutable after deployment
- **Required parameters**: `apiVersion` (v1), `baseDomain`, `metadata.name`, `platform`, `pullSecret`
- **Cluster DNS format**: `<metadata.name>.<baseDomain>`
- **Default network plugin**: OVNKubernetes (CNI plugin supporting Linux and hybrid Linux/Windows)
- **Default cluster network**: `10.128.0.0/14` with `/23` host prefix (510 pod IPs per node)
- **Default service network**: `172.30.0.0/16`
- **Default machine network**: `10.0.0.0/16`
- **Only IPv4 is supported** for Azure installations
- **Compute defaults**: 3 worker replicas, `premium_LRS` disk type, 128 GB OS disk
- **Control plane**: supports 3 replicas (or 1 for single-node OpenShift)
- **Availability zones**: installer distributes control plane and compute across AZs; select a region with at least 3 AZs for HA
- **Credential modes (CCO)**: Mint, Passthrough, Manual, or empty string; not all modes supported on all providers
- **FIPS mode**: must run installer from a FIPS-enabled RHEL machine; **cannot use Azure File storage with FIPS**
- **Publish modes**: `External` (default), `Internal` (private cluster), `Mixed` (different strategies for API vs ingress)
- **Architecture**: `amd64` and `arm64` supported; all pools must use the same architecture
- **Confidential VMs and Trusted Launch**: optional security features for both compute and control plane nodes
- **Azure resource group**: can use an existing resource group (`platform.azure.resourceGroupName`); must be empty and used exclusively for the cluster
- **User-managed disk encryption**: disk encryption set should be in a separate resource group to avoid key deletion on cluster destroy
- **UltraSSD**: can be enabled for persistent storage on compute nodes (disabled by default)
- **Accelerated networking**: enabled by default if instance type supports SR-IOV

## Commands and Syntax

**Minimal install-config.yaml structure for Azure:**
```yaml
apiVersion: v1
baseDomain: example.com
metadata:
  name: my-cluster
platform:
  azure:
    region: eastus
    baseDomainResourceGroupName: my-dns-rg
pullSecret: '{"auths":{...}}'
sshKey: 'ssh-ed25519 AAAA...'
```

**Network configuration example:**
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

**Azure-specific compute configuration:**
```yaml
compute:
- name: worker
  replicas: 3
  architecture: amd64
  platform:
    azure:
      type: Standard_D4s_v3
      zones: ["1", "2", "3"]
      osDisk:
        diskSizeGB: 128
        diskType: premium_LRS
      encryptionAtHost: true
      ultraSSDCapability: Disabled
      vmNetworkingType: Accelerated
```

**Control plane configuration:**
```yaml
controlPlane:
  name: master
  replicas: 3
  platform:
    azure:
      type: Standard_D8s_v3
      zones: ["1", "2", "3"]
      osDisk:
        diskSizeGB: 1024
        diskType: premium_LRS
```

**Azure platform-level settings:**
```yaml
platform:
  azure:
    region: eastus
    baseDomainResourceGroupName: my-dns-rg
    resourceGroupName: my-cluster-rg        # optional, must be empty
    networkResourceGroupName: my-vnet-rg    # for existing VNet
    virtualNetwork: my-vnet
    controlPlaneSubnet: control-plane-subnet
    computeSubnet: compute-subnet
    outboundType: Loadbalancer               # or UserDefinedRouting
    cloudName: AzurePublicCloud              # or AzureUSGovernmentCloud, AzureChinaCloud, AzureGermanCloud, AzureStackCloud
```

**Private cluster:**
```yaml
publish: Internal
```

## Relationships

- **Cloud Credential Operator (CCO)**: `credentialsMode` determines how cloud credentials are managed (Mint/Passthrough/Manual)
- **OVN-Kubernetes**: the default and only supported network plugin; connects to networking configuration
- **Azure Availability Zones**: relates to HA architecture and machine distribution
- **Disk Encryption Sets**: connects to Azure Key Vault and customer-managed encryption keys
- **Existing VNet installation**: requires `networkResourceGroupName`, `virtualNetwork`, `controlPlaneSubnet`, `computeSubnet`
- **Proxy configuration**: ties to `additionalTrustBundle` for custom CA certificates
- **Workload partitioning** (`cpuPartitioningMode`): relates to scalability and performance tuning; can only be set at install time
- **Cluster capabilities**: `baselineCapabilitySet` and `additionalEnabledCapabilities` control optional operator installation

## Exam-Relevant Points

- **install-config.yaml parameters are immutable after installation** — networking, capabilities, FIPS, and workload partitioning cannot be changed post-install
- **DNS naming**: cluster FQDN is `<metadata.name>.<baseDomain>`
- **Default compute replicas: 3**, control plane replicas: **3** (or 1 for SNO)
- **Default OS disk**: 128 GB, `premium_LRS`
- **OVNKubernetes** is the default (and only listed) network type
- **FIPS + Azure File storage are incompatible**
- **FIPS mode requires installer to run on a FIPS-enabled RHEL machine**
- **publish: Internal** creates a private cluster inaccessible from the internet
- **outboundType: UserDefinedRouting** — required when installing into an existing VNet that already has egress configured
- **resourceGroupName** for existing resource groups: group must be empty and exclusively for the cluster
- **credentialsMode: Manual** enables alternatives to storing admin secrets in `kube-system`
- **Host prefix /23** = 510 pod IPs per node (2^(32-23) - 2)
- **Regions need ≥3 AZs** for proper HA distribution of control plane
- **Workload partitioning** (`cpuPartitioningMode: AllNodes`) can only be enabled at install time, never disabled after
- **controlPlane.platform must match compute.platform** provider

