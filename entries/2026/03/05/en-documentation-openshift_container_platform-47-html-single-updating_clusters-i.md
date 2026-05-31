---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.7/html-single/updating_clusters/index
source: sources/en-documentation-openshift_container_platform-47-html-single-updating_clusters-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:03

## Overview
This page covers the mechanisms and procedures for updating (upgrading) OpenShift Container Platform 4.7 clusters. It describes the OpenShift Update Service (OSUS), which provides over-the-air updates via a graph-based model, and covers update methods including web console, CLI, canary rollouts, restricted network updates, and clusters with RHEL compute machines.

## Key Concepts
- **OpenShift Update Service (OSUS)**: Hosted service providing over-the-air updates via a directed graph of version vertices and edges representing safe upgrade paths
- **Cluster Version Operator (CVO)**: Checks OSUS for valid updates, uses release images to perform updates; has `spec.overrides` for component management overrides
- **Machine Config Operator (MCO)**: Applies new configurations to cluster nodes during updates; cordons nodes based on `maxUnavailable` (default: `1`), applies config, reboots
- **Release verification pipeline**: Validates each release artifact for compatibility with cloud platforms, architectures, and component packages before making it available
- **Rollback is NOT supported**: Only upgrading to a newer version is supported; failed updates require Red Hat support
- **Unmanaged Operators**: Operators set to `Unmanaged` state are unsupported; CVO overrides block cluster upgrades entirely and put the cluster in an unsupported state
- **Canary rollout update**: Updating a subset of worker nodes first, evaluating health, then updating remaining nodes using custom MachineConfigPools
- **Upgrade channels**: Control release selection (not installed version); strategies include fast and stable channels
- **RHEL worker nodes**: Require additional manual steps; MCO does not update kubelet on RHEL machines — OpenShift API must be updated first
- **Restricted network clusters**: Require locally installed OSUS and mirrored images; cannot access public APIs
- **As of OCP 4.7.4**: Changes to global pull secret no longer trigger node drain or reboot

## Commands and Syntax
```bash
# Download existing pull secret
oc get secret/pull-secret -n openshift-config \
  --template='{{index .data ".dockerconfigjson" | base64decode}}' > <pull_secret_location>

# Add new registry credentials to pull secret
oc registry login --registry="<registry>" \
  --auth-basic="<username>:<password>" \
  --to=<pull_secret_location>

# Update the global pull secret
oc set data secret/pull-secret -n openshift-config \
  --from-file=.dockerconfigjson=<pull_secret_location>

# Create namespace for OSUS Operator
oc create -f update-service-namespace.yaml
```

**ConfigMap for secured registry (OSUS)**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-registry-ca
data:
  updateservice-registry: |    # Required key name for OSUS
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
  registry-with-port.example.com..5000: |  # Port colon replaced with ..
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
```

**Namespace for OSUS Operator**:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-update-service
  annotations:
    openshift.io/node-selector: ""
  labels:
    openshift.io/cluster-monitoring: "true"
```

## Relationships
- **CVO** → checks **OSUS** for available updates → uses **release images** from Quay
- **MCO** → applies machine configs during updates → manages node cordoning/rebooting
- **OLM** → installs the OSUS Operator on restricted networks
- **MachineConfigPools** → used for canary rollout strategies
- **Image registry mirroring** → required for restricted network updates
- **Upgrade channels** → tied to minor versions, affect which updates are offered
- **Global pull secret** → must be updated when using separate registries

## Exam-Relevant Points
- Rollback/revert to a previous version is **not supported** — contact Red Hat support on failure
- CVO overrides (`spec.overrides[].unmanaged: true`) **block cluster upgrades** and render the cluster unsupported
- Setting an Operator to `Unmanaged` makes that component unsupported; issues must be reproduced in `Managed` state
- MCO `maxUnavailable` defaults to **1** — controls how many nodes are cordoned simultaneously
- RHEL worker machines require the OpenShift API to be updated **before** the kubelet
- The OSUS config map key for registry CA certs must be named `updateservice-registry`
- Registry ports in config map keys use `..` instead of `:` (e.g., `registry.example.com..5000`)
- Restricted network clusters require a **locally installed OSUS** instance
- Canary updates use **custom MachineConfigPools** with pause/unpause workflow
- Updates can be performed via **web console** or **CLI** (`oc`)
- As of 4.7.4, pull secret changes **do not** trigger node drains or reboots

