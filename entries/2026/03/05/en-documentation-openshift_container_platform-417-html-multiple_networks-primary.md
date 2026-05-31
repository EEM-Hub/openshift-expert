---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks/primary-networks
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks-primary.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:22

## Overview

This page covers primary networks in OpenShift Container Platform 4.17, focusing on User-Defined Networks (UDNs) — a Technology Preview feature that extends OVN-Kubernetes to enable custom Layer 2 and Layer 3 network segments with default isolation. It also covers creating primary networks using NetworkAttachmentDefinition (NAD) resources for non-OVN-Kubernetes CNI plugins like IPVLAN and MACVLAN.

## Key Concepts

- **User-Defined Networks (UDNs)** extend OVN-Kubernetes to provide custom network segments with default isolation for multitenant deployments
- UDNs are namespace-scoped and created via the `UserDefinedNetwork` CR (API group: `k8s.ovn.org/v1`)
- **Layer 2 topology**: Creates a distributed virtual switch across cluster nodes; supports VM live migration within the same subnet; creates a single broadcast domain
- **Layer 3 topology**: Creates unique Layer 2 segments per node with routing between them; manages large broadcast domains effectively; requires `cidr` and `hostSubnet` parameters
- UDNs can serve as **primary** or **secondary** networks for pods and VMs
- The `ClusterUserDefinedNetwork` CR and `UserDefinedNetwork` CR **cannot be modified after creation**
- Before UDNs, OVN-Kubernetes only supported Layer 3 topology on the primary network
- **Tenant isolation**: Each namespace gets its own isolated primary network, reducing cross-tenant traffic without complex network policies
- `UserDefinedNetwork` is preferred over `NetworkAttachmentDefinition` for network segmentation (security reasons)
- **NetworkAttachmentDefinition (NAD)** is used when you need CNI plugins other than OVN-Kubernetes (e.g., IPVLAN, MACVLAN)

## Commands and Syntax

**Create namespace with UDN label:**
```bash
oc apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: <udn_namespace_name>
  labels:
    k8s.ovn.org/primary-user-defined-network: ""
EOF
```

**Layer 2 UDN CR:**
```yaml
apiVersion: k8s.ovn.org/v1
kind: UserDefinedNetwork
metadata:
  name: udn-1
  namespace: <some_custom_namespace>
spec:
  topology: Layer2
  layer2:
    role: Primary
    subnets:
      - "10.0.0.0/24"
      - "2001:db8::/60"
```

**Layer 3 UDN CR:**
```yaml
apiVersion: k8s.ovn.org/v1
kind: UserDefinedNetwork
metadata:
  name: udn-2-primary
  namespace: <some_custom_namespace>
spec:
  topology: Layer3
  layer3:
    role: Primary
    subnets:
      - cidr: 10.150.0.0/16
        hostSubnet: 24
      - cidr: 2001:db8::/60
        hostSubnet: 64
```

**Verify UDN:**
```bash
oc get userdefinednetworks udn-1 -n <namespace> -o yaml
```

**Edit CNO configuration (for NAD-based primary networks):**
```bash
oc edit networks.operator.openshift.io cluster
```

## Relationships

- **OVN-Kubernetes CNI plugin**: UDNs extend OVN-Kubernetes functionality; NADs are used for other CNI plugins
- **Cluster Network Operator (CNO)**: Can automatically manage NAD lifecycle; UDN names must not duplicate CNO global namespaces
- **NetworkAttachmentDefinition**: UDN CR automatically creates a NAD behind the scenes (status shows `NetworkAttachmentDefinitionReady`)
- **Network Policy**: Does not work across different user-defined primary networks (no connectivity between isolated networks)
- **OpenShift Virtualization**: Layer 2 UDNs support VM live migration; `ipam.lifecycle: Persistent` ensures persistent IPs across reboots/migration
- **RHOSP migration**: UDNs provide network parity with OpenStack for application migration
- **Kubernetes API / DNS**: Pods on primary UDNs can still access KAPI and DNS on the default cluster network

## Exam-Relevant Points

- **Technology Preview**: UDN is Technology Preview in OCP 4.17 — not supported for production under SLAs
- **Namespace label required**: `k8s.ovn.org/primary-user-defined-network` label must be applied to namespace before creating a primary UDN
- **Namespace and network must exist before pods**: Cannot assign existing namespace with pods to a new UDN
- **DNS resolves to default network**: Pod DNS lookups resolve to the pod's IP on the cluster default network, not the UDN
- **Masquerade subnets**: 2 masquerade IPs required per UDN; default masquerade is `169.254.0.0/17` (IPv4) and `fd69::/112` (IPv6)
- **Default join subnet**: OVN-Kubernetes uses `100.64.0.0/16` — must not be used for UDN `joinSubnets`; override with custom value if conflict exists
- **Default joinSubnets values**: `100.65.0.0/16` (IPv4) and `fd99::/64` (IPv6)
- **Layer 2 subnets are optional**; Layer 3 subnets are **mandatory**
- **IPv6 hostSubnet**: Only `/64` length supported for Layer 3
- **Default MTU**: 1400; minimum IPv4: 576; minimum IPv6: 1280
- **IPAM modes**: `Enabled` (default, OVN-K assigns IPs) and `Disabled` (only for Layer 2 secondary; no network policy/services support)
- **`ipam.lifecycle: Persistent`** only works when `ipam.mode` is `Enabled`
- **Do not use `openshift-*` namespaces** for UDNs
- **CNO vs YAML manifest**: Two mutually exclusive approaches for managing NAD-based primary networks; cannot mix them
- **RBAC**: Users with `view` and `edit` roles can create UDN CRs after admin creates the labeled namespace
- **Kubelet health checks** use the default network, not the primary UDN interface — a pod may appear healthy but have broken UDN connectivity

