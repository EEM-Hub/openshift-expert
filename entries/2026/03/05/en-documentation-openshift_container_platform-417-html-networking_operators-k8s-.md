---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/k8s-nmstate-about-the-k8s-nmstate-operator
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-k8s-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:47

## Overview

The Kubernetes NMState Operator provides a Kubernetes API for declarative, state-driven network configuration across OpenShift Container Platform cluster nodes using NMState. It enables configuration of network interfaces, DNS, and routing, and periodically reports node network interface state to the API server. It is supported on bare-metal, IBM Power/Z/LinuxONE, VMware vSphere, and RHOSP, with limited Azure support (DNS only).

## Key Concepts

- **NMState** — an open-source tool (`nmstate.github.io`) that reports on and configures node network state declaratively
- **Three core custom resources:**
  - **NodeNetworkState (NNS)** — reports current network state of a node (read-only)
  - **NodeNetworkConfigurationPolicy (NNCP)** — describes desired network configuration; applying this CR changes node networking (add/remove interfaces, etc.)
  - **NodeNetworkConfigurationEnactment (NNCE)** — reports which policies have been enacted on each node
- The Operator deploys the **NMState State Controller as a DaemonSet** across all cluster nodes
- The Operator **cannot update the primary NIC** or `br-ex` bridge on most on-premise networks
- On bare-metal, `br-ex` bridge updates are only supported if `br-ex` is set as the interface in a machine config manifest or via NNCP as a postinstallation task
- The NMState CR instance is a **singleton** and must be named `nmstate`
- The Operator installs into the **`openshift-nmstate`** namespace
- OLM does **not** automatically delete CRDs, CRs, or API Services on uninstall — manual cleanup is required
- Exposes **`kubernetes_nmstate_features_applied`** metrics to the Cluster Monitoring Operator

## Commands and Syntax

**CLI Installation (sequential steps):**

1. Create namespace:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-nmstate
spec:
  finalizers:
  - kubernetes
```

2. Create OperatorGroup:
```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-nmstate
  namespace: openshift-nmstate
spec:
  targetNamespaces:
  - openshift-nmstate
```

3. Create Subscription:
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: kubernetes-nmstate-operator
  namespace: openshift-nmstate
spec:
  channel: stable
  installPlanApproval: Automatic
  name: kubernetes-nmstate-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

4. Verify CSV: `oc get clusterserviceversion -n openshift-nmstate -o custom-columns=Name:.metadata.name,Phase:.status.phase`

5. Create NMState instance:
```yaml
apiVersion: nmstate.io/v1
kind: NMState
metadata:
  name: nmstate
```

6. Optional DNS probe config:
```yaml
spec:
  probeConfiguration:
    dns:
      host: redhat.com
```

7. Wait for readiness: `oc wait --for=condition=Available nmstate/nmstate --timeout=600s`

8. Verify pods: `oc get pod -n openshift-nmstate`

**Uninstall (ordered steps):**
```bash
oc delete --namespace openshift-nmstate subscription kubernetes-nmstate-operator
oc get --namespace openshift-nmstate clusterserviceversion
oc delete --namespace openshift-nmstate clusterserviceversion kubernetes-nmstate-operator.v4.18.0
oc -n openshift-nmstate delete nmstate nmstate
oc delete --all deployments --namespace=openshift-nmstate
# Remove console plugin
INDEX=$(oc get console.operator.openshift.io cluster -o json | jq -r '.spec.plugins | to_entries[] | select(.value == "nmstate-console-plugin") | .key')
oc patch console.operator.openshift.io cluster --type=json -p "[{\"op\": \"remove\", \"path\": \"/spec/plugins/$INDEX\"}]"
# Delete CRDs
oc delete crd nmstates.nmstate.io
oc delete crd nodenetworkconfigurationenactments.nmstate.io
oc delete crd nodenetworkstates.nmstate.io
oc delete crd nodenetworkconfigurationpolicies.nmstate.io
oc delete namespace openshift-nmstate
```

## Relationships

- **Operator Lifecycle Manager (OLM)** — manages installation/uninstall via Subscription and CSV resources
- **Cluster Monitoring Operator (CMO)** — consumes metrics exposed by NMState
- **br-ex bridge** — related to bare-metal IPI/UPI installation and post-install network customization
- **Machine Config** — used to set `br-ex` as interface for bare-metal deployments
- **OperatorHub** — web console discovery and installation path
- **Console Plugin** (`nmstate-console-plugin`) — must be manually removed during uninstall

## Exam-Relevant Points

- The NMState instance **must be named `nmstate`** — it is a cluster-wide singleton
- The Operator installs into the **`openshift-nmstate` namespace**
- **Three CRs to know:** NodeNetworkState (observe), NodeNetworkConfigurationPolicy (configure), NodeNetworkConfigurationEnactment (report)
- The Operator **cannot modify the primary NIC** — only secondary NICs
- Supported platforms: **bare-metal, IBM Power, IBM Z, VMware vSphere, RHOSP** (production); **Azure** (limited — DNS only)
- Uninstalling the Operator via OLM does **not** remove CRDs, CRs, or API Services — these require manual deletion
- The `channel` for the Subscription is **`stable`** and the source is **`redhat-operators`**
- Requires **`cluster-admin`** privileges to install
- DNS health check probe can be configured via `spec.probeConfiguration.dns.host` in the NMState CR

