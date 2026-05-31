---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/live-migration
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-live-migra.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:17

## Overview
Live migration in OpenShift Virtualization is the process of moving a running virtual machine (VM) to another node in the cluster without interrupting the workload. It is essential for cluster upgrades, node maintenance, and draining operations. Migration traffic is encrypted with TLS by default, and administrators can tune migration behavior globally via the `HyperConverged` CR or per-group via `MigrationPolicy` objects.

## Key Concepts
- **Live migration** moves a running VM to another node with zero downtime to the virtual workload
- **Pre-copy mode** (default): iteratively copies memory pages to the destination while the VM continues running on the source
- **Post copy mode** (opt-in): triggers when pre-copy doesn't converge within the timeout; pauses source CPUs, transfers minimum pages, activates destination CPUs, then copies remaining pages at runtime — impacts performance and should not be used with critical data or unstable networks
- **Memory dirty rate**: the rate at which a VM modifies memory pages; high dirty rates can prevent migration convergence
- Traffic is **TLS-encrypted by default**
- Default **parallel migrations per cluster**: 5
- Default **parallel outbound migrations per node**: 2
- Default **progressTimeout**: 150 seconds
- Default **bandwidthPerMigration**: 0 (unlimited)
- A **dedicated Multus network** for live migration is highly recommended to avoid saturating tenant workload networks
- **MigrationPolicy** objects allow per-group migration configurations using label selectors (VM labels and/or namespace labels)
- If multiple policies match a VM, the one with the **most matching labels** wins; ties broken alphabetically by label key

## Commands and Syntax

**Edit HyperConverged CR (cluster-wide migration settings):**
```shell
oc edit hyperconverged kubevirt-hyperconverged -n openshift-cnv
```

**HyperConverged liveMigrationConfig fields:**
```yaml
spec:
  liveMigrationConfig:
    bandwidthPerMigration: 64Mi        # bytes/sec, 0 = unlimited
    completionTimeoutPerGiB: 800       # seconds per GiB of memory
    parallelMigrationsPerCluster: 5    # concurrent migrations cluster-wide
    parallelOutboundMigrationsPerNode: 2  # outbound per node
    progressTimeout: 150               # seconds before cancel if no progress
    allowPostCopy: false               # enable post copy mode
```

**Heavy workload tuning example:**
```yaml
spec:
  liveMigrationConfig:
    bandwidthPerMigration: 0Mi         # unlimited for heavy workloads
    completionTimeoutPerGiB: 150       # lower to trigger post copy sooner
    parallelOutboundMigrationsPerNode: 1  # single VM per node
    allowPostCopy: true
```

**Initiate migration via CLI — create VirtualMachineInstanceMigration:**
```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachineInstanceMigration
metadata:
  name: <migration_name>
spec:
  vmiName: <vm_name>
```
```shell
oc create -f <migration_name>.yaml
```

**Initiate/cancel migration via virtctl:**
```shell
virtctl migrate <vm_name>
virtctl migrate-cancel <vm_name>
```

**Cancel migration via CLI (delete the migration object):**
```shell
oc delete vmim <migration_name>
```

**Verify migration status:**
```shell
oc describe vmi <vm_name> -n <namespace>
```

**MigrationPolicy object:**
```yaml
apiVersion: migrations.kubevirt.io/v1alpha1
kind: MigrationPolicy
metadata:
  name: <migration_policy>
spec:
  selectors:
    namespaceSelector:
      hpc-workloads: "True"
    virtualMachineInstanceSelector:
      kubevirt.io/environment: "production"
```

## Relationships
- **Storage**: Requires `ReadWriteMany` (RWX) shared storage for live migration to work
- **Networking**: Dedicated Multus network recommended; relates to secondary network configuration topics
- **Node management**: Live migration is triggered during node drains (maintenance, upgrades); connects to eviction strategies and run strategies
- **HyperConverged CR**: Central configuration object in `openshift-cnv` namespace; also governs other OpenShift Virtualization settings
- **Monitoring**: Migration metrics available via Prometheus queries and the web console Migration/Metrics tabs
- **CPU models**: Host model CPU VMs require compatible destination nodes

## Exam-Relevant Points
- Live migration requires **RWX shared storage** — this is a hard requirement
- Migration traffic is **encrypted with TLS by default**
- Default parallel migrations: **5 cluster-wide**, **2 outbound per node**
- Configuration is done in the **HyperConverged CR** in the **`openshift-cnv`** namespace
- `bandwidthPerMigration: 0` means **unlimited** (default)
- **Post copy mode** must be explicitly enabled (`allowPostCopy: true`); not recommended for critical data or unstable networks
- To initiate migration via CLI, create a **`VirtualMachineInstanceMigration`** object (kind, not virtctl)
- To cancel migration via CLI, **delete** the `VirtualMachineInstanceMigration` object (`oc delete vmim`)
- `virtctl migrate` and `virtctl migrate-cancel` are shorthand alternatives
- Only **cluster administrators** can initiate live migration (the Migrate action is visible to all users)
- **MigrationPolicy** uses label selectors on both VMs and namespaces; most-matching-labels policy wins
- Spare memory capacity calculation: `(max parallel draining nodes) × (highest total VM memory request across nodes)`
- Deleting a `spec.liveMigrationConfig` field restores its **default value**

