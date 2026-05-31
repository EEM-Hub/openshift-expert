---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/advanced_networking/verifying-connectivity-endpoint
source: sources/en-documentation-openshift_container_platform-417-html-advanced_networking-verif.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:18



## Overview
This page documents OpenShift's built-in network connectivity verification system. The Cluster Network Operator (CNO) runs a connectivity check controller that automatically performs TCP connection health checks between cluster resources every minute, storing results in `PodNetworkConnectivityCheck` objects in the `openshift-network-diagnostics` namespace.

## Key Concepts
- The **connectivity check controller** is managed by the CNO and runs connection tests every minute in parallel
- **Health check source**: a single pod replica set (Deployment) that initiates connections to endpoints specified in `PodNetworkConnectivityCheck` objects
- **Health check target**: a DaemonSet pod running on every node, listening for inbound health checks — enables testing connectivity to each node
- Results are stored in `PodNetworkConnectivityCheck` custom resources (API group: `controlplane.operator.openshift.io/v1alpha1`)
- All diagnostic resources live in the `openshift-network-diagnostics` namespace
- Connectivity checks verify TCP reachability to: Kubernetes API server (service + endpoints), OpenShift API server (service + endpoints), load balancers (internal + external), and health check targets (service + endpoints on every node)
- Diagnostics mode is configured via the `Network` CR (`config.openshift.io/v1`) named `cluster`, under `spec.networkDiagnostics`
- Mode can be `"All"` (default), `"Disabled"`, or empty string (equivalent to `All`)
- Pod placement for source/target pods is configurable via `nodeSelector` and `tolerations` under `sourcePlacement` and `targetPlacement`
- Node labels must be applied **before** updating the network diagnostics configuration — labels applied after are ignored
- Connection log reasons: `TCPConnect`, `TCPConnectError`, `DNSResolve`, `DNSError`
- The `PodNetworkConnectivityCheck` status tracks: `conditions`, `failures`, `successes`, and `outages` (with start/end logs)

## Commands and Syntax

```bash
# Edit connectivity check pod placement
oc edit network.config.openshift.io cluster

# Verify network diagnostics are enabled
oc get network.config.openshift.io cluster -o yaml
# Look for: status.conditions[].type: NetworkDiagnosticsAvailable with status: "True"

# List all connectivity check objects
oc get podnetworkconnectivitycheck -n openshift-network-diagnostics

# View detailed connectivity check results
oc get podnetworkconnectivitycheck <name> -n openshift-network-diagnostics -o yaml

# Verify source/target pod placement
oc get pods -n openshift-network-diagnostics -o wide
```

**Network diagnostics configuration YAML:**
```yaml
apiVersion: config.openshift.io/v1
kind: Network
metadata:
  name: cluster
spec:
  networkDiagnostics:
    mode: "All"              # "All", "Disabled", or "" (empty = All)
    sourcePlacement:
      nodeSelector:
        checkNodes: groupA
      tolerations:
      - key: myTaint
        effect: NoSchedule
        operator: Exists
    targetPlacement:
      nodeSelector:
        checkNodes: groupB
      tolerations:
      - key: myOtherTaint
        effect: NoExecute
        operator: Exists
```

## Relationships
- **Cluster Network Operator (CNO)**: manages the connectivity check controller and deploys source/target pods
- **Network CR** (`config.openshift.io/v1`): central configuration point for network diagnostics settings; also relates to `network.operator.openshift.io` CR's `spec.disableNetworkDiagnostics` field (the `networkDiagnostics` stanza overrides it)
- **Node scheduling**: ties into Kubernetes node selectors and tolerations for pod placement
- **Troubleshooting workflows**: use connectivity checks to diagnose or eliminate network issues when investigating cluster problems
- Source pod names follow the pattern `network-check-source-*`, targets follow `network-check-target-*`
- Object naming convention: `<source>-to-<target>` where target includes identifiers like `kubernetes-apiserver-endpoint`, `load-balancer-api-external`, `openshift-apiserver-service-cluster`, etc.

## Exam-Relevant Points
- Connectivity checks run **every minute** in parallel
- All objects are in the `openshift-network-diagnostics` namespace
- The `PodNetworkConnectivityCheck` object name format is `<source>-to-<target>`
- Diagnostics are configured on the `Network` CR named `cluster` (API: `config.openshift.io/v1`)
- Three diagnostics modes: `All`, `Disabled`, empty string (= `All`)
- Source pod is a **Deployment** (single replica); target pods are a **DaemonSet** (every node)
- Node labels must exist **before** updating diagnostics configuration
- To check if diagnostics are enabled, look for condition type `NetworkDiagnosticsAvailable` with status `"True"`
- Connection log `reason` values: `TCPConnect`, `TCPConnectError`, `DNSResolve`, `DNSError`
- Requires `cluster-admin` role to verify connectivity

