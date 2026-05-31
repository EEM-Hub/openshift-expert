---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_nutanix/installation-config-parameters-nutanix
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_nutanix-ins.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:51

## Overview
This page documents all installation configuration parameters available in `install-config.yaml` when deploying OpenShift Container Platform 4.17 on Nutanix infrastructure. It covers required, network, optional, and Nutanix-specific parameters that must be set before installation, as these cannot be changed post-install.

## Key Concepts

- **install-config.yaml** is the central configuration file for OCP cluster deployment; current API version is `v1`
- **Parameters are immutable after installation** — cannot be changed in `install-config.yaml` post-deploy
- **Only IPv4 addresses are supported** for Nutanix network configuration
- **Prism Central** is the Nutanix management plane used to configure categories, projects, subnets, and storage containers
- **Prism Element** clusters are referenced within the platform configuration and identified by name or UUID
- **Failure domains** provide high availability by distributing VMs across different Prism Element clusters and subnets
- **Categories** are Prism Central key-value pairs applied to VMs for organizational/policy purposes
- **Projects** define logical groups of user roles for managing permissions, networks, and parameters
- **Default network type** is `OVNKubernetes` (the only CNI option listed)
- **Default compute replicas**: 3; **control plane replicas**: 3 (or 1 for SNO)
- **Boot type**: Must use `Legacy` in OCP 4.17 (options: Legacy, SecureBoot, UEFI)
- **GPU passthrough** supported on compute machines via Name or DeviceID identifiers
- **Data disks** can be attached to VMs with configurable adapter types (SCSI, IDE, PCI, SATA, SPAPR), storage modes (Standard/Flash), and storage containers

## Commands and Syntax

**Required parameters structure:**
```yaml
apiVersion: v1
baseDomain: example.com
metadata:
  name: my-cluster
platform:
  nutanix:
    apiVIPs:
      - 10.0.0.10
    ingressVIPs:
      - 10.0.0.11
    prismCentral:
      endpoint:
        address: pc.example.com
        port: 9440
      username: admin
      password: secret
    prismElements:
      - endpoint:
          address: pe.example.com
          port: 9440
        uuid: <PE-UUID>
        name: PE-Name
    subnetUUIDs:
      - <subnet-uuid>
pullSecret: '{"auths":{ ... }}'
```

**Network defaults:**
```yaml
networking:
  networkType: OVNKubernetes
  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23          # 510 pod IPs per node
  serviceNetwork:
    - 172.30.0.0/16
  machineNetwork:
    - cidr: 10.0.0.0/16
```

**Nutanix-specific compute with GPU and data disk:**
```yaml
compute:
  - platform:
      nutanix:
        cpus: 4
        coresPerSocket: 2
        memoryMiB: 8192
        osDisk:
          diskSizeGiB: 120
        gpus:
          - type: Name
            name: "Tesla T4"
        categories:
          - key: environment
            value: production
        bootType: Legacy
        dataDisks:
          - diskSize: 100Gi
            deviceProperties:
              adapterType: SCSI
              deviceIndex: 1
              deviceType: Disk
            storageConfig:
              diskMode: Standard
```

**Failure domains configuration:**
```yaml
platform:
  nutanix:
    failureDomains:
      - name: fd-pe1
        prismElement:
          uuid: <PE1-UUID>
          name: PE1
        subnetUUIDs:
          - <subnet1-uuid>
      - name: fd-pe2
        prismElement:
          uuid: <PE2-UUID>
          name: PE2
        subnetUUIDs:
          - <subnet2-uuid>
```

## Relationships

- **Cluster networking** — shares the same networking parameters (clusterNetwork, serviceNetwork, machineNetwork) as all other OCP platforms
- **Cloud Credential Operator (CCO)** — `credentialsMode` parameter applies here as on other platforms
- **FIPS mode** — cross-platform feature; must run installer from FIPS-enabled RHEL host
- **Cluster capabilities** — `baselineCapabilitySet` and `additionalEnabledCapabilities` allow reducing cluster footprint (same as other platforms)
- **Workload partitioning** — `cpuPartitioningMode: AllNodes` can be enabled at install time (connects to Scalability and Performance topic)
- **imageContentSources / imageDigestSources** — used for disconnected/mirrored installs (connects to disconnected installation topic)
- **Proxy configuration** — `proxy.httpProxy`, `httpsProxy`, `noProxy` fields connect to network-restricted environments

## Exam-Relevant Points

- **API VIPs and Ingress VIPs are required** Nutanix-specific parameters (virtual IPs for API and ingress)
- **Prism Central endpoint, username, and password are required** platform parameters
- **At least one Prism Element** must be defined with endpoint address, port, UUID, and name
- **subnetUUIDs** is required — specifies Nutanix subnet(s) for the cluster
- **Control plane replicas**: only 3 or 1 (SNO) are valid; **compute replicas**: minimum 2, default 3
- **Boot type must be Legacy** in OCP 4.17
- **`networking` parameters cannot be changed after installation**
- **DNS format**: `<metadata.name>.<baseDomain>` (e.g., `my-cluster.example.com`)
- **machineNetwork CIDR** should match the CIDR of the preferred NIC
- **hostPrefix 23** = 510 pod IPs per node (2^(32-23) - 2)
- **OVN-Kubernetes supports only a single service network** IP address block
- **`publish: Internal`** is not supported on non-cloud platforms
- **FIPS mode** cannot be enabled with Azure File storage; installer must run from FIPS-mode RHEL
- **Failure domains** enable HA across Prism Element clusters; can be assigned per-role or globally via `defaultMachinePlatform`
- **`defaultMachinePlatform`** sets defaults for all machine pools; can be overridden per pool (compute/controlPlane)
- **Disk.SCSI.0 and CDRom.IDE.0 indices are reserved** — custom data disks using those adapter types must start at deviceIndex 1

