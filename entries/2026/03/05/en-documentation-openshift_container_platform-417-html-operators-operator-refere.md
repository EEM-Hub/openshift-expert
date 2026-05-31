---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operators/operator-reference
source: sources/en-documentation-openshift_container_platform-417-html-operators-operator-refere.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:22

## Overview

This page provides a comprehensive reference of all **cluster Operators** shipped by Red Hat as part of OpenShift Container Platform 4.17. Cluster Operators are installed by default (unless noted as optional capabilities), managed by the Cluster Version Operator (CVO), and are distinct from OLM-managed add-on Operators. Each entry covers the Operator's purpose, project repository, CRDs, and configuration.

## Key Concepts

- **Cluster Operators** are the architectural foundation of OCP, each managing a specific area of cluster functionality (networking, storage, authentication, etc.)
- **Cluster Version Operator (CVO)** manages the lifecycle of all cluster Operators — it is the "Operator of Operators"
- Cluster Operators are **NOT managed by OLM/OperatorHub** — OLM handles optional add-on Operators only
- **Optional cluster capabilities** can be disabled at install time: Baremetal, CSI Snapshot Controller, Cluster Samples, Cluster Storage, Console, Insights, and others
- Viewable in the web console at **Administration → Cluster Settings**

### Individual Operator Summaries

| Operator | Key Function |
|----------|-------------|
| **Cluster Baremetal (CBO)** | Deploys metal3 (BMO + Ironic) on control plane nodes for bare-metal provisioning. Optional capability. |
| **Cloud Credential (CCO)** | Manages cloud provider credentials via `CredentialsRequest` CRs. Configurable via `credentialsMode` in `install-config.yaml`. |
| **Cluster Authentication** | Installs/maintains the `Authentication` CR. |
| **Cluster Autoscaler** | Manages cluster autoscaling via `ClusterAutoscaler` (singleton, must be named `default`) and `MachineAutoscaler` (targets `MachineSets`). |
| **Cloud Controller Manager** | Manages cloud controller managers. GA for AWS, GCP, IBM Cloud, Azure, Nutanix, RHOSP, vSphere. Tech Preview for IBM Power Virtual Server. |
| **Cluster CAPI** | Maintains Cluster API resources. Tech Preview for AWS, GCP, RHOSP, vSphere. |
| **Cluster Config** | Creates CRDs for `config.openshift.io`, renders initial CRs, handles migrations. |
| **CSI Snapshot Controller** | Manages `VolumeSnapshot` lifecycle. Optional capability. |
| **Cluster Image Registry** | Manages singleton image registry instance, auto-detects cloud storage. Runs in `openshift-image-registry` namespace. |
| **Cluster Machine Approver** | Auto-approves CSRs for new worker nodes. Bootstrap node approves control plane CSRs. |
| **Cluster Monitoring (CMO)** | Manages Prometheus-based monitoring stack. CRDs: `alertmanagers`, `prometheuses`, `prometheusrules`, `servicemonitors`. |
| **Cluster Network** | Installs and upgrades networking components. |
| **Cluster Samples** | Manages sample ImageStreams and Templates in `openshift` namespace. Optional capability. Uses `registry.redhat.io`. |
| **Cluster Storage** | Sets cluster-wide storage defaults, ensures default StorageClass exists, installs CSI drivers. Optional capability. |
| **Cluster Version (CVO)** | Manages lifecycle of all other cluster Operators. Checks OpenShift Update Service for valid update paths. |
| **Console** | Installs/maintains the web console. Optional capability (cluster still supported without it). |
| **Control Plane Machine Set** | Automates control plane machine management. Available for AWS, GCP, Azure, Nutanix, vSphere. |
| **DNS** | Deploys CoreDNS as a DaemonSet on all nodes. Default domain: `cluster.local`. |
| **etcd** | Automates etcd scaling, monitoring, metrics, and disaster recovery. |
| **Ingress** | Configures/manages the OCP router. Determines IPv4/IPv6/dual-stack mode from `clusterNetwork[].cidr`. |
| **Insights** | Gathers config data and sends to Red Hat for proactive recommendations via console.redhat.com. Optional capability. Complements Telemetry. |
| **Kubernetes API Server** | Manages/updates the kube-apiserver. Based on `library-go` framework. |

## Commands and Syntax

```bash
# View cluster Operators
oc get clusteroperators

# View specific Operator status
oc get clusteroperator authentication -o yaml

# Edit monitoring config
oc -n openshift-monitoring edit cm cluster-monitoring-config

# Edit etcd config
oc edit etcd cluster

# Edit kube-apiserver config
oc edit kubeapiserver

# View Ingress Operator config
oc get clusteringresses.ingress.openshift.io -n openshift-ingress-operator default -o yaml

# View Ingress deployments
oc get deployment -n openshift-ingress

# Check cluster network mode (IPv4/v6/dual)
oc get network/cluster -o jsonpath='{.status.clusterNetwork[*]}'
```

## Relationships

- **CVO → all Cluster Operators**: CVO manages the lifecycle of every cluster Operator
- **CCO → cloud providers**: Provides credentials to other Operators that need cloud access
- **Cluster Storage → CSI drivers**: Installs CSI drivers; related to CSI Snapshot Controller Operator
- **Ingress Operator → Cluster Network**: Uses `clusterNetwork` status to determine IP mode
- **Insights Operator → Telemetry**: Complements OCP Telemetry for remote health monitoring
- **Cluster Samples → Image Registry**: Uses the registry for image stream imports from `registry.redhat.io`
- **Cluster Machine Approver → Machine API**: Auto-approves CSRs generated by new worker nodes joining via MachineSets
- **Control Plane Machine Set Operator → Machine API**: Automates control plane machine resources
- **Cluster CAPI Operator → Cluster API**: Manages upstream Cluster API project resources within OCP

## Exam-Relevant Points

- **Cluster Operators ≠ OLM Operators**: Cluster Operators are managed by CVO; add-on Operators are managed by OLM. Know the distinction.
- **Optional capabilities** that can be disabled at install: Baremetal, CSI Snapshot Controller, Samples, Storage, Console, Insights
- **ClusterAutoscaler** is a singleton — only responds to the resource named `default`; **MachineAutoscaler** targets `MachineSets` (not individual machines)
- **DNS Operator** runs CoreDNS as a **DaemonSet** (runs on all nodes), default domain `cluster.local`
- **Cluster Monitoring** config is edited via `cluster-monitoring-config` ConfigMap in `openshift-monitoring` namespace
- **Ingress Operator** runs in `openshift-ingress-operator` namespace; router runs in `openshift-ingress` namespace
- **Cluster Machine Approver** auto-approves **worker** CSRs; **bootstrap node** approves control plane CSRs
- **Cluster Samples Operator** manages image streams/templates in the `openshift` namespace; modifications are allowed but may be overwritten on upgrade
- **Cloud Credential Operator** mode is set via `credentialsMode` in `install-config.yaml`
- The **Console Operator** can be disabled without affecting cluster supportability or upgradeability
- **etcd Operator** CRD is cluster-scoped (not namespaced); configuration via `oc edit etcd cluster`
- **Cluster Image Registry** auto-detects storage based on cloud provider; creates incomplete resource if info is missing

