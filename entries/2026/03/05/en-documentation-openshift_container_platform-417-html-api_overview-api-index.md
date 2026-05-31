---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/api_overview/api-index
source: sources/en-documentation-openshift_container_platform-417-html-api_overview-api-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:19

## Overview

This page provides the complete API index for OpenShift Container Platform 4.17, listing every API resource available in the platform alongside its API group. It serves as a reference catalog mapping resource kinds to their fully qualified API group versions, covering both upstream Kubernetes APIs and OpenShift-specific extensions.

## Key Concepts

- **API Groups** organize related resources under a common path (e.g., `apps/v1`, `config.openshift.io/v1`)
- **Core APIs** (API group `v1`) include fundamental resources: Pod, Service, ConfigMap, Secret, Namespace, Node, PersistentVolume, PersistentVolumeClaim, Endpoints, Event, LimitRange, ResourceQuota, ServiceAccount
- **OpenShift-specific API groups** extend Kubernetes with platform capabilities:
  - `config.openshift.io/v1` — cluster-wide configuration (OAuth, Image, Network, Ingress, Infrastructure, Proxy, Scheduler, DNS, FeatureGate, ClusterVersion, ClusterOperator, APIServer, etc.)
  - `operator.openshift.io/v1` — operator management resources
  - `build.openshift.io/v1` — Build, BuildConfig, BuildLog, BuildRequest
  - `route.openshift.io/v1` — Route (OpenShift's ingress mechanism)
  - `image.openshift.io/v1` — ImageStream and related resources
  - `apps.openshift.io/v1` — DeploymentConfig (legacy)
  - `security.openshift.io/v1` — SecurityContextConstraints (SCC)
  - `project.openshift.io/v1` — Project, ProjectRequest
  - `quota.openshift.io/v1` — ClusterResourceQuota
  - `oauth.openshift.io/v1` — OAuth tokens and clients
  - `user.openshift.io/v1` — User, Group, Identity
  - `template.openshift.io/v1` — Template, TemplateInstance
- **Some resources exist in multiple API groups** (e.g., ClusterRole exists in both `authorization.openshift.io/v1` and `rbac.authorization.k8s.io/v1`; DNS in both `config.openshift.io/v1` and `operator.openshift.io/v1`)
- **OLM (Operator Lifecycle Manager) APIs** under `operators.coreos.com` — CatalogSource, ClusterServiceVersion, Subscription, InstallPlan, OperatorGroup, OperatorCondition, OLMConfig
- **Monitoring APIs** — Prometheus, Alertmanager, PrometheusRule, ServiceMonitor, PodMonitor (under `monitoring.coreos.com/v1`); AlertingRule, AlertRelabelConfig (under `monitoring.openshift.io/v1`)
- **Machine management APIs** under `machine.openshift.io` — Machine, MachineSet, MachineHealthCheck, ControlPlaneMachineSet
- **Machine configuration APIs** under `machineconfiguration.openshift.io/v1` — MachineConfig, MachineConfigPool, KubeletConfig, ContainerRuntimeConfig
- **OVN networking APIs** under `k8s.ovn.org/v1` — EgressFirewall, EgressIP, EgressQoS, EgressService
- **Bare metal APIs** under `metal3.io/v1alpha1` — BareMetalHost, FirmwareSchema, Provisioning, etc.
- **Storage APIs** — CSIDriver, CSINode, StorageClass, VolumeSnapshot, VolumeSnapshotClass, VolumeSnapshotContent

## Commands and Syntax

No commands on this page — it is a pure reference index. To interact with these APIs:

```bash
# List all API resources on a cluster
oc api-resources

# Get resources from a specific API group
oc get clusterversion          # config.openshift.io/v1
oc get machineconfig           # machineconfiguration.openshift.io/v1
oc get route -n <namespace>    # route.openshift.io/v1

# Explain a resource's schema
oc explain route.spec
```

## Relationships

- **config.openshift.io/v1** resources define cluster-wide settings consumed by operators tracked via **ClusterOperator**
- **operator.openshift.io/v1** resources configure individual operators that reconcile the config.openshift.io resources
- **OLM resources** (CatalogSource → Subscription → InstallPlan → ClusterServiceVersion) form the operator installation lifecycle
- **Machine API** chain: MachineSet → Machine → Node; MachineConfigPool → MachineConfig applies OS-level configuration
- **RBAC** resources (Role, ClusterRole, RoleBinding, ClusterRoleBinding) in `rbac.authorization.k8s.io/v1` mirror OpenShift's `authorization.openshift.io/v1` equivalents
- **Networking** spans multiple groups: NetworkPolicy (k8s), EgressFirewall/EgressIP (OVN), Route (OpenShift), Ingress (k8s), IngressController (operator)

## Exam-Relevant Points

- Know which API group a resource belongs to — especially `config.openshift.io/v1` vs `operator.openshift.io/v1`
- **SecurityContextConstraints** is under `security.openshift.io/v1` (OpenShift-specific, not standard Kubernetes)
- **Route** is `route.openshift.io/v1` — OpenShift's native ingress, distinct from Kubernetes Ingress (`networking.k8s.io/v1`)
- **DeploymentConfig** (`apps.openshift.io/v1`) is OpenShift-specific and legacy; **Deployment** (`apps/v1`) is the standard Kubernetes resource
- **ClusterVersion** (`config.openshift.io/v1`) tracks the cluster's current and desired version — key for upgrades
- **ClusterOperator** (`config.openshift.io/v1`) reports operator status — essential for troubleshooting
- Core v1 resources (Pod, Service, ConfigMap, Secret, Namespace, Node, PV, PVC) have no API group prefix
- **ImageStream** (`image.openshift.io/v1`) is OpenShift-specific for image management
- **MachineConfigPool** and **MachineConfig** are under `machineconfiguration.openshift.io/v1` — critical for node configuration
- **Project** vs **Namespace**: Project (`project.openshift.io/v1`) wraps Namespace (`v1`) with additional policy

