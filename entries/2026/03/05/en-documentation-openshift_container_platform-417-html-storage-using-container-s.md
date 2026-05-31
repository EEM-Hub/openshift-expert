---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/using-container-storage-interface-csi
source: sources/en-documentation-openshift_container_platform-417-html-storage-using-container-s.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:58

## Overview
This page covers the Container Storage Interface (CSI) in OpenShift Container Platform 4.17, including CSI architecture (controllers and daemon sets), supported CSI drivers and their capabilities, dynamic provisioning via StorageClasses, CSI inline ephemeral volumes, the CSI Volume Admission plugin for pod security enforcement, and the Shared Resource CSI Driver Operator for sharing Secrets and ConfigMaps across namespaces.

## Key Concepts
- **CSI** is a standard interface allowing third-party storage vendors to provide storage plugins without modifying core Kubernetes code
- OpenShift 4.17 supports **CSI specification v1.6.0**
- CSI drivers ship as container images and require bridge components deployed by cluster admins
- **External CSI controllers**: A Deployment with 5 containers — snapshotter, resizer, attacher, provisioner, and the CSI driver itself
- **CSI driver daemon set**: Runs on every node; contains CSI driver registrar + CSI driver
- Controllers and drivers communicate via **UNIX Domain Sockets** — no CSI traffic leaves the pod
- CSI controller pods should run on **infrastructure nodes** to protect storage credentials
- The external attacher must run even for drivers that don't support third-party attach/detach
- **Volume populators** use the `datasource` field in PVC specs (Technology Preview)
- **CSI inline ephemeral volumes** are defined directly in Pod specs, follow pod lifecycle, supported only by Shared Resource, Azure File, and Secrets Store CSI drivers
- **CSI Volume Admission plugin** uses the `security.openshift.io/csi-ephemeral-volume-profile` label on CSIDriver objects to enforce pod security standards
- If no `csi-ephemeral-volume-profile` label is set, the driver is treated as **privileged** by default
- **Shared Resource CSI Driver** allows sharing Secrets/ConfigMaps across namespaces via `SharedSecret` and `SharedConfigMap` CRs (deprecated in OCP, now GA in Builds for Red Hat OpenShift 1.1)

## Commands and Syntax

**Create a default StorageClass for CSI:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: <storage-class>
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: <provisioner-name>
parameters:
  csi.storage.k8s.io/fstype: xfs
```

**Deploy an app using CSI-backed PVC:**
```bash
oc new-app mysql-persistent
oc get pvc
```

**Embed CSI inline ephemeral volume in a Pod:**
```yaml
volumes:
  - name: my-csi-inline-vol
    csi:
      driver: inline.storage.kubernetes.io
      volumeAttributes:
        foo: bar
```

**CSI Volume Admission plugin label on CSIDriver:**
```yaml
kind: CSIDriver
metadata:
  name: csi.mydriver.company.org
  labels:
    security.openshift.io/csi-ephemeral-volume-profile: restricted
```

**Create a SharedSecret CR:**
```yaml
apiVersion: sharedresource.openshift.io/v1alpha1
kind: SharedSecret
metadata:
  name: my-share
spec:
  secretRef:
    name: <name of secret>
    namespace: <namespace of secret>
```

## Relationships
- **StorageClasses** → CSI drivers (provisioner field references CSI driver name)
- **PersistentVolumes / PersistentVolumeClaims** → traditional CSI volume consumption path
- **Pod Security Admission** → CSI Volume Admission plugin enforces namespace-level pod security profiles for ephemeral volumes
- **Feature Gates** → required to enable Shared Resource CSI Driver
- **RBAC** → controls which service accounts can use SharedSecret/SharedConfigMap CRs
- **Operators** → each CSI driver is managed by a CSI Driver Operator; OCP installs many by default
- **Infrastructure Nodes** → recommended for running CSI controller pods (credential security)

## Exam-Relevant Points
- OCP 4.17 supports **CSI spec v1.6.0**
- **AWS EFS** and **GCP Filestore** CSI drivers are **NOT installed by default** — must be installed manually
- Know the CSI driver capabilities matrix: e.g., AWS EBS supports snapshots and resize but not cloning; GCP PD supports all three
- VMware vSphere snapshots require **vSphere 8.0 Update 1+**
- Azure File cloning/snapshots are **Technology Preview**; cloning does not support NFS (only SMB via `azurefile-csi` storage class)
- Default StorageClass annotation: `storageclass.kubernetes.io/is-default-class: "true"`
- CSI inline ephemeral volumes are supported only by **Shared Resource**, **Azure File**, and **Secrets Store** CSI drivers
- Without the `csi-ephemeral-volume-profile` label, a CSI driver defaults to **privileged** profile, meaning ephemeral volumes only work in **privileged namespaces**
- Shared Resource CSI Driver defaults: **restricted** profile; Azure File CSI Driver defaults: **privileged** profile
- CSI controller containers communicate with driver via **UNIX Domain Sockets** — security boundary at the pod level
- Volume populators are **Technology Preview** and OCP does not ship any by default
- Shared Resource CSI Driver is **deprecated** in OCP; migrated to Builds for Red Hat OpenShift 1.1

