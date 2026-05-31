---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/about
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-about.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:15

## Overview

This page covers the fundamentals of OpenShift Virtualization in OpenShift Container Platform 4.17, including its capabilities, VMware vSphere comparison, supported limits, security policies, and architecture. OpenShift Virtualization enables running and managing virtual machines alongside container workloads using Kubernetes custom resources.

## Key Concepts

- **OpenShift Virtualization** adds VM management to OCP using Kubernetes custom resources — supports creating/managing Linux and Windows VMs, live migration, importing/cloning VMs, and running VMs alongside pods
- **Red Hat OpenShift Virtualization Engine** subscription allows unlimited VMs but prohibits running application containers
- **Volume/Access Modes**: Best practice is `ReadWriteMany` (RWX) access mode + `Block` volume mode. RWX is **required** for live migration. Block outperforms Filesystem mode
- **Cannot live migrate** VMs with: RWO access mode or passthrough features (GPUs) — set `evictionStrategy: None` for these
- **Single-node OpenShift (SNO)** does not support: high availability, pod disruption, live migration, or eviction strategies
- **virt-launcher pods** run `libvirt` in **session mode** as non-root (unprivileged), adhering to least privilege
- **Security**: Adheres to `restricted` Kubernetes pod security standards profile; VM workloads run as unprivileged pods
- **TLS certificate rotation**: KubeVirt (daily), CDI (every 15 days), MAC pool (yearly) — all automatic, no disruption
- **Minimum VM memory**: 512 MB per VM
- **Tested VM maximums**: 216 vCPUs (theoretical 255), 6 TB RAM (theoretical 16 TB), 20 TB single disk (theoretical 100 TB), 255 hot-pluggable disks
- **Cluster maximums**: 500 hosts (100 recommended), 10,000 defined VMs; >100 nodes consider RHACM for multi-cluster
- **Live migration defaults**: 2 outbound migrations per node, 5 concurrent per cluster
- **Storage**: Works best with Red Hat OpenShift Data Foundation; dedicated storage class required for Windows VM disks with ODF; Ceph RBD preferred over CephFS
- **Networking**: Supports OVN-Kubernetes or certified third-party CNI plugins; Multus for multiple network interfaces
- **Compliance**: Use Compliance Operator with `ocp4-moderate` and `ocp4-moderate-node` profiles (OpenSCAP/NIST-certified)

## Commands and Syntax

```bash
# View SCC definition for kubevirt-controller
oc get scc kubevirt-controller -o yaml

# View RBAC clusterrole for kubevirt-controller
oc get clusterrole kubevirt-controller -o yaml
```

## Relationships

- **OLM** deploys all OpenShift Virtualization operator pods
- **HyperConverged CR** is the single source of truth — creates CRs for all sub-operators
- **Architecture operators**: `virt-operator` (compute), `cdi-operator` (storage), `cluster-network-addons-operator` (network), `ssp-operator` (scaling), plus `hyperconverged-cluster-operator` (orchestration)
- **HCO → KubeVirt CR → virt-controller, virt-handler, virt-api**
- **CDI** (Containerized Data Importer) handles storage operations (data volumes, uploads, cloning)
- **NMState Operator** + **Multus** replace vSwitch/DvSwitch functionality from vSphere
- **Descheduler** + pod eviction policies replace VMware DRS
- **PV/PVC** replaces VMware Datastores; **StorageClass** replaces SPBM
- **RBAC** cluster roles aggregate: `kubevirt.io:view`, `kubevirt.io:edit`, `kubevirt.io:admin` extend OCP defaults

## Exam-Relevant Points

- **RWX + Block volume mode** is the recommended storage configuration for VMs
- **RWX is required for live migration** — RWO VMs cannot be live migrated
- **GPUs/passthrough prevent live migration** — must set `evictionStrategy: None`
- **SNO limitations**: no HA, no live migration, no pod disruption, no eviction strategies
- **VM workloads are unprivileged** — libvirt runs in session mode as non-root
- **Security profile**: `restricted` Kubernetes pod security standards
- **kubevirt-controller SCC**: allows hostpath volumes, SYS_NICE (CPU affinity), NET_BIND_SERVICE (DHCP/Slirp); does NOT allow privileged containers
- **Default RBAC roles**: view (read-only), edit (CRUD on VMs), admin (full + HyperConverged CR in openshift-cnv namespace)
- **TLS renewal cadence**: KubeVirt=daily, CDI=15 days, MAC pool=yearly
- **Tested limits**: 216 vCPUs, 6 TB RAM, 500 hosts, 10,000 VMs per cluster
- **Windows VMs on ODF require a dedicated storage class**
- **HyperConverged CR** is the single entrypoint for configuring OpenShift Virtualization
- **VMware migration mapping**: vMotion→Live migration, DRS→Descheduler, NSX→OVN-Kubernetes/Multus, Datastore→PV/PVC

