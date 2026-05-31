---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/csisnapshotcontroller-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-csisnapshot.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:06



## Overview

The CSISnapshotController is an OpenShift operator API resource (`operator.openshift.io/v1`) that configures and manages the CSI (Container Storage Interface) snapshot controller component. The canonical instance is named `cluster`. It is a Compatibility Level 1 resource, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **CSISnapshotController** is an operator-managed resource that controls CSI volume snapshot functionality in OpenShift
- The canonical (and expected) resource name is `cluster`
- It follows the standard OpenShift operator pattern with `spec` (user-configurable) and `status` (observed state) sections
- **logLevel** controls operand logging: valid values are `Normal`, `Debug`, `Trace`, `TraceAll` (default: `Normal`)
- **operatorLogLevel** controls the operator's own logging independently from the operand, same valid values
- **managementState** controls whether the operator actively manages the component
- **unsupportedConfigOverrides** allows overriding computed configuration but is unsupported by Red Hat, blocks cluster upgrades, and must be removed before upgrading
- **observedConfig** is a sparse config the controller has observed from cluster state; it lives in `spec` because it serves as input to the operator's reconciliation

## Commands and Syntax

```bash
# Read the CSISnapshotController resource
oc get csisnapshotcontroller cluster -o yaml

# API endpoint to list all CSISnapshotControllers
GET /apis/operator.openshift.io/v1/csisnapshotcontrollers

# API endpoint for a specific instance
GET /apis/operator.openshift.io/v1/csisnapshotcontrollers/{name}

# API endpoint for status subresource
GET /apis/operator.openshift.io/v1/csisnapshotcontrollers/{name}/status
```

API supports standard verbs: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` with `dryRun` and `fieldValidation` query parameters.

## Relationships

- Part of the **operator.openshift.io/v1** API group alongside other cluster operator configs (e.g., Storage, Console, DNS)
- Depends on **CSI drivers** being installed — the snapshot controller works with CSI-compliant storage backends
- Related to **VolumeSnapshot**, **VolumeSnapshotClass**, and **VolumeSnapshotContent** Kubernetes resources that the snapshot controller reconciles
- Follows the same operator pattern as other OpenShift operators (same `spec`/`status` structure, same `logLevel`/`managementState` fields)

## Exam-Relevant Points

- The canonical name for the CSISnapshotController resource is **`cluster`**
- The API group is **`operator.openshift.io/v1`**
- **`unsupportedConfigOverrides` blocks cluster upgrades** and must be removed before upgrading
- Log level valid values: `Normal`, `Debug`, `Trace`, `TraceAll` — these apply to both `logLevel` (operand) and `operatorLogLevel` (operator itself)
- The status subresource tracks `conditions`, `generations`, `observedGeneration`, `readyReplicas`, and `version`
- This is a **Compatibility Level 1** resource (stable for 12 months or 3 minor releases)

