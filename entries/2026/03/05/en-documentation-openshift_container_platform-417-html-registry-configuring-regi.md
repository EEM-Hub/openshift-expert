---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/registry/configuring-registry-operator
source: sources/en-documentation-openshift_container_platform-417-html-registry-configuring-regi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:36

## Overview

The Image Registry Operator in OpenShift Container Platform manages a single instance of the internal image registry, handling all configuration including storage setup, routing, replication, and pruning behavior. Its behavior varies significantly by platform — cloud platforms get automatic storage configuration, while bare metal, Nutanix, and vSphere require manual post-install configuration.

## Key Concepts

- **Image Registry Operator** installs and manages a single instance of the OpenShift image registry via the `configs.imageregistry.operator.openshift.io` custom resource (CR)
- **managementState** has three values:
  - `Managed` — Operator actively manages the registry and storage
  - `Unmanaged` — Operator ignores configuration changes
  - `Removed` — Operator removes the registry instance and tears down provisioned storage
- **Storage auto-configuration** only occurs on installer-provisioned infrastructure (IPI) clusters on AWS, Azure, GCP, IBM, or RHOSP
- **Bare metal, Nutanix, and vSphere** — the Operator bootstraps as `Removed`; admin must manually switch to `Managed` and configure storage post-install
- **spec.storage.managementState** — separate from the Operator's managementState; controls whether the Operator manages the underlying storage (encryption, lifecycle)
- **Image pruner behavior** is orthogonal to Operator managementState but is affected by it:
  - `Managed` → `--prune-registry=true` (prunes images from registry storage)
  - `Removed` → `--prune-registry=false` (only prunes image metadata in etcd)
- **topologySpreadConstraints** distribute registry pods across hostnames, worker nodes, and zones (cloud) or just hostnames and workers (bare metal/vSphere)
- **Storage credentials** are provided via a separate secret `image-registry-private-configuration-user` in the `openshift-image-registry` namespace

## Commands and Syntax

**Enable the default external route:**
```shell
oc patch configs.imageregistry.operator.openshift.io/cluster --type merge -p '{"spec":{"defaultRoute":true}}'
```

**Add trusted CAs for external registries:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-registry-ca
data:
  registry.example.com: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
  registry-with-port.example.com..5000: |   # Note: colon replaced with ..
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
```
```shell
oc create configmap registry-config --from-file=<external_registry_address>=ca.crt -n openshift-config
oc edit image.config.openshift.io cluster
```
Then set `spec.additionalTrustedCA.name: registry-config`.

**Create custom storage credentials:**
```shell
oc create secret generic image-registry-private-configuration-user \
  --from-literal=KEY1=value1 --from-literal=KEY2=value2 \
  --namespace openshift-image-registry
```

## Relationships

- **Cluster installation** — registry behavior depends on IPI vs UPI and platform type
- **Image pruning** — the `Pruning` CR manages the pruner independently, but the Operator's managementState affects whether the pruner removes actual image data or only etcd metadata
- **Pod scheduling** — uses `topologySpreadConstraints` (related to Kubernetes scheduler and node topology)
- **External registry trust** — configured via `image.config.openshift.io/cluster` CR, separate from the registry Operator CR
- **Storage backends** — platform-specific configuration (S3 for AWS, Blob for Azure, GCS for GCP, PVCs for bare metal/vSphere)
- **Routes** — the `defaultRoute` and `routes` parameters connect to OpenShift's routing layer (re-encrypt TLS)

## Exam-Relevant Points

- On **bare metal and vSphere**, the registry starts as `Removed` — you must change it to `Managed` and configure storage before it works
- Storage is **only auto-configured on IPI clusters** for AWS, Azure, GCP, IBM, RHOSP
- The **pruner still works** even when the Image Registry Operator is not `Managed`, but with `Removed` it only prunes etcd metadata, not registry blobs
- The **port delimiter** in additional CA config maps is `..` (double dot), not `:` — e.g., `registry.example.com..5000`
- Custom storage credentials go in secret `image-registry-private-configuration-user` in namespace `openshift-image-registry`
- The CRD name is `configs.imageregistry.operator.openshift.io` — the cluster-scoped instance is named `cluster`
- `defaultRoute` enables an external route with **re-encrypt** encryption
- `spec.storage.managementState` set to `Managed` means the Operator may apply defaults like **S3 encryption** — use `Unmanaged` to prevent this

