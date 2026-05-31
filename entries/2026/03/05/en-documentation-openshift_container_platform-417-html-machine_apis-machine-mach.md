---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/machine-machine-openshift-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-machine-mach.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:03



## Overview
The Machine resource (`machine.openshift.io/v1beta1`) is the core API object representing a single machine (virtual or physical) in OpenShift's Machine API. It defines the desired state of a machine (spec) and tracks its observed state (status), serving as the bridge between cloud provider infrastructure and Kubernetes nodes. It has Compatibility level 2 (stable within a major release for at least 9 months or 3 minor releases).

## Key Concepts
- **Machine object** represents a single compute instance managed by the Machine API; each Machine corresponds to one Kubernetes Node
- **providerSpec** holds provider-specific (cloud-specific) configuration used during node creation — serialized inline as an opaque value
- **providerID** links the Machine to its cloud provider identity and must match the Node object's provider ID; used by cluster autoscaler to detect unregistered machines
- **lifecycleHooks** allow pausing machine operations at predefined lifecycle points:
  - **preDrain** — blocks draining (and subsequent termination)
  - **preTerminate** — blocks termination (runs after drain completes)
  - Each hook requires `name` (unique, CamelCase) and `owner` (identifies who/what is blocking)
- **taints** on the Machine spec are applied additively to the corresponding Node and actively reconciled (re-applied if manually removed), but the controller will not remove other taints
- **Machine phases**: `Failed`, `Provisioning`, `Provisioned`, `Running`, `Deleting`
- **status.nodeRef** points to the corresponding Kubernetes Node object
- **status.addresses** are queried from the cloud provider (types: Hostname, ExternalIP, InternalIP)
- **errorMessage/errorReason** are set only for terminal (non-transient) problems requiring manual intervention
- **lastOperation** tracks the most recent machine-controller action (type: Create/Delete/Update; state: Processing/Failed/Successful)
- **spec.metadata** controls labels, annotations, name prefix, and namespace for the auto-created Node

## Commands and Syntax

**API Endpoints:**
```
# List all machines across namespaces
GET /apis/machine.openshift.io/v1beta1/machines

# Namespaced operations
GET    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines
POST   /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines
DELETE /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines

# Single machine operations
GET    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines/{name}
PUT    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines/{name}
PATCH  /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines/{name}
DELETE /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines/{name}

# Status subresource
GET    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines/{name}/status
PUT    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines/{name}/status
PATCH  /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machines/{name}/status
```

**CLI equivalents:**
```bash
# List machines
oc get machines -n openshift-machine-api

# Describe a specific machine
oc describe machine <name> -n openshift-machine-api

# Check machine phase
oc get machines -n openshift-machine-api -o wide
```

**fieldValidation parameter** (POST/PUT/PATCH): `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict`

## Relationships
- **MachineSet** creates and manages Machine objects (owner reference)
- **MachineHealthCheck** monitors Machine conditions and remediates unhealthy ones
- **Node** — each Machine has a 1:1 relationship with a Node (linked via `status.nodeRef` and `providerID`)
- **Cluster Autoscaler** uses `providerID` to compare machines vs. nodes and identify unregistered machines for deletion
- **Machine Controller** (actuator) sets `providerID`, reconciles taints, and manages lifecycle
- **providerSpec.value** contains cloud-specific types (e.g., AWSMachineProviderConfig, GCPMachineProviderSpec)
- **ControlPlaneMachineSet** manages Machine objects for control plane nodes

## Exam-Relevant Points
- Machine API group is `machine.openshift.io/v1beta1` — know this exact API group and version
- Machine phases: **Failed, Provisioning, Provisioned, Running, Deleting** — know the lifecycle
- Lifecycle hooks have two types: **preDrain** (blocks drain + termination) and **preTerminate** (blocks termination, runs after drain)
- Taints on Machine spec are **additively reconciled** — the controller re-applies them if removed but does not remove other taints
- The `providerID` field is critical for **cluster autoscaler** integration
- Machines are **namespaced** resources (typically in `openshift-machine-api`)
- `errorMessage`/`errorReason` indicate **terminal errors** requiring manual intervention, not transient issues
- The status subresource is separately accessible (important for RBAC — status updates use different permissions)
- Compatibility level 2: stable for minimum 9 months or 3 minor releases within a major release

