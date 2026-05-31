---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/postinstallation-configuration
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-postinstal.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:20

## Overview

This page covers the postinstallation configuration steps for OpenShift Virtualization (OpenShift CNV) on OpenShift Container Platform 4.17. It addresses three main areas: node placement rules for controlling where virtualization components run, network configuration (Linux bridge, SR-IOV, live migration networks, load balancers), and storage configuration (default storage classes, Hostpath Provisioner). These are tasks performed after the initial OpenShift Virtualization operator installation.

## Key Concepts

- **Node placement rules** control where OpenShift Virtualization Operators, workloads, and controllers are scheduled. Three rule types: `nodeSelector`, `affinity`, and `tolerations`.
- **Three objects** accept node placement rules: `Subscription` (OLM Operators), `HyperConverged` (infra + workloads), and `HostPathProvisioner` (storage).
- The `Subscription` object does **not** support `affinity` — only `nodeSelector` and `tolerations`.
- The `HyperConverged` CR separates placement for `spec.infra.nodePlacement` and `spec.workloads.nodePlacement`.
- **HPP and OpenShift Virtualization components must be on the same nodes** — otherwise VMs using HPP storage cannot run.
- VMs cannot be present on nodes when configuring workload node placement rules.
- **Linux bridge** via Kubernetes NMState Operator is the most efficient method for connecting a VM to a VLAN.
- **IPAM in NADs is not supported** for virtual machines.
- A **dedicated secondary network for live migration** minimizes network saturation on tenant workloads. Configured via a `NetworkAttachmentDefinition` in the `openshift-cnv` namespace, referenced in `HyperConverged` CR's `spec.liveMigrationConfig.network`.
- **SR-IOV** network devices are configured via `SriovNetworkNodePolicy` CR. Mellanox NICs reboot nodes when VFs increase; Intel NICs reboot only if `intel_iommu=on` and `iommu=pt` kernel params are missing.
- **MetalLB Operator** enables load balancer services for VMs.
- All OpenShift Virtualization components run in the `openshift-cnv` namespace.

## Commands and Syntax

**Edit node placement rules:**
```bash
oc edit <resource_type> <resource_name> -n openshift-cnv
```

**HyperConverged CR — node placement with nodeSelector:**
```yaml
apiVersion: hco.kubevirt.io/v1beta1
kind: HyperConverged
metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv
spec:
  infra:
    nodePlacement:
      nodeSelector:
        example.io/example-infra-key: example-infra-value
  workloads:
    nodePlacement:
      nodeSelector:
        example.io/example-workloads-key: example-workloads-value
```

**Linux bridge NNCP:**
```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: br1-eth1-policy
spec:
  desiredState:
    interfaces:
      - name: br1
        type: linux-bridge
        state: up
        ipv4:
          enabled: false
        bridge:
          options:
            stp:
              enabled: false
          port:
            - name: eth1
```

**Live migration dedicated network NAD:**
```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: my-secondary-network
  namespace: openshift-cnv
spec:
  config: '{
    "cniVersion": "0.3.1",
    "name": "migration-bridge",
    "type": "macvlan",
    "master": "eth1",
    "mode": "bridge",
    "ipam": {
      "type": "whereabouts",
      "range": "10.200.5.0/24"
    }
  }'
```

**Live migration config in HyperConverged CR:**
```yaml
spec:
  liveMigrationConfig:
    completionTimeoutPerGiB: 800
    network: <NAD_name>
    parallelMigrationsPerCluster: 5
    parallelOutboundMigrationsPerNode: 2
    progressTimeout: 150
```

**Verify migration used secondary network:**
```bash
oc get vmi <vmi_name> -o jsonpath='{.status.migrationState.targetNodeAddress}'
```

## Relationships

- **Kubernetes NMState Operator** — required for Linux bridge networks (live migration, external VM access)
- **SR-IOV Operator** — manages SR-IOV network devices and attachments
- **MetalLB Operator** — enables load balancer services for VMs
- **OLM (Operator Lifecycle Manager)** — manages Subscription objects for operator deployment
- **Multus CNI** — provides secondary network attachment definitions
- **Whereabouts IPAM** — used for IP management on live migration secondary networks
- **HostPathProvisioner** — local storage provisioner that must co-locate with virtualization workloads
- **CSI (Container Storage Interface)** — default storage class configuration for VM disks

## Exam-Relevant Points

- The `Subscription` object does **not** support `affinity` — only `nodeSelector` and `tolerations`.
- The `HyperConverged` CR has **separate** `infra` and `workloads` sections under `nodePlacement`.
- **HPP pods must run on the same nodes as OpenShift Virtualization components** — this is a hard requirement.
- VMs **cannot be present** when configuring workload node placement rules.
- **IPAM is not supported** in NADs for virtual machines.
- Linux bridge NAD is the **most efficient** method for connecting a VM to a VLAN.
- The live migration network NAD **must be in the `openshift-cnv` namespace**.
- Live migration secondary network IP range **must not overlap** with the main network.
- Default live migration settings: `completionTimeoutPerGiB: 800`, `parallelMigrationsPerCluster: 5`, `parallelOutboundMigrationsPerNode: 2`, `progressTimeout: 150`.
- SR-IOV with Mellanox NICs causes node **reboots when VFs increase**; Intel NICs reboot only without proper kernel params (`intel_iommu=on`, `iommu=pt`).
- NAD must be in the **same namespace** as the pod or virtual machine using it.
- The Kubernetes NMState Operator is **required** for Linux bridge configuration — it is not optional if you need external VM network access or live migration over bridge networks.

