---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/service_mesh
source: sources/en-documentation-openshift_container_platform-417-html-service_mesh.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:53

## Overview
This is the landing page for the OpenShift Service Mesh documentation in OpenShift Container Platform 4.17. It serves as the entry point for Service Mesh installation, usage, and release notes. The page itself contains minimal content — it is a navigation hub linking to sub-topics covering the full Service Mesh lifecycle.

## Key Concepts
- **OpenShift Service Mesh** is Red Hat's supported distribution of Istio, providing a uniform way to connect, manage, and observe microservices-based applications.
- Service Mesh adds a **sidecar proxy** (Envoy) to each pod, intercepting all network communication between services.
- Core capabilities: **traffic management**, **service identity/security (mTLS)**, **observability** (metrics, tracing, logging), and **policy enforcement**.
- OpenShift Service Mesh integrates with **Kiali** (visualization), **Jaeger** (distributed tracing), and **Prometheus/Grafana** (metrics).
- Deployed and managed via the **Red Hat OpenShift Service Mesh Operator** (and dependent operators: Kiali, Jaeger/OpenTelemetry, Elasticsearch).

## Commands and Syntax
No specific commands appear on this landing page. Related operations typically include:
- Installing the Service Mesh Operator via OperatorHub or CLI
- Creating a `ServiceMeshControlPlane` (SMCP) custom resource
- Creating a `ServiceMeshMemberRoll` (SMMR) to enroll namespaces
- Using `oc get smcp -n istio-system` to check control plane status

## Relationships
- **Operators**: Depends on multiple operators (Kiali, Jaeger/Tempo, Service Mesh)
- **Networking**: Interacts with OpenShift networking, Routes, and Ingress Gateways
- **Security**: mTLS, RBAC policies, and integration with OpenShift OAuth
- **Observability**: Connects to the monitoring and logging stacks
- **Multitenancy**: Service Mesh supports a multi-tenant model via SMMR (unlike upstream Istio's single-tenant default)

## Exam-Relevant Points
- OpenShift Service Mesh is based on **Istio** but uses a **multi-tenant** architecture by default — namespaces must be explicitly added to the mesh via `ServiceMeshMemberRoll`.
- The control plane is typically installed in the **`istio-system`** namespace.
- Three custom resources to know: **ServiceMeshControlPlane** (SMCP), **ServiceMeshMemberRoll** (SMMR), and **ServiceMeshMember** (SMM).
- Service Mesh requires **multiple operators** to be installed: the Service Mesh Operator itself plus Kiali and a tracing operator.
- Automatic sidecar injection is controlled by **annotations** on deployments or namespace labels, not enabled cluster-wide.

