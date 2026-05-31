---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security/admin-network-policy
source: sources/en-documentation-openshift_container_platform-417-html-network_security-admin-ne.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:39

## Overview
AdminNetworkPolicy (ANP) and BaselineAdminNetworkPolicy (BANP) are cluster-scoped CRDs in OpenShift Container Platform (using OVN-Kubernetes) that allow cluster administrators to define network policies that take precedence over (ANP) or serve as fallback defaults below (BANP) namespace-scoped `NetworkPolicy` objects. Together they form a tiered ACL evaluation system: ANP → NetworkPolicy → BANP.

## Key Concepts

- **AdminNetworkPolicy (ANP)**: Cluster-scoped, non-overridable by tenants. Evaluated first (tier 1).
- **BaselineAdminNetworkPolicy (BANP)**: Cluster-scoped, overridable by tenant `NetworkPolicy` objects. Evaluated last (tier 3). It is a **singleton** — must be named `default`.
- **Priority**: ANP supports values `0–99` (max 100 ANPs). Lower value = higher precedence. No guaranteed ordering at same priority.
- **Actions for ANP rules**: `Allow`, `Deny`, `Pass`
  - `Allow` — traffic is permitted; cannot be overridden by tenants
  - `Deny` — traffic is blocked; cannot be overridden by tenants
  - `Pass` — delegates decision to namespace-scoped `NetworkPolicy` objects (tier 2), then to BANP (tier 3)
- **Actions for BANP rules**: `Allow`, `Deny` only (no `Pass`)
- **Evaluation order**: ANP (by priority, low→high) → NetworkPolicy → BANP
- **Subject**: Selected via namespace label selectors; defines which pods the policy applies to
- **Peers**: `pods` (namespaceSelector + podSelector), `namespaces`, `nodes`, `networks` (CIDR)
- **`nodes` and `networks` peers**: Egress rules only — used for northbound traffic control
- **Empty namespace selector `{}`**: Selects all namespaces including OpenShift system namespaces — use with caution

## Commands and Syntax

### ANP Structure
```yaml
apiVersion: policy.networking.k8s.io/v1alpha1
kind: AdminNetworkPolicy
metadata:
  name: <policy-name>
spec:
  priority: <0-99>          # Lower = higher precedence
  subject:
    namespaces:
      matchLabels:
        <key>: <value>
  ingress:
  - name: "<rule-name>"
    action: "Allow"|"Deny"|"Pass"
    from:
    - pods:
        namespaceSelector: { matchLabels: ... }
        podSelector: { matchLabels: ... }
    - namespaces: { matchLabels: ... }
  egress:
  - name: "<rule-name>"
    action: "Allow"|"Deny"|"Pass"
    to:
    - nodes: { matchExpressions: [...] }
    - networks: ["<CIDR>", ...]
    ports:
    - portNumber: { protocol: TCP|UDP, port: <number> }
```

### BANP Structure
```yaml
apiVersion: policy.networking.k8s.io/v1alpha1
kind: BaselineAdminNetworkPolicy
metadata:
  name: default              # MUST be "default" (singleton)
spec:
  subject:
    namespaces: { matchLabels: ... }
  ingress:
  - name: "<rule-name>"
    action: "Allow"|"Deny"   # No "Pass" for BANP
    from: [...]
  egress:
  - name: "<rule-name>"
    action: "Allow"|"Deny"
    to: [...]
```

### Monitoring Metrics
| Metric | Description |
|--------|-------------|
| `ovnkube_controller_admin_network_policies` | Total ANP count |
| `ovnkube_controller_baseline_admin_network_policies` | Total BANP count (0 or 1) |
| `ovnkube_controller_admin_network_policies_rules` | ANP rules by direction and action |
| `ovnkube_controller_baseline_admin_network_policies_rules` | BANP rules by direction and action |
| `ovnkube_controller_admin_network_policies_db_objects` | OVN nbdb objects (ACL/Address_Set) from ANP |
| `ovnkube_controller_baseline_admin_network_policies_db_objects` | OVN nbdb objects from BANP |

## Relationships

- **OVN-Kubernetes CNI**: ANP/BANP are implemented via OVN-Kubernetes tiered ACLs
- **NetworkPolicy**: Namespace-scoped tenant policies evaluated between ANP and BANP. ANP `Pass` action delegates to NetworkPolicy.
- **Multi-tenancy**: ANP/BANP enable admin-controlled guardrails while allowing tenant autonomy via `Pass` + BANP pattern
- **Egress controls**: `nodes` peer connects to node roles (control-plane, worker); `networks` peer connects to external CIDR-based destinations
- **Monitoring**: Metrics integrate with OpenShift monitoring stack

## Exam-Relevant Points

- ANP is **cluster-scoped**; NetworkPolicy is **namespace-scoped**
- ANP priority range is **0–99** (max 100 policies); **lower value = higher precedence**
- ANP supports three actions: **Allow, Deny, Pass**; BANP supports only **Allow, Deny**
- BANP is a **singleton** and **must be named `default`**
- Evaluation tier order: **ANP → NetworkPolicy → BANP**
- `Pass` action delegates traffic decision to **NetworkPolicy**, then to **BANP** if no NetworkPolicy matches
- `nodes` and `networks` peers are valid for **egress rules only**
- Empty namespace selector `{}` selects **all namespaces including OpenShift system namespaces**
- When using `0.0.0.0/0` in a Deny rule, you must set a **higher priority Allow rule** for critical destinations (API server, DNS) first
- A strong `Allow` ANP (e.g., allow monitoring) **cannot be overridden** by tenant NetworkPolicy
- A strong `Deny` ANP **cannot be overridden** by tenants
- The `Pass` + BANP `Deny` pattern creates a **guardrail** that tenants can opt out of using NetworkPolicy
- API group: `policy.networking.k8s.io/v1alpha1`

