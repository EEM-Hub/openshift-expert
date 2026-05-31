---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_openstack/deploying-openstack-on-local-disk
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_openstack-d.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:54

## Overview
This page describes a day-2 operation for OpenShift Container Platform 4.17 on Red Hat OpenStack Platform (RHOSP) that moves the etcd database from a Cinder-backed root volume to a dedicated ephemeral local disk. This resolves and prevents performance issues caused by etcd running on network-attached storage.

## Key Concepts
- **etcd on local disk**: etcd is latency-sensitive; moving it from Cinder (network storage) to Nova ephemeral local disk improves performance
- **Nova ephemeral storage**: Must use a local storage backend, **not** `rbd`
- **MachineConfig `98-var-lib-etcd`**: A MachineConfig object that orchestrates four systemd units to format, mount, migrate, and relabel the etcd partition
- **Atomic migration**: Data is copied to `member.migrate` then moved to `member` to ensure atomic creation of a complete directory
- **XFS filesystem**: The ephemeral disk is formatted as XFS with the label `local-etcd` and mounted with `defaults,prjquota` options
- **WARNING**: Once the `98-var-lib-etcd.yaml` MachineConfig is applied, do **not** remove it — doing so breaks etcd and causes system instability
- **Rollback path**: Modify the `ControlPlaneMachineSet` to use a flavor without ephemeral disks; only remove the MachineConfig after CPMS update completes and no control plane nodes use ephemeral disks

## Commands and Syntax

**Create Nova flavor with ephemeral disk (≥10 GB):**
```bash
openstack flavor create --ram 16384 --disk 0 --ephemeral 10 --vcpus 4 <flavor_name>
```

**Install-config snippet for control plane with root volumes:**
```yaml
controlPlane:
  name: master
  platform:
    openstack:
      type: ${CONTROL_PLANE_FLAVOR}
      rootVolume:
        size: 25
        types:
        - ${CINDER_TYPE}
  replicas: 3
```

**Deploy the cluster:**
```bash
openshift-install create cluster --dir <installation_directory>
```

**Verify cluster health:**
```bash
oc wait clusteroperators --all --for=condition=Progressing=false
```

**Apply the MachineConfig:**
```bash
oc create -f 98-var-lib-etcd.yaml
```

**Verify migration completed:**
```bash
oc wait --timeout=45m --for=condition=Updating=false machineconfigpool/master
oc wait node --selector='node-role.kubernetes.io/master' --for condition=Ready --timeout=30s
oc wait clusteroperators --timeout=30m --all --for=condition=Progressing=false
```

## Relationships
- **MachineConfig Operator / Machine Config Pool**: The etcd migration is applied via MCO, which rolls out changes to the `master` MachineConfigPool
- **ControlPlaneMachineSet**: Used for rollback by switching to a flavor without ephemeral disks
- **etcd performance tuning**: Connects to recommended etcd practices and scalability/performance guidance
- **OpenStack Cinder & Nova**: Cinder provides root volumes (network storage); Nova ephemeral provides local disk
- **CRI-O ordering**: Migration systemd units run after mount but before CRI-O starts, ensuring etcd is not running during migration
- **Backup and restore**: Related to etcd backup/restore operations

## Exam-Relevant Points
- etcd should run on local disk for performance; Cinder-backed volumes introduce latency
- Nova ephemeral storage must use **local backend, not rbd**
- Minimum 75 GB storage for 3 control plane root volumes; minimum 10 GB ephemeral disk per control plane node
- The MachineConfig creates four systemd units: `var-lib-etcd.mount`, `create-local-etcd.service`, `migrate-to-local-etcd.service`, `relabel-var-lib-etcd.service`
- The ephemeral disk is identified by label `ephemeral0` and reformatted as XFS with label `local-etcd`
- **Never remove** the `98-var-lib-etcd` MachineConfig while ephemeral disks are in use — it will break etcd
- `restorecon` is used to fix SELinux labels on `/var/lib/etcd` after migration
- Use `oc wait` with `machineconfigpool/master` to confirm the rollout completes (up to 45-minute timeout)
- This is a **day-2 operation**, not part of initial installation

