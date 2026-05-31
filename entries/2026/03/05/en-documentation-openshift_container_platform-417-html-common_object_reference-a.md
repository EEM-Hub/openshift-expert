---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/common_object_reference/api-object-reference
source: sources/en-documentation-openshift_container_platform-417-html-common_object_reference-a.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:44

## Overview
This page is an API reference for OpenShift Container Platform 4.17 that catalogs the schema definitions for common "List" objects — the collection types returned when querying multiple resources via the Kubernetes API. It covers List schemas across monitoring (Prometheus Operator), OLM (Operator Lifecycle Manager), OpenShift-native resources (Builds, DeploymentConfigs, Routes, Images, OAuth, etc.), and core Kubernetes resources.

## Key Concepts
- **All List objects share a uniform structure**: `apiVersion`, `kind`, `items` (array of the resource type), and `metadata` (ListMeta). The `items` field is always required.
- **API groups represented**:
  - `com.coreos.monitoring.v1` / `v1beta1` — Prometheus Operator CRDs (Alertmanager, PodMonitor, Probe, Prometheus, PrometheusRule, ServiceMonitor, ThanosRuler, AlertmanagerConfig)
  - `com.coreos.operators.v1` / `v1alpha1` / `v2` — OLM resources (OLMConfig, OperatorGroup, Operator, CatalogSource, ClusterServiceVersion, InstallPlan, Subscription, OperatorCondition)
  - `com.github.openshift.api.*` — OpenShift-native resources across many domains (apps, authorization, build, config, image, network, oauth, operator, project, quota, route, security, template, user)
  - `io.k8s.*` — Core Kubernetes resources (Pod, Service, Node, Namespace, ConfigMap, Secret, PV, PVC, Deployment, StatefulSet, DaemonSet, Job, CronJob, Ingress, NetworkPolicy, RBAC, storage classes, etc.)
- **Compatibility levels**: OpenShift-native objects are marked as "Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer)." Some are level 4 (no compatibility guarantees).
- **ListMeta** is the standard metadata type for all list responses, containing `continue`, `remainingItemCount`, `resourceVersion`, and `selfLink` fields.

## Commands and Syntax
No CLI commands are shown — this is purely a schema reference. The standard pattern for any List object is:

```yaml
apiVersion: <group/version>
kind: <ResourceName>List
metadata:
  # ListMeta fields
items:
  - # array of individual resource objects
```

## Relationships
- **Monitoring stack**: Alertmanager, Prometheus, PrometheusRule, ServiceMonitor, PodMonitor, Probe, ThanosRuler — all part of the cluster monitoring operator
- **OLM pipeline**: CatalogSource -> Subscription -> InstallPlan -> ClusterServiceVersion -> OperatorGroup — the operator installation lifecycle
- **Build pipeline**: BuildConfig -> Build (OpenShift-specific CI/CD)
- **Image pipeline**: ImageStream -> ImageStreamTag -> Image (OpenShift image management)
- **Authorization**: ClusterRole/Role -> ClusterRoleBinding/RoleBinding (both OpenShift-native and Kubernetes RBAC variants exist)
- **Networking**: Route (OpenShift) vs Ingress (Kubernetes), plus NetworkPolicy, EgressNetworkPolicy
- **Security**: SecurityContextConstraints (OpenShift-specific), PodSecurityPolicy (deprecated Kubernetes)
- **Config operators**: APIServer, Authentication, DNS, Infrastructure, Ingress, Network, OAuth, Proxy, Scheduler — cluster-level configuration CRDs

## Exam-Relevant Points
- Every Kubernetes/OpenShift List response has the same four fields: `apiVersion`, `kind`, `items` (required), `metadata`
- OpenShift has its **own authorization API** (`com.github.openshift.api.authorization.v1`) alongside Kubernetes RBAC (`io.k8s.api.rbac.v1`) — both Role, ClusterRole, RoleBinding, ClusterRoleBinding exist in both API groups
- **DeploymentConfig** is an OpenShift-specific resource (distinct from Kubernetes Deployment)
- **Route** is OpenShift-specific; **Ingress** is the Kubernetes-native equivalent
- **SecurityContextConstraints (SCCs)** are OpenShift-specific security controls (no direct Kubernetes equivalent — PSPs are deprecated)
- OLM resources (CatalogSource, Subscription, InstallPlan, CSV, OperatorGroup) are essential for operator management
- **ImageStream** and **BuildConfig** are OpenShift-native concepts with no direct Kubernetes equivalents
- OpenShift cluster config resources (APIServer, Infrastructure, Network, OAuth, Proxy, Scheduler, etc.) are managed via the `config.openshift.io/v1` API group
- Core Kubernetes workload types: Deployment, StatefulSet, DaemonSet, Job, CronJob, ReplicaSet
- Storage: PersistentVolume (cluster-scoped), PersistentVolumeClaim (namespace-scoped), StorageClass, VolumeAttachment, CSI resources

