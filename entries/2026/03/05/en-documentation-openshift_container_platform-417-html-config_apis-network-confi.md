---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/network-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-network-confi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:52



## Overview

The `Network` resource (`config.openshift.io/v1`) is a cluster-scoped singleton (canonical name: `cluster`) that holds cluster-wide network configuration for OpenShift Container Platform. It defines IP address pools for pods and services, the network plugin type, external IP policies, NodePort ranges, and network diagnostics settings. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **Singleton resource**: The canonical (and only expected) instance is named `cluster`.
- **Spec vs. Status**: The `spec` holds user-settable configuration, but consumers should read from `status` to see the *currently deployed* configuration. Most spec fields are **immutable after installation**.
- **clusterNetwork**: Array of CIDR blocks used for pod IPs. Each entry has a `cidr` (the IP block) and `hostPrefix` (subnet size allocated per node). Immutable post-install.
- **serviceNetwork**: IP address pool for Services (currently only a single entry supported). Immutable post-install.
- **serviceNodePortRange**: Port range for NodePort Services; defaults to `30000-32767`. This field **can be updated** after installation (unlike most spec fields).
- **networkType**: The CNI plugin deployed (e.g., `OVNKubernetes`). Immutable post-install. Network type migration is deprecated.
- **externalIP**: Controls whether and how `Service.ExternalIP` can be set.
  - `autoAssignCIDRs`: CIDRs for automatic ExternalIP assignment on LoadBalancer services (primarily for bare-metal).
  - `policy.allowedCIDRs` / `policy.rejectedCIDRs`: Whitelist/blacklist for ExternalIP; rejected takes precedence. If policy is nil/empty, ExternalIP cannot be set.
- **networkDiagnostics**: Configures network diagnostics (source deployment and target daemonset). Mode defaults to `All`. Takes precedence over `spec.disableNetworkDiagnostics` in `network.operator.openshift.io`.
- **status.clusterNetworkMTU**: The MTU for inter-pod networking (observed, not settable).
- **status.migration.mtu**: Tracks in-progress MTU migration with `from`/`to` values for both machine uplink and default network.
- **status.conditions**: Known condition type: `NetworkDiagnosticsAvailable`.

## Commands and Syntax

```bash
# View cluster network configuration
oc get network.config.openshift.io cluster -o yaml

# Inspect the currently deployed network status
oc get network.config.openshift.io cluster -o jsonpath='{.status}'
```

**API Endpoints:**
| Endpoint | Methods |
|---|---|
| `/apis/config.openshift.io/v1/networks` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/config.openshift.io/v1/networks/{name}` | GET, PUT, PATCH, DELETE |

**Example spec structure:**
```yaml
apiVersion: config.openshift.io/v1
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
  serviceNodePortRange: "30000-32767"
  externalIP:
    autoAssignCIDRs:
      - 192.168.1.0/24
    policy:
      allowedCIDRs:
        - 192.168.1.0/24
      rejectedCIDRs: []
```

## Relationships

- **network.operator.openshift.io**: The operator-level network config; `networkDiagnostics` in this resource takes precedence over the operator's `disableNetworkDiagnostics` flag.
- **cluster-network-operator**: Reads `networkType` to determine which CNI plugin to deploy.
- **Services**: `serviceNetwork`, `serviceNodePortRange`, and `externalIP` directly govern Service networking behavior.
- **Pod scheduling**: `clusterNetwork` CIDR and `hostPrefix` determine how pod IPs are allocated per node.
- **MTU migration**: Status tracks MTU changes being rolled out across the cluster.

## Exam-Relevant Points

- The canonical Network resource name is always `cluster`.
- `clusterNetwork`, `serviceNetwork`, and `networkType` are **immutable after installation**.
- `serviceNodePortRange` **can be changed** post-install (default: `30000-32767`).
- Currently the only supported `networkType` value is `OVNKubernetes`.
- `externalIP.policy.rejectedCIDRs` takes **precedence** over `allowedCIDRs`.
- If `externalIP` is nil, ExternalIP cannot be set on Services.
- `autoAssignCIDRs` is primarily useful for **bare-metal** clusters.
- Read `status` (not `spec`) to see the currently deployed network configuration.
- Network diagnostics target daemonset defaults to tolerating all taints (`operator: Exists`); source deployment defaults to no tolerations (empty list).
- `serviceNetwork` currently supports only a **single entry**.

