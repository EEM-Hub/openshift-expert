---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/virtual-machines
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-virtual-ma.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:22

## Overview

This page covers the creation and management of virtual machines (VMs) in OpenShift Virtualization (part of OpenShift Container Platform 4.17). It details multiple methods for creating VMs — from Red Hat golden images, instance types, templates, and command-line manifests — as well as VM configuration topics including snapshots, export, storage, networking, and live migration.

## Key Concepts

- **Golden images** — Preconfigured VM snapshots published as container disks in a secure registry; automatically imported by CDI into `openshift-virtualization-os-images` namespace as snapshots or PVCs; auto-updated by Red Hat
- **Boot sources** — Fully configured disk images with drivers; templates require a boot source; auto-updated boot sources use the cluster's default storage class
- **Instance types** — Reusable objects defining CPU/memory/resources for VMs; two CRDs: `VirtualMachineInstancetype` (namespaced) and `VirtualMachineClusterInstancetype` (cluster-wide); `cpu` and `memory` are required attributes and **cannot be overridden** at VM creation
- **Pre-defined instance types** (common-instancetypes) series:
  - **U** (Universal): burstable, 1:4 vCPU:memory
  - **O** (Overcommitted): overcommitted memory, burstable, 1:4
  - **CX** (Compute-exclusive): hugepages, dedicated CPU, isolated emulator threads, vNUMA, 1:2
  - **GN** (NVIDIA GPU): for NVIDIA GPU Operator workloads, 1:4
  - **M** (Memory-intensive): hugepages, burstable, 1:8
  - **N** (Network-intensive): hugepages, dedicated CPU, DPDK-capable nodes, 1:2
- **VM Preferences** — Reusable objects for non-resource VM characteristics (preferred disk bus, vCPU topology, etc.); two CRDs: `VirtualMachinePreference` and `VirtualMachineClusterPreference`; preferences don't override explicit VM values
- **RunStrategy** vs `spec.running`: `runStrategy` controls VM lifecycle (`Always`, `RerunOnFailure`, `Manual`, `Halted`); mutually exclusive with `spec.running`
- **Descheduler** — Can evict live-migratable VMs to rebalance; enable with `LiveMigratable` `evictionStrategy` and `descheduler.alpha.kubernetes.io/enable` annotation
- **ConfigMaps, Secrets, ServiceAccounts** can be added as disks to VMs
- **Snapshots** — Online (live) snapshots supported for VMs with `virtio-fs` or hotplugged disks require special consideration; based on CSI volume snapshots
- **VM Export** — Export VM volumes via `VirtualMachineExport` CR; supports raw/gzip/dir formats; can export from VM, snapshot, or PVC

## Commands and Syntax

**Create instance type via virtctl:**
```bash
virtctl create instancetype --cpu 2 --memory 256Mi
virtctl create instancetype --cpu 2 --memory 256Mi | oc apply -f -
```

**Create preference via virtctl:**
```bash
virtctl create preference --volume-size 10Gi
```

**Create VM from command line:**
```bash
virtctl create vm --name rhel-9-minimal --volume-datasource src:openshift-virtualization-os-images/rhel9
```

**Configure custom golden images namespace (CLI):**
```bash
oc edit hyperconverged kubevirt-hyperconverged -n openshift-cnv
# Set spec.commonBootImageNamespace: <custom_namespace>
```

**Instance type manifest (minimal):**
```yaml
apiVersion: instancetype.kubevirt.io/v1beta1
kind: VirtualMachineInstancetype
metadata:
  name: example-instancetype
spec:
  cpu:
    guest: 1
  memory:
    guest: 128Mi
```

**VM manifest with instance type inference:**
```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: rhel-9-minimal
spec:
  instancetype:
    inferFromVolume: imported-volume-mk4lj
  preference:
    inferFromVolume: imported-volume-mk4lj
  runStrategy: Always
  dataVolumeTemplates:
  - metadata:
      name: imported-volume-mk4lj
    spec:
      sourceRef:
        kind: DataSource
        name: rhel9
        namespace: openshift-virtualization-os-images
```

**Snapshot operations:**
```bash
# Create snapshot (online snapshots supported)
oc apply -f <snapshot-manifest>.yaml
# Restore from snapshot
oc apply -f <restore-manifest>.yaml
```

**Export VM:**
```bash
virtctl vmexport create <export-name> --vm=<vm-name>
virtctl vmexport download <export-name> --volume=<volume> --output=<file>
```

## Relationships

- **CDI (Containerized Data Importer)** — Manages golden image import and storage
- **SSP Operator** — Manages Scheduling, Scale, and Performance; deploys common instance types and templates; deprecated templates tracked via labels
- **CSI drivers** — Required for snapshot support; storage class must support `VolumeSnapshot`
- **HyperConverged CR** — Central configuration for OpenShift Virtualization (golden image namespace, feature gates)
- **DataSources/DataVolumes** — Connect boot sources to VM templates
- **Storage profiles** — Affect template compatibility, especially on single-node OpenShift
- **Live migration** — Related to descheduler, eviction strategies, and node maintenance
- **NVIDIA GPU Operator** — Required for GN-series instance types

## Exam-Relevant Points

- **Do NOT create VMs in `openshift-*` namespaces** — use custom namespaces without the `openshift` prefix
- Golden images are stored in `openshift-virtualization-os-images` by default; customizable via `spec.commonBootImageNamespace` in the `HyperConverged` CR
- Instance type `cpu` and `memory` are **required** and **cannot be overridden** when creating a VM from an instance type
- `VirtualMachineInstancetype` is namespaced; `VirtualMachineClusterInstancetype` is cluster-wide
- `VirtualMachinePreference` is namespaced; `VirtualMachineClusterPreference` is cluster-wide
- Pre-defined instance type naming: `<series><version>.<size>` (e.g., `u1.medium`, `cx1.2xlarge`)
- `runStrategy` and `spec.running` are **mutually exclusive**
- `runStrategy: Always` — VM restarts if it stops; `Halted` — VM is stopped; `RerunOnFailure` — restarts only on failure; `Manual` — manual start/stop via `virtctl`
- For single-node OpenShift: do not set `evictionStrategy` for templates/VMs using data volumes or storage profiles
- To remove deprecated designation from copied templates: remove labels `template.kubevirt.io/type: "base"` and `template.kubevirt.io/version` plus annotation `template.kubevirt.io/deprecated`
- `virtctl` is the primary CLI tool for VM manifest creation and management
- Boot sources labeled **Available boot source** vs **Boot source required** in the web console
- Instance type preferences use `inferFromVolume` to automatically detect appropriate settings from the boot source

