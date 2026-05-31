---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/podnetworkconnectivitycheck-controlplane-operator-openshift-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-podnetworkco.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:32



## Overview

PodNetworkConnectivityCheck is an OpenShift API resource (API group `controlplane.operator.openshift.io/v1alpha1`) used to verify TCP network connectivity from a source pod to a target endpoint. It is a **Compatibility Level 4** API, meaning no stability guarantees are provided and it can change at any time. The resource tracks connectivity status including successes, failures, and outage periods with detailed logging.

## Key Concepts

- **Purpose**: Validates that a pod can reach a specific TCP endpoint (`host:port`), used internally by the control plane operator to monitor network health.
- **Compatibility Level 4**: No compatibility guarantees — not suitable for applications needing long-term support. This is an alpha-level API.
- **Spec fields**:
  - `sourcePod` (required): Name of the pod initiating the connectivity check.
  - `targetEndpoint` (required): TCP address in `host:port` format. Using an IP address bypasses DNS resolution; DNS names will cause failure if unresolvable.
  - `tlsClientCert` (optional): References a `kubernetes.io/tls` secret (with `tls.crt` and `tls.key`) for endpoints requiring client certificates. Must be in the same namespace.
- **Status tracking**:
  - `conditions[]`: Summarizes overall connectivity status (each has `type`, `status`, `reason`, `message`, `lastTransitionTime`).
  - `successes[]`: Log entries for successful checks (includes `latency`, `time`, `message`).
  - `failures[]`: Log entries for failed checks.
  - `outages[]`: Records outage periods with `start`/`end` timestamps plus `startLogs` and `endLogs` for context around the outage boundaries.
- **LogEntry fields**: `success` (boolean, required), `latency`, `message`, `reason`, `time`.

## Commands and Syntax

**API Endpoints:**

```
# List all PodNetworkConnectivityChecks (cluster-wide)
GET /apis/controlplane.operator.openshift.io/v1alpha1/podnetworkconnectivitychecks

# Namespaced operations
GET    /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks
POST   /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks
DELETE /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks

# Single resource operations
GET    /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks/{name}
PUT    /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks/{name}
PATCH  /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks/{name}
DELETE /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks/{name}

# Status subresource
GET    /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks/{name}/status
PUT    /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks/{name}/status
PATCH  /apis/.../namespaces/{namespace}/podnetworkconnectivitychecks/{name}/status
```

**Query parameters for write operations**: `dryRun` (valid value: `All`), `fieldValidation` (`Ignore`, `Warn`, `Strict`).

## Relationships

- **Control Plane Operator**: This resource belongs to the `controlplane.operator.openshift.io` API group, managed by the control plane operator for internal cluster health monitoring.
- **Network Diagnostics**: Related to cluster network troubleshooting — complements tools like `oc adm must-gather` and network policy debugging.
- **Kubernetes Secrets**: The optional `tlsClientCert` field references `kubernetes.io/tls` type secrets for mTLS connectivity checks.
- **Pod Networking**: Directly tests pod-level network connectivity, relevant to SDN/OVN-Kubernetes networking, DNS resolution, and firewall rules.

## Exam-Relevant Points

- PodNetworkConnectivityCheck is a **v1alpha1** API with **Compatibility Level 4** — no stability guarantees.
- The `targetEndpoint` format is `host:port` (TCP). Using an IP address bypasses DNS; using a DNS name means the check fails if DNS resolution fails.
- The status distinguishes between individual `successes`/`failures` (log entries) and `outages` (time periods with start/end boundaries and associated logs).
- The `tlsClientCert` secret must be of type `kubernetes.io/tls` and must exist in the **same namespace** as the PodNetworkConnectivityCheck resource.
- This is an internal control plane API — not intended for end-user application use.

