---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/ebpf-manager-operator
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-ebpf.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:45

## Overview

The eBPF Manager Operator provides centralized management and secure deployment of eBPF (Extended Berkeley Packet Filter) programs across an OpenShift cluster. It uses Kubernetes CRDs to manage eBPF programs packaged as OCI container images, simplifying lifecycle management while enforcing RBAC-based access control. **This is a Technology Preview feature** — not supported for production use.

## Key Concepts

- **eBPF** — extends the original Berkeley Packet Filter; acts as a virtual machine inside the Linux kernel to run sandboxed programs in response to events (network packets, system calls, kernel functions)
- **bpfman** — the system daemon that manages eBPF programs via a gRPC API
- **eBPF CRDs** — custom resources like `XdpProgram` and `TcProgram` for loading programs; `BpfProgram` CRD represents the state of loaded programs
- **bpfman-agent** — runs as a DaemonSet, ensuring eBPF programs on each node match desired state
- **bpfman-operator** — manages the lifecycle of bpfman-agent and CRDs using the Operator SDK
- eBPF Manager holds elevated privileges so application pods don't need them — access is controlled via standard Kubernetes RBAC
- eBPF maps are volume-mounted via a **CSI driver**, allowing unprivileged pods to access them
- Supports coexistence of multiple eBPF programs from different sources using protocols like **libxdp**
- Compatible with existing eBPF libraries: **Cilium, libbpf, Aya**

## Commands and Syntax

**CLI Installation:**

1. Create the `bpfman` namespace (with privileged pod security):
```yaml
apiVersion: v1
kind: Namespace
metadata:
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/enforce-version: v1.24
  name: bpfman
```

2. Create an OperatorGroup:
```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: bpfman-operators
  namespace: bpfman
```

3. Create a Subscription (channel: `alpha`, source: `community-operators`):
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: bpfman-operator
  namespace: bpfman
spec:
  name: bpfman-operator
  channel: alpha
  source: community-operators
  sourceNamespace: openshift-marketplace
```

4. Verify installation:
```bash
oc get ip -n bpfman
oc get csv -n bpfman
```

**Deploying a sample eBPF program:**
```bash
curl -L https://github.com/bpfman/bpfman/releases/download/v0.5.1/go-xdp-counter-install-selinux.yaml -o go-xdp-counter-install-selinux.yaml
oc create -f go-xdp-counter-install-selinux.yaml
oc get all -o wide -n go-xdp-counter
oc get xdpprogram go-xdp-counter-example
oc logs <pod_name> -n go-xdp-counter
```

## Relationships

- **Ingress Node Firewall Operator** — can be configured to use the eBPF Manager Operator
- **Operator Lifecycle Manager (OLM)** — eBPF Manager is installed via Subscription/OperatorGroup CRDs through OLM
- **Security Profiles Operator** — the sample deployment creates a `SelinuxProfile` resource for SELinux integration
- **CSI (Container Storage Interface)** — used to volume-mount eBPF maps into application pods without requiring privileged access
- **RBAC** — controls which users/applications can create eBPF program CRDs
- **Pod Security Standards** — the bpfman namespace requires `privileged` enforcement level

## Exam-Relevant Points

- eBPF Manager Operator is **Technology Preview** — not production-supported
- Installed in the `bpfman` namespace with **privileged** pod security enforcement
- Uses the `alpha` channel from `community-operators` source
- The operator uses a **DaemonSet** (bpfman-agent) to manage eBPF programs on every node
- eBPF programs are packaged as **OCI container images**
- Applications access eBPF maps via **CSI volume mounts** — no privileged pods needed
- Program types have their own CRDs: `XdpProgram`, `TcProgram`, etc.
- Successful XDP program status shows `ReconcileSuccess`
- The sample deployment creates: Namespace, ServiceAccount, ClusterRoleBinding, DaemonSet, XdpProgram, and SelinuxProfile

