---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/service_mesh/service-mesh-2-x
source: sources/en-documentation-openshift_container_platform-417-html-service_mesh-service-mesh.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:52



## Overview

This page covers Red Hat OpenShift Service Mesh 2.x, which is based on the Istio project and provides a centralized control plane for managing microservice communication. It includes an introduction to Service Mesh concepts, core features, detailed release notes for versions 2.4.x through 2.6.x, architecture differences from upstream Istio, installation prerequisites, and member roll/control plane configuration.

## Key Concepts

- **Service Mesh** adds a transparent layer on existing distributed applications without requiring application code changes — it intercepts traffic between services
- Based on the open source **Istio** project, with additional components: **Envoy Proxy** (sidecar proxy), **Kiali** (observability console), **Jaeger/Tempo** (distributed tracing)
- Four core capabilities: **Traffic Management**, **Service Identity and Security**, **Policy Enforcement**, **Telemetry**
- The central custom resource is the **`ServiceMeshControlPlane` (SMCP)** — it specifies the version of Service Mesh to deploy
- **`ServiceMeshMemberRoll` (SMMR)** — lists the projects/namespaces belonging to a mesh; only one SMMR per control plane, must be named `default`
- **`ServiceMeshMember`** — allows project owners to add their namespace to a mesh without cluster-admin editing the SMMR
- **Multi-tenant by default** — differs from upstream Istio's single-tenant cluster-wide model; scope is limited to namespaces in the SMMR
- **Operator manages multiple SMCP versions** — a single operator can deploy different versions of the control plane (2.4, 2.5, 2.6)
- Red Hat OpenShift Service Mesh 3.x is now generally available (based on Istio Sail) — separate from 2.x
- Service Mesh 2.x is supported on **OpenShift Container Platform 4.14 and later**

## Commands and Syntax

No CLI commands are detailed on this page — it is primarily an overview and release notes page. Key resources referenced:

```yaml
# ServiceMeshControlPlane (SMCP) — deployed in control plane namespace
apiVersion: maistra.io/v2
kind: ServiceMeshControlPlane
metadata:
  name: basic
  namespace: istio-system

# ServiceMeshMemberRoll — must be named "default", same namespace as SMCP
apiVersion: maistra.io/v1
kind: ServiceMeshMemberRoll
metadata:
  name: default
  namespace: istio-system
spec:
  members:
    - my-project

# ServiceMeshMember — created in the application namespace
apiVersion: maistra.io/v1
kind: ServiceMeshMember
metadata:
  name: default
  namespace: my-application
spec:
  controlPlaneRef:
    namespace: istio-system
    name: basic
```

## Relationships

- **Operators required**: Red Hat OpenShift Service Mesh Operator, Kiali Operator (provided by Red Hat), and a tracing platform (Jaeger or Tempo)
- **Istio/Envoy**: Service Mesh 2.6.x uses Istio 1.20.8 / Envoy 1.28.x; 2.5.x uses Istio 1.18.7 / Envoy 1.26.8; 2.4.x uses Istio 1.16.7 / Envoy 1.24.12
- **cert-manager Operator** integration is supported (including IBM Power/Z)
- **CNI plugin (Istio-CNI)** is used for network configuration — must be aware of temporary file cleanup issues (OSSM-8608)
- **Kiali** version is automatically matched to the Service Mesh version by the operator
- Connects to **OpenShift networking** (Routes, NetworkPolicy) and **OpenShift monitoring** (Prometheus, Grafana)
- Service Mesh 3.x is the successor, based on **Istio Sail** rather than Maistra

## Exam-Relevant Points

- Service Mesh is **multi-tenant by default** — this is a key difference from upstream Istio (which is cluster-wide/single-tenant)
- The **`ServiceMeshMemberRoll`** must be named **`default`** and must reside in the same namespace as the SMCP
- **`ServiceMeshMember`** lets project admins join a mesh without needing cluster-admin to edit the SMMR
- The SMCP version determines which Istio/Envoy/Kiali versions are deployed — know the mapping (2.6→Istio 1.20, 2.5→Istio 1.18, 2.4→Istio 1.16)
- The Kiali Operator can be used with **all supported versions** of Service Mesh — compatibility is automatic
- Service Mesh 2.x requires **OCP 4.14 or later**
- Core features to remember: traffic management, service identity/security, policy enforcement, telemetry
- Service Mesh does **not require application code changes** — it works transparently via sidecar proxies
- MultiTenant vs ClusterWide mode affects Kiali's `cluster_wide_access` setting
- Red Hat OpenShift Service Mesh 3.x is now GA and is a separate product line

