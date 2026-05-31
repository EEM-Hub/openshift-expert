---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_openstack/installation-config-parameters-openstack
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_openstack-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:54

## Overview
This page documents the `install-config.yaml` configuration parameters used when deploying OpenShift Container Platform 4.17 on Red Hat OpenStack Platform (RHOSP). It covers required, network, optional, and OpenStack-specific parameters that customize the cluster and its hosting platform. Once the cluster is installed, these parameters cannot be changed.

## Key Concepts

- **install-config.yaml** is the primary configuration file for OCP installation; values are immutable after deployment
- **Required parameters**: `apiVersion` (v1), `baseDomain`, `metadata.name`, `platform`, `pullSecret`
- **Cluster DNS format**: `<metadata.name>.<baseDomain>` — the metadata name must be ≤14 characters, lowercase letters/hyphens/periods only
- **Pull secret** is obtained from Red Hat OpenShift Cluster Manager and authenticates container image downloads from Quay.io
- **OVN-Kubernetes** is the default (and only listed) network plugin; supports both IPv4 and IPv6
- **Dual-stack networking**: both IP families must use the same NIC for default gateway; addresses must be specified in consistent order across all config parameters
- **Default network CIDRs**: clusterNetwork `10.128.0.0/14` with hostPrefix `/23` (510 pod IPs per node); serviceNetwork `172.30.0.0/16`; machineNetwork `10.0.0.0/16`
- **Compute defaults**: minimum 2 replicas, default 3; control plane supports 3 replicas (or 1 for SNO)
- **Control plane machine pool name** must be `master`; compute pool name must be `worker`
- **FIPS mode** must be enabled at install time from a FIPS-configured RHEL host; cannot be enabled post-install; not compatible with Azure File storage
- **Workload partitioning** (`cpuPartitioningMode: AllNodes`) isolates platform services to reserved CPUs; can only be enabled at install, not disabled later
- **Cluster capabilities** (`capabilities.baselineCapabilitySet`) lets you reduce cluster footprint by disabling optional components; default is `vCurrent`
- **credentialsMode** options: `Mint`, `Passthrough`, `Manual`, or empty string — not all modes supported on all providers
- **publish: Internal** creates a private cluster inaccessible from the internet

## Commands and Syntax

**Minimal install-config.yaml structure:**
```yaml
apiVersion: v1
baseDomain: example.com
metadata:
  name: my-cluster
platform:
  openstack: {}
pullSecret: '{"auths":{...}}'
sshKey: ssh-ed25519 AAAA...
```

**Dual-stack networking example:**
```yaml
networking:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  - cidr: fd00:10:128::/56
    hostPrefix: 64
  serviceNetwork:
  - 172.30.0.0/16
  - fd00:172:16::/112
```

**OpenStack-specific platform parameters** (key ones):
```yaml
platform:
  openstack:
    cloud: mycloud                    # Entry in clouds.yaml
    computeFlavor: m1.xlarge          # Nova flavor for machines
    externalDNS: ['8.8.8.8']         # Upstream DNS for external resolution
    externalNetwork: external         # Neutron network for floating IPs
    apiFloatingIP: 203.0.113.2        # FIP for API
    ingressFloatingIP: 203.0.113.3    # FIP for ingress
    lbFloatingIP: 203.0.113.5         # FIP for load balancer (Kuryr)
    machinesSubnet: <subnet-uuid>     # Pre-existing subnet UUID
    defaultMachinePlatform:
      type: m1.xlarge
      rootVolume:
        size: 30                      # GiB
        types:
        - performance
```

## Relationships

- **clouds.yaml**: The `platform.openstack.cloud` parameter references an entry in the OpenStack `clouds.yaml` file
- **Neutron networking**: `externalNetwork`, `machinesSubnet`, and `controlPlanePort`/`computePort` parameters map to OpenStack Neutron resources
- **Nova flavors**: `computeFlavor` and machine-specific `type` parameters correspond to OpenStack Nova flavors
- **Cinder volumes**: `rootVolume.types` maps to Cinder volume types; `rootVolume.zones` maps to Cinder availability zones
- **DNS**: connects to base domain configuration; `externalDNS` provides upstream resolvers
- **Kuryr** (deprecated network plugin): had dedicated parameters like `lbFloatingIP` — but Kuryr is deprecated as of OCP 4.14, removed in 4.16
- **Cluster capabilities** relate to the broader OCP operator framework (optional components can be disabled)
- **CCO modes** tie into the Authentication and Authorization subsystem

## Exam-Relevant Points

- **install-config.yaml parameters cannot be changed after installation** — this is a critical constraint
- **metadata.name** max length is **14 characters**
- **Default compute replicas = 3**; control plane replicas must be **3** (or **1** for single-node OpenShift)
- **Default clusterNetwork**: `10.128.0.0/14`, hostPrefix `/23`; **default serviceNetwork**: `172.30.0.0/16`
- **OVN-Kubernetes** is the default and only supported networkType going forward
- For dual-stack: **IPv4 and IPv6 must use the same NIC** for default gateway and be listed in **consistent order**
- **Do not install single-stack IPv4 on a dual-stack host** — causes connectivity issues
- **FIPS mode** requires the installer run from a FIPS-enabled RHEL machine; only supported on x86_64, ppc64le, s390x
- **publish: Internal** = private cluster; **publish: External** = default
- `compute.platform` and `controlPlane.platform` **must match** each other
- **Workload partitioning** (`cpuPartitioningMode`) is install-time only, irreversible
- **OpenStack-specific**: `computeFlavor` sets default machine flavor; `externalNetwork` is needed for floating IPs; `machinesSubnet` requires pre-existing subnet UUID
- **Globalnet is not supported** with ODF disaster recovery; use non-overlapping CIDRs per cluster
- The **additionalTrustBundle** parameter adds custom CA certs and is needed when using a proxy

