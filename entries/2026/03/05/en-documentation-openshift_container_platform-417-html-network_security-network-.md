---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security/network-policy
source: sources/en-documentation-openshift_container_platform-417-html-network_security-network-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:42

## Overview
This page covers Kubernetes NetworkPolicy objects in OpenShift Container Platform 4.17, including how they control pod-to-pod traffic, creation via CLI and web console, default deny policies, egress rules, multitenancy isolation, audit logging, and per-project defaults. NetworkPolicy is the primary mechanism for microsegmentation within an OpenShift cluster.

## Key Concepts

- **Default behavior**: All pods in a project are accessible from all other pods and network endpoints until a NetworkPolicy is applied
- **Selection model**: A pod matched by one or more NetworkPolicy objects accepts only connections allowed by at least one of those policies; unselected pods remain fully accessible
- **Additive nature**: Multiple NetworkPolicy objects combine — traffic allowed by *any* matching policy is permitted
- **Supported protocols**: TCP, UDP, ICMP, and SCTP only — other protocols are unaffected
- **Host network exceptions**: Network policies do not apply to the host network namespace; pods with host networking are unaffected by rules
- **Cannot block**: Traffic from localhost or from the pod's resident node
- **Reserved label**: Do NOT apply `network.openshift.io/policy-group: ingress` to custom namespaces — it is Operator-managed
- **OVN-Kubernetes optimization**: Combine rules with `matchExpressions` (e.g., `operator: In, values: [frontend, backend]`) to reduce OVS flow count
- **Egress policies**: Control outbound traffic from pods; can restrict by destination CIDR, port, namespace, or pod selector
- **Audit logging**: OVN-Kubernetes supports network policy audit logging (`k8s.ovn.org/acl-logging` annotation) with severity levels (Alert, Warning, Notice, Info, Debug) at namespace level
- **Multitenant isolation**: Can be achieved by applying deny-by-default + allow-same-namespace + allow-from-ingress policies to each project

## Commands and Syntax

**Create and apply a network policy:**
```bash
oc apply -f <policy_name>.yaml -n <namespace>
```

**Deny all ingress (default deny):**
```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: deny-by-default
spec:
  podSelector: {}
  ingress: []
```

**Allow from OpenShift Ingress Controller only:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-openshift-ingress
spec:
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          policy-group.network.openshift.io/ingress: ""
  podSelector: {}
  policyTypes:
  - Ingress
```

**Allow same namespace only:**
```yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: allow-same-namespace
spec:
  podSelector: {}
  ingress:
  - from:
    - podSelector: {}
```

**Allow from host-network pods:**
```yaml
# Uses label: policy-group.network.openshift.io/host-network: ""
```

**Allow specific ports (HTTP/HTTPS):**
```yaml
spec:
  podSelector:
    matchLabels:
      role: frontend
  ingress:
  - ports:
    - protocol: TCP
      port: 80
    - protocol: TCP
      port: 443
```

**Egress deny all:**
```yaml
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress: []
```

**View network policies:**
```bash
oc get networkpolicy -n <namespace>
oc describe networkpolicy <policy_name> -n <namespace>
```

**Delete a network policy:**
```bash
oc delete networkpolicy <policy_name> -n <namespace>
```

**Enable audit logging on a namespace:**
```bash
oc annotate namespace <namespace> k8s.ovn.org/acl-logging='{"deny": "alert", "allow": "notice"}'
```

**View audit logs:**
```bash
# Logged in /var/log/ovn/acl-audit-log.log on OVN-Kubernetes node pods
oc logs -n openshift-ovn-kubernetes <pod_name> -c ovn-controller | grep "<namespace>"
```

**Create default network policies for new projects (via project template):**
```bash
oc adm create-bootstrap-project-template -o yaml > template.yaml
# Edit template to add NetworkPolicy objects
oc create -f template.yaml -n openshift-config
# Then patch project config:
oc patch project.config.openshift.io/cluster --type=merge \
  -p '{"spec":{"projectRequestTemplate":{"name":"project-request"}}}'
```

## Relationships

- **OVN-Kubernetes**: The primary CNI plugin that enforces NetworkPolicy; optimization guidelines are specific to OVN-Kubernetes flow handling
- **Ingress Controller / Routes**: Network policies must explicitly allow traffic from the ingress namespace using `policy-group.network.openshift.io/ingress: ""` label
- **Projects / Namespaces**: Network policies are namespace-scoped; multitenant isolation patterns rely on per-project policies
- **RBAC**: Project admins can create/delete NetworkPolicy in their own project; cluster-admin can do so in any namespace
- **Project Templates**: Default network policies can be injected into all new projects via modified project request templates
- **AdminNetworkPolicy / BaselineAdminNetworkPolicy**: Cluster-scoped alternatives (OVN-Kubernetes) that complement namespace-scoped NetworkPolicy

## Exam-Relevant Points

- **By default all pods are accessible** — no isolation until a NetworkPolicy is created
- A pod **not selected** by any NetworkPolicy remains fully accessible (not denied)
- NetworkPolicy only affects **TCP, UDP, ICMP, SCTP** — not other protocols
- **Cannot block localhost or node-local traffic** with network policies
- `podSelector: {}` with empty `ingress: []` = **deny all ingress** pattern
- `ingress: - {}` (empty rule) = **allow all ingress** pattern
- To allow ingress controller traffic, match on `policy-group.network.openshift.io/ingress: ""` namespace label
- To allow host-network pod traffic, match on `policy-group.network.openshift.io/host-network: ""` namespace label
- NetworkPolicy objects are **additive** — union of all matching policies determines allowed traffic
- For multitenant isolation: apply three policies per namespace — deny-by-default, allow-same-namespace, allow-from-ingress
- Default policies for new projects require modifying the **project request template** in `openshift-config` namespace
- Audit logging annotation: `k8s.ovn.org/acl-logging` on the namespace, with `deny`/`allow` severity keys
- Audit log location: `/var/log/ovn/acl-audit-log.log` inside OVN-Kubernetes node pods
- `cluster-admin` can create network policies in **any** namespace; project admins only in their own
- Combined `namespaceSelector` + `podSelector` in a single `from` entry = AND logic; separate entries = OR logic

