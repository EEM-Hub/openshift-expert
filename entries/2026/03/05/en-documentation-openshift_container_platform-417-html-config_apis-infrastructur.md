---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/infrastructure-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-infrastructur.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:51

## Overview

The `Infrastructure` resource (`config.openshift.io/v1`) is a cluster-singleton API object (canonical name: `cluster`) that holds cluster-wide infrastructure configuration. It defines the underlying platform provider type, cloud configuration, and platform-specific settings including API server IPs, ingress IPs, failure domains, and service endpoints. This is a Compatibility Level 1 API, stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **Singleton resource**: Only one Infrastructure object exists per cluster, always named `cluster`
- **spec vs status**: `spec` holds user-settable configuration; `status` holds observed cluster values that cannot be overridden
- **cloudConfig**: References a ConfigMap in `openshift-config` namespace containing cloud provider config; the `kube_cloud_config` controller stitches user config with this to produce `kube-cloud-config` ConfigMap in `openshift-config-managed` (key: `cloud.conf`)
- **platformSpec.type**: Determines which infrastructure automation is enabled (load balancers, dynamic volumes, machine lifecycle). Allowed values: `AWS`, `Azure`, `BareMetal`, `GCP`, `Libvirt`, `OpenStack`, `VSphere`, `oVirt`, `KubeVirt`, `EquinixMetal`, `PowerVS`, `AlibabaCloud`, `Nutanix`, `None`
- **Failure domains**: Supported on vSphere, Nutanix, and (via status) other platforms — spread machines across clusters/zones for fault tolerance
- **Dual-stack support**: `apiServerInternalIPs` and `ingressIPs` accept two addresses (one IPv4, one IPv6) in dual-stack clusters
- **Service endpoints**: AWS and PowerVS support custom service endpoint overrides
- **vSphere topology**: Uses vCenter tags with categories `openshift-region` and `openshift-zone` for failure domain mapping

## Commands and Syntax

```bash
# View the cluster Infrastructure object
oc get infrastructure cluster -o yaml

# Edit infrastructure configuration
oc edit infrastructure cluster
```

**Key spec structure:**
```yaml
apiVersion: config.openshift.io/v1
kind: Infrastructure
metadata:
  name: cluster
spec:
  cloudConfig:
    key: cloud.conf
    name: <configmap-name>       # in openshift-config namespace
  platformSpec:
    type: AWS|Azure|VSphere|...
    aws:
      serviceEndpoints:
        - name: ec2
          url: https://custom-ec2.example.com
    vsphere:
      vcenters:
        - server: vcenter.example.com
          datacenters: [dc1]
      failureDomains:
        - name: fd-1
          region: us-east
          zone: us-east-1a
          server: vcenter.example.com
          topology:
            computeCluster: /dc1/host/cluster1
            datacenter: dc1
            datastore: /dc1/datastore/ds1
            networks: [VM Network]
    baremetal:
      apiServerInternalIPs: ["192.168.1.10"]
      ingressIPs: ["192.168.1.11"]
      machineNetworks: ["192.168.0.0/16"]
    nutanix:
      prismCentral:
        address: prism-central.example.com
        port: 9440
      prismElements:
        - name: pe-cluster
          endpoint:
            address: prism-element.example.com
            port: 9440
```

## Relationships

- **Cloud Controller Manager (CCM)**: Infrastructure config drives the external CCM and built-in cloud provider integration
- **Machine API**: Platform type determines machine creation/deletion behavior
- **Ingress**: `ingressIPs` tie to the default ingress controller's external routing
- **Proxy**: Nutanix Prism endpoints respect cluster-wide proxy; add to `noProxy` to bypass
- **ConfigMaps**: Cloud config flows from `openshift-config` → controller → `openshift-config-managed/kube-cloud-config`
- **Dynamic storage provisioning**: Enabled/disabled based on platform type
- **Install-time config**: Many values set during installation (e.g., platform type, vCenter connections)

## Exam-Relevant Points

- The Infrastructure resource is **always named `cluster`** — it is a singleton
- `platformSpec.type` controls whether infrastructure automation (LBs, dynamic volumes, machines) is enabled; setting `None` disables all automation
- The cloud config ConfigMap lives in `openshift-config`; the generated/stitched version is `kube-cloud-config` in `openshift-config-managed`
- For **BareMetal, OpenStack, and vSphere**: `apiServerInternalIPs` and `ingressIPs` are configurable in spec; once set, they cannot be fully removed
- vSphere failure domains require tag categories named exactly `openshift-region` and `openshift-zone` in vCenter
- vSphere topology paths are absolute: `/<datacenter>/host/<cluster>`, `/<datacenter>/datastore/<datastore>`
- Nutanix requires `prismCentral` and `prismElements` — currently only one Prism Element per cluster is supported
- AWS custom service endpoints override default AWS service URLs (one per service)
- Dual-stack clusters have two IPs in `apiServerInternalIPs`/`ingressIPs` (one per address family)
- Compatibility Level 1 means this API is stable for at least 12 months or 3 minor releases

