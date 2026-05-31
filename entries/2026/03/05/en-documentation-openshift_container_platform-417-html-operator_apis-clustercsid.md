---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/clustercsidriver-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-clustercsid.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:04



## Overview

The `ClusterCSIDriver` is an OpenShift operator API resource (`operator.openshift.io/v1`) that manages and configures CSI (Container Storage Interface) driver operators installed by default in OpenShift. The object name must match the CSI driver it operates. It provides platform-specific storage driver configuration for AWS, Azure, GCP, IBM Cloud, and vSphere, including encryption key management and storage class lifecycle control.

## Key Concepts

- **ClusterCSIDriver** is a cluster-scoped resource (no namespace) — Compatibility Level 1 (stable within a major release for 12+ months or 3 minor releases)
- The object **name must equal the CSI driver name** it manages (constrained by the `CSIDriverName` type)
- **`spec.driverConfig`** provides platform-specific configuration; omitting it defers to platform defaults
- **`spec.storageClassState`** controls storage class lifecycle:
  - `Managed` (default) — operator continuously reconciles and creates storage classes
  - `Unmanaged` — operator stops reconciling previously created storage classes
  - `Removed` — operator deletes storage classes it previously created
- **`spec.managementState`** controls whether the operator manages the component
- **Log levels** apply to both the operand (`logLevel`) and the operator itself (`operatorLogLevel`): `Normal`, `Debug`, `Trace`, `TraceAll`
- **`unsupportedConfigOverrides`** — overrides final operator config; **unsupported by Red Hat**, blocks cluster upgrades, must be removed before upgrading
- Platform-specific encryption support:
  - **AWS**: `kmsKeyARN` for EBS encryption; EFS volume metrics via `efsVolumeMetrics` (Disabled or RecursiveWalk)
  - **Azure**: `diskEncryptionSet` (requires name, resourceGroup, subscriptionID)
  - **GCP**: `kmsKey` (requires keyRing, name, projectID; location defaults to "global")
  - **IBM Cloud**: `encryptionKeyCRN` (customer-managed root key CRN)
  - **vSphere**: snapshot limits (`globalMaxSnapshotsPerBlockVolume` default 3), granular overrides for vSAN and VVOL, `topologyCategories` for tag-based topology

## Commands and Syntax

```bash
# List all ClusterCSIDriver objects
oc get clustercsidrivers

# View a specific ClusterCSIDriver
oc get clustercsidriver <driver-name> -o yaml

# Patch storageClassState
oc patch clustercsidriver <driver-name> --type merge -p '{"spec":{"storageClassState":"Unmanaged"}}'
```

**API Endpoints:**
- `GET/POST/DELETE /apis/operator.openshift.io/v1/clustercsidrivers` — collection operations
- `GET/PUT/PATCH/DELETE /apis/operator.openshift.io/v1/clustercsidrivers/{name}` — individual resource
- `GET/PUT/PATCH /apis/operator.openshift.io/v1/clustercsidrivers/{name}/status` — status subresource

**AWS EFS metrics example fields:**
- `efsVolumeMetrics.state`: `Disabled` | `RecursiveWalk`
- `efsVolumeMetrics.recursiveWalk.fsRateLimit`: 1–100 (default 5)
- `efsVolumeMetrics.recursiveWalk.refreshPeriodMinutes`: 1–43200 (default 240)

## Relationships

- **CSI Drivers / StorageClasses** — ClusterCSIDriver manages the default storage classes for CSI drivers
- **Infrastructure resource** — vSphere topology values from the Infrastructure object take precedence over `topologyCategories`
- **Cluster Operators** — ClusterCSIDriver is managed by CSI driver operators (e.g., `aws-ebs-csi-driver-operator`)
- **KMS/Encryption** — integrates with cloud-provider key management (AWS KMS, Azure DES, GCP CMEK, IBM Cloud KP)
- **ClusterCSIDriverList** — the list kind returned by collection GET

## Exam-Relevant Points

- The **object name must match the CSI driver name** — this is a hard constraint
- **`storageClassState`** values and their behaviors (Managed/Unmanaged/Removed) are highly testable
- **`unsupportedConfigOverrides` blocks cluster upgrades** and is not supported by Red Hat
- Default vSphere snapshot limit is **3 per block volume**; increasing above 3 impacts performance
- AWS EFS volume metrics are **disabled by default**; RecursiveWalk can cause high CPU/memory
- The resource is **cluster-scoped** (no namespace) under API group `operator.openshift.io/v1`
- Log level valid values: **Normal, Debug, Trace, TraceAll** (defaults to Normal)
- Azure disk encryption set requires **three fields**: name, resourceGroup, subscriptionID
- GCP KMS key `location` defaults to **"global"** if not set

