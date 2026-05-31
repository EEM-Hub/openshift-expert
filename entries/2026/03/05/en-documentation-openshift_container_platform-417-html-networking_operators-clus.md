---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/cluster-network-operator
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-clus.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:44

## Overview
The Cluster Network Operator (CNO) deploys and manages cluster network components in OpenShift Container Platform, including the OVN-Kubernetes CNI network plugin. It implements the `network` API from the `operator.openshift.io` API group and is deployed as a Kubernetes Deployment in the `openshift-network-operator` namespace. The CNO handles network configuration including IP address pools, service networks, IP forwarding, IPsec, and gateway configuration.

## Key Concepts
- The CNO deploys the OVN-Kubernetes network plugin using a **daemon set**
- The CNO itself is deployed as a **Kubernetes Deployment**
- The CNO configuration object is always named `cluster`
- **OVN-Kubernetes** is the only supported network plugin for new installations (OpenShift SDN is no longer available)
- The CNO inherits `clusterNetwork`, `serviceNetwork`, and `defaultNetwork.type` from the `Network.config.openshift.io` API group during installation
- After installation, only the `clusterNetwork` IP address range can be modified
- The `gatewayConfig` field is the exception — it can be changed at runtime as a post-installation activity
- OVN-Kubernetes uses **Geneve** (Generic Network Virtualization Encapsulation) as the overlay network
- Global IP forwarding is **disabled by default** (since OCP 4.14); the default `ipForwarding` value is `Restricted`
- For upgrades to 4.14+, the default `ipForwarding` is `Global` (only new installs default to `Restricted`)
- Internal subnets: transit switch `100.88.0.0/16` (IPv4) / `fd97::/64` (IPv6), join subnet `100.64.0.0/16` (IPv4) / `fd98::/64` (IPv6)
- Default masquerade subnet changed in 4.17: IPv4 `169.254.0.0/17`, IPv6 `fd69::/112` (upgraded clusters keep old defaults)
- `hostPrefix` must be the same across all `clusterNetwork` entries to avoid OVN-Kubernetes routing issues

## Commands and Syntax

**View CNO deployment status:**
```bash
oc get -n openshift-network-operator deployment/network-operator
```

**View CNO cluster operator status:**
```bash
oc get clusteroperator/network
oc describe clusteroperators/network
```

**View cluster network configuration:**
```bash
oc describe network.config/cluster
```

**Enable global IP forwarding (patch method):**
```bash
oc patch network.operator cluster -p '{"spec":{"defaultNetwork":{"ovnKubernetesConfig":{"gatewayConfig":{"ipForwarding": "Global"}}}}}' --type=merge
```

**Enable global IP forwarding (edit method):**
```bash
oc edit network.operator cluster
# Add under spec.defaultNetwork.ovnKubernetesConfig.gatewayConfig:
#   ipForwarding: Global
```

**Backup network config before changes:**
```bash
oc get network.operator cluster -o yaml > network-config-backup.yaml
```

**View CNO logs:**
```bash
oc logs --namespace=openshift-network-operator deployment/network-operator
```

**Example CNO CR:**
```yaml
apiVersion: operator.openshift.io/v1
kind: Network
metadata:
  name: cluster
spec:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  serviceNetwork:
  - 172.30.0.0/16
  networkType: OVNKubernetes
```

**IPsec modes** (`ipsecConfig.mode`): `Disabled`, `External`, `Full`

**Gateway routing modes** (`gatewayConfig`): `Shared` (default, OVS outputs directly to node IP), `Local` (traverses host network stack)

**Policy audit log destinations:** `libc` (journald), `udp:<host>:<port>`, `unix:<file>`, `null`

## Relationships
- **OVN-Kubernetes network plugin**: The CNO deploys and configures it; OVN-Kubernetes is the sole supported CNI plugin
- **Network.config.openshift.io**: The CNO inherits initial config from this cluster-scoped resource
- **operator.openshift.io API group**: The CNO implements the `network` API here
- **kube-proxy**: Config has no effect when using OVN-Kubernetes
- **IPsec**: Configured through the CNO's `ipsecConfig` object
- **Network Policy audit logging**: Configured via `policyAuditConfig` in the CNO
- **OVS hardware offloading**: Incompatible with `routingViaHost: true` (loses offloading performance benefits)
- **install-config.yaml**: Initial network settings flow from install config → Network.config → CNO

## Exam-Relevant Points
- The CNO object name is always `cluster` — this is a fixed convention
- OVN-Kubernetes is the **only** supported network plugin for new OCP installations
- After installation, only `clusterNetwork` IP range can be modified; `serviceNetwork` and `networkType` are read-only
- `gatewayConfig` is the notable exception: changeable post-install at runtime
- IP forwarding default is `Restricted` for new installs (4.14+), `Global` for upgrades
- Default cluster network CIDR: `10.128.0.0/14`, hostPrefix: `23`, service network: `172.30.0.0/16`
- The CNO runs in namespace `openshift-network-operator`
- `hostPrefix` must be consistent across all clusterNetwork entries
- IPsec `Full` mode covers both pod traffic and external traffic; `External` covers only external
- OVN-Kubernetes uses Geneve overlay; default port is `6081`
- Max nodes formula: `2^(hostPrefix - clusterNetwork CIDR prefix)` (e.g., 2^(23-14) = 512)

