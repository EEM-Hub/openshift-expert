---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/ingress-node-firewall-operator
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-ingr.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:47

## Overview
The Ingress Node Firewall Operator provides stateless, eBPF-based firewall capabilities at the node level in OpenShift Container Platform. It allows cluster administrators to define ingress traffic rules that are applied directly to specific nodes and network interfaces, enabling fine-grained control over which traffic is allowed or denied before it reaches cluster services.

## Key Concepts
- **Stateless firewall only** — the Operator supports only stateless firewall rules (no connection tracking)
- **eBPF-based** — uses eBPF programs (with XDP preferred) for packet processing; NICs without native XDP drivers run at lower performance
- **Two CRs required**: `IngressNodeFirewallConfig` (deploys the daemon set) and `IngressNodeFirewall` (defines firewall rules)
- **Node targeting** — uses `nodeSelector` with labels to determine which nodes receive firewall rules
- **Interface-specific** — rules are applied to named network interfaces (e.g., `eth0`, `eth1`)
- **Rule ordering** — rules are numbered with an `order` field (1–100 per source CIDR); lower order executes first
- **Supported protocols**: TCP, UDP, SCTP, ICMP, ICMPv6
- **Actions**: `Allow` or `Deny`
- **Verification webhook** — prevents invalid configs and blocks rules that would break critical cluster services (e.g., API server)
- **RHEL 9.0+ required** for OCP 4.14 and later
- **Namespace**: always `openshift-ingress-node-firewall`
- **eBPF Manager Operator integration** (Tech Preview) — optional; uses bpfman for eBPF program lifecycle management; incompatible with TCX fallback

## Commands and Syntax

**Install via CLI:**
```bash
# Create namespace (with privileged pod security)
oc create -f <namespace-yaml>   # namespace: openshift-ingress-node-firewall

# Create OperatorGroup
oc create -f <operatorgroup-yaml>

# Create Subscription (channel: stable, source: redhat-operators)
oc create -f <subscription-yaml>

# Verify installation
oc get ip -n openshift-ingress-node-firewall
oc get csv -n openshift-ingress-node-firewall
```

**Deploy daemon set:**
```yaml
apiVersion: ingressnodefirewall.openshift.io/v1alpha1
kind: IngressNodeFirewallConfig
metadata:
  name: ingressnodefirewallconfig
  namespace: openshift-ingress-node-firewall
spec:
  nodeSelector:
    node-role.kubernetes.io/worker: ""
```

**Define firewall rules:**
```yaml
apiVersion: ingressnodefirewall.openshift.io/v1alpha1
kind: IngressNodeFirewall
metadata:
  name: ingressnodefirewall
spec:
  interfaces:
  - eth0
  nodeSelector:
    matchLabels:
      <label_name>: <label_value>
  ingress:
  - sourceCIDRs:
    - 172.16.0.0/12
    rules:
    - order: 10
      protocolConfig:
        protocol: ICMP
        icmp:
          icmpType: 8
      action: Deny
    - order: 20
      protocolConfig:
        protocol: TCP
        tcp:
          ports: "8000-9000"
      action: Deny
```

**Zero trust example** (deny all except SSH on eth1):
```yaml
ingress:
- sourceCIDRs:
  - 0.0.0.0/0
  rules:
  - order: 10
    protocolConfig:
      protocol: TCP
      tcp:
        ports: 22
    action: Allow
  - order: 20
    action: Deny
```

**View and troubleshoot:**
```bash
oc get ingressnodefirewall
oc get <resource> <name> -o yaml
oc get crds | grep ingressnodefirewall
oc get pods -n openshift-ingress-node-firewall
oc adm must-gather -- gather_ingress_node_firewall
```

**SNO annotation requirement:**
```bash
oc annotate ns/openshift-ingress-node-firewall workload.openshift.io/allowed=management
```

## Relationships
- **eBPF Manager Operator** — optional integration (Tech Preview) for managing eBPF program lifecycle via bpfman
- **OVN-Kubernetes / network policy** — Ingress Node Firewall operates at the node/NIC level (layer 3/4), complementing Kubernetes NetworkPolicy which operates at the pod level
- **OLM (Operator Lifecycle Manager)** — installed via Subscription/OperatorGroup from `redhat-operators` catalog
- **Pod Security Admission** — namespace requires `privileged` enforce label
- **Single-Node OpenShift (SNO)** — requires additional `workload.openshift.io/allowed=management` annotation on the namespace

## Exam-Relevant Points
- The `IngressNodeFirewallConfig` CR **must** be named `ingressnodefirewallconfig` and created in the `openshift-ingress-node-firewall` namespace
- Only **stateless** rules are supported
- Rules use `order` field (ascending, 1–100 per CIDR); lower order = higher priority
- Port ranges use format `"<start>:<end-1>"` (e.g., `"8000-9000"`)
- The verification webhook **prevents blocking critical cluster services** like the API server
- NICs without native XDP support run at **lower performance**
- Three CRDs are created: `ingressnodefirewallconfigs`, `ingressnodefirewalls`, `ingressnodefirewallnodestates`
- For SNO clusters, the namespace needs annotation `workload.openshift.io/allowed=management`
- `oc adm must-gather -- gather_ingress_node_firewall` collects firewall-specific diagnostics including eBPF bpftool outputs
- eBPF Manager integration is **Technology Preview** — not supported for production use

