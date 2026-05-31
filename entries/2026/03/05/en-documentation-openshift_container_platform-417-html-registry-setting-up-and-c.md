---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/registry/setting-up-and-configuring-the-registry
source: sources/en-documentation-openshift_container_platform-417-html-registry-setting-up-and-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:37

## Overview
This chapter covers configuring the OpenShift Container Platform built-in image registry storage backend across multiple cloud providers (AWS, GCP, Azure, OpenStack/RHOSP) and bare-metal/vSphere environments. It details how to create credential secrets, configure storage backends via the Image Registry Operator custom resource, and handle special scenarios like non-cloud infrastructure using PVCs or emptyDir.

## Key Concepts

- The **Image Registry Operator** manages the internal registry via the CR `configs.imageregistry.operator.openshift.io/cluster`
- Credentials are supplied through a secret named **`image-registry-private-configuration-user`** in namespace `openshift-image-registry`
- Each cloud provider has its own storage backend type (`s3`, `gcs`, `swift`, `azure`) with provider-specific secret keys
- On **user-provisioned infrastructure (UPI)**, storage may need manual configuration if the Operator cannot auto-provision
- **`managementState`** must be set to `Managed` (not `Removed`) for the registry to operate
- On non-cloud platforms (bare metal, vSphere), the registry defaults to `Removed` state and must be switched to `Managed`
- **`emptyDir`** can be used for non-production/testing but data is lost on pod restart
- **PVC-based storage** is used for bare metal, vSphere, and RHOSP Cinder volumes
- The `disableRedirect` option (RHOSP) proxies traffic through the registry instead of redirecting clients to object storage — useful when clients don't trust the storage SSL certificate
- Azure supports multiple cloud environments: `AzurePublicCloud`, `AzureUSGovernmentCloud`, `AzureChinaCloud`, `AzureGermanCloud`

## Commands and Syntax

**Create storage credential secret (AWS example):**
```bash
oc create secret generic image-registry-private-configuration-user \
  --from-literal=REGISTRY_STORAGE_S3_ACCESSKEY=myaccesskey \
  --from-literal=REGISTRY_STORAGE_S3_SECRETKEY=mysecretkey \
  --namespace openshift-image-registry
```

**Secret keys per provider:**
| Provider | Secret Keys |
|----------|------------|
| AWS S3 | `REGISTRY_STORAGE_S3_ACCESSKEY`, `REGISTRY_STORAGE_S3_SECRETKEY` |
| GCP GCS | `REGISTRY_STORAGE_GCS_KEYFILE` (file) |
| RHOSP Swift | `REGISTRY_STORAGE_SWIFT_USERNAME`, `REGISTRY_STORAGE_SWIFT_PASSWORD` |
| Azure | `REGISTRY_STORAGE_AZURE_ACCOUNTKEY` |

**Edit registry configuration:**
```bash
oc edit configs.imageregistry.operator.openshift.io/cluster
```

**AWS S3 storage config:**
```yaml
spec:
  storage:
    s3:
      bucket: <bucket_name>
      region: <region_name>
```

**GCP GCS storage config:**
```yaml
spec:
  storage:
    gcs:
      bucket: <bucket_name>
      projectID: <project_id>
      region: <region_name>
```

**Azure storage config:**
```yaml
spec:
  storage:
    azure:
      accountName: <storage_account_name>
      container: <container_name>
```

**Azure Government:**
```yaml
spec:
  storage:
    azure:
      accountName: <name>
      container: <container>
      cloudName: AzureUSGovernmentCloud
```

**RHOSP Swift storage config:**
```yaml
spec:
  storage:
    swift:
      container: <container_id>
```

**Set managementState to Managed (bare metal/vSphere):**
```bash
oc patch configs.imageregistry.operator.openshift.io cluster --type merge \
  --patch '{"spec":{"managementState":"Managed"}}'
```

**Configure emptyDir (non-production only):**
```bash
oc patch configs.imageregistry.operator.openshift.io cluster --type merge \
  --patch '{"spec":{"storage":{"emptyDir":{}}}}'
```

**Disable redirect (RHOSP):**
```bash
oc patch configs.imageregistry.operator.openshift.io cluster --type merge \
  --patch '{"spec":{"disableRedirect":true}}'
```

**PVC for RHOSP Cinder with custom StorageClass:**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: csi-pvc-imageregistry
  namespace: openshift-image-registry
  annotations:
    imageregistry.openshift.io: "true"
spec:
  accessModes:
  - ReadWriteOnce
  volumeMode: Filesystem
  resources:
    requests:
      storage: 100Gi
  storageClassName: <your_custom_storage_class>
```

**Replace PVC claim in registry config:**
```bash
oc patch configs.imageregistry.operator.openshift.io/cluster --type 'json' \
  -p='[{"op": "replace", "path": "/spec/storage/pvc/claim", "value": "csi-pvc-imageregistry"}]'
```

## Relationships

- **Image Registry Operator** — manages the registry; configured via `configs.imageregistry.operator.openshift.io`
- **Installation type** (IPI vs UPI) determines whether storage is auto-provisioned
- **Cloud provider credentials** — separate from cluster credentials; stored in `openshift-image-registry` namespace
- **StorageClasses and PVCs** — used for block-storage backends (Cinder, vSphere, bare metal)
- **Builds and deployments** depend on the internal registry being available and properly configured
- **S3-compatible storage** (e.g., Ceph RGW via `regionEndpoint`) can be used as an alternative to native AWS S3
- **TrustedCA** config map in `openshift-config` namespace for custom certificate authorities

## Exam-Relevant Points

- On **bare metal and vSphere**, the registry `managementState` defaults to **`Removed`** — you must change it to `Managed` and configure storage
- The credential secret is always named **`image-registry-private-configuration-user`** in namespace **`openshift-image-registry`**
- Know the **secret key names** for each cloud provider (S3: ACCESSKEY/SECRETKEY, GCS: KEYFILE, Swift: USERNAME/PASSWORD, Azure: ACCOUNTKEY)
- **`emptyDir`** storage is acceptable only for non-production; data does not persist across pod restarts
- The registry CR is always named **`cluster`** (`configs.imageregistry.operator.openshift.io/cluster`)
- For RHOSP with Cinder, you must create a **StorageClass** and **PVC** manually, then patch the registry config
- AWS S3 `regionEndpoint` for Rados Gateway must **not include an explicit port**
- Azure `cloudName` parameter controls which Azure environment is used (Government, China, German)
- `disableRedirect: true` forces traffic through the registry proxy instead of direct-to-storage — increases registry resource usage
- PVC for the registry must be in the **`openshift-image-registry`** namespace with annotation `imageregistry.openshift.io: "true"`
- S3 default `chunkSizeMiB` is **10 MiB** with minimum **5 MiB**
- `virtualHostedStyle: true` is needed to deploy to **hidden AWS regions**

