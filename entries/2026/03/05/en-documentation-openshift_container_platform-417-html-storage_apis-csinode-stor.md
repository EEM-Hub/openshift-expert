---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/csinode-storage-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-csinode-stor.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:59



## Overview

The CSINode resource (`storage.k8s.io/v1`) represents information about all CSI (Container Storage Interface) drivers installed on a particular node in an OpenShift/Kubernetes cluster. CSINode objects are automatically created and populated by the kubelet via the node-driver-registrar sidecar container — CSI drivers do not need to create them directly. Each CSINode shares the same name as its corresponding node and has an OwnerReference pointing to that node object.

## Key Concepts

- **CSINode** is a cluster-scoped resource at API group `storage.k8s.io/v1`
- Automatically managed by the **kubelet** during plugin registration — no manual creation needed
- Uses the **node-driver-registrar** sidecar container to populate driver information
- CSINode name **must match** the Kubernetes node name (`metadata.name`)
- Has an **OwnerReference** pointing to the corresponding Node object
- If a CSINode object is missing, either no CSI drivers are on the node or the kubelet version is too old
- **`spec.drivers`** is required and contains an array of installed CSI driver info
- Each driver entry requires **`name`** (must match CSI `GetPluginName()`) and **`nodeID`** (the node identifier from the storage system's perspective)
- **`nodeID`** enables name translation between Kubernetes node names and storage system node names (e.g., "node1" vs "nodeA")
- **`topologyKeys`** allow drivers to advertise topology awareness (e.g., zone, region labels); kubelet exposes these as node labels
- **`allocatable.count`** optionally limits the maximum number of unique volumes a node can use for a given driver

## Commands and Syntax

**API Endpoints:**

```
# List/create CSINodes
GET/POST /apis/storage.k8s.io/v1/csinodes

# Delete collection
DELETE /apis/storage.k8s.io/v1/csinodes

# Single CSINode CRUD
GET/PUT/PATCH/DELETE /apis/storage.k8s.io/v1/csinodes/{name}
```

**Inspect CSINode via CLI:**
```bash
oc get csinodes
oc get csinode <node-name> -o yaml
```

**Example structure:**
```yaml
apiVersion: storage.k8s.io/v1
kind: CSINode
metadata:
  name: node1  # must match node name
spec:
  drivers:
  - name: csi.example.com
    nodeID: "nodeA"
    topologyKeys: ["topology.example.com/zone"]
    allocatable:
      count: 50
```

## Relationships

- **Node** — CSINode has a 1:1 relationship with Node objects (same name, OwnerReference)
- **CSIDriver** — CSINode tracks per-node state for drivers defined by CSIDriver objects
- **PersistentVolume / StorageClass** — topology keys on CSINode influence topology-aware dynamic provisioning
- **node-driver-registrar** — the sidecar container that triggers kubelet to populate CSINode
- **VolumeAttachment** — uses the nodeID from CSINode to communicate with storage backends

## Exam-Relevant Points

- CSINode objects are **automatically created by kubelet**, not by CSI drivers directly
- CSINode name **must equal** the Kubernetes node name
- The **`nodeID`** field allows Kubernetes to map its node names to storage system node identifiers
- **`topologyKeys`** enable topology-aware volume provisioning (zone/region awareness)
- **`allocatable.count`** sets the max number of volumes per node for a driver; if unset, it's unbounded
- A missing CSINode means no CSI drivers are present or kubelet is too old
- The **node-driver-registrar** sidecar is the mechanism that registers CSI drivers with kubelet
- CSINode has an **OwnerReference** to its Node — if the node is deleted, the CSINode is garbage collected

