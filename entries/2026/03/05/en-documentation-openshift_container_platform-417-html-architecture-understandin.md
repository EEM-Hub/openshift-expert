---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/architecture/understanding-development
source: sources/en-documentation-openshift_container_platform-417-html-architecture-understandin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:23

## Overview
This page covers the fundamentals of developing containerized applications for OpenShift Container Platform, progressing from building simple containers through creating Kubernetes manifests to developing Operators. It explains the tools, base images, registries, workload types, and supporting components available in the OCP ecosystem.

## Key Concepts
- **Container development lifecycle**: Build image → push to registry → create K8s manifest → store in Git → optionally create an Operator
- **Container build tools**: `buildah`, `podman`, and `skopeo` are daemonless, rootless tools preferred over Docker; they produce industry-standard OCI images
- **CRI-O** is the container engine running on every worker and control plane node in OCP clusters (not supported standalone outside OCP)
- **Red Hat Universal Base Images (UBI)**: Freely redistributable base images (standard, init, minimal variants) based on RHEL — no Red Hat subscription required to share
- **Source-to-Image (S2I)**: Special runtime base images that let you insert code into a ready-to-run environment (Node.js, Perl, Python, etc.)
- **Pods** are the basic deployable unit in Kubernetes (not containers); pods can contain multiple containers sharing network, storage, and IPC
- **Services** group pods together, provide stable IP addresses, and enable load balancing; they persist until explicitly deleted
- **Red Hat Registry**: `registry.redhat.io` (authenticated, current) and `registry.access.redhat.com` (unauthenticated, deprecated)
- **Quay.io**: Red Hat-owned public registry; stores OCP components, container images, Helm charts, and Operators
- **Red Hat Quay**: Private registry option with geo-replication, Git build triggers, and Clair image scanning
- **OCP includes a built-in private container registry** installed with the cluster
- **OperatorHub**: Marketplace for Operators from Red Hat, certified partners, and community — available in every OCP 4.x cluster
- **Templates**: One-off application definitions with parameterized resource lists; shared templates often placed in the `openshift` namespace (accessible from all namespaces)

## Commands and Syntax
```bash
# Build a container image using buildah
buildah build-using-dockerfile .

# Build using docker
docker build .

# Push image to registry
podman push quay.io/myrepo/myapp:latest
docker push quay.io/myrepo/myapp:latest

# Pull and run
podman run <image_name>
docker run <image_name>

# Apply a Kubernetes manifest
oc apply -f <manifest.yaml>
```

## Relationships
- **Workload types map to application needs**:
  - Run-to-completion → `Job` / `CronJob`
  - Long-running → `Deployment` / `DeploymentConfig`
  - High availability → `Deployment` with `ReplicaSet`
  - Every-node → `DaemonSet`
  - Identity/numbering requirements → `StatefulSet`
  - Lifecycle management → `Operator` (with OLM)
- **Networking**: `NetworkPolicy` for fine-grained control; `Ingress` for external-to-internal routing
- **Storage**: `Volumes` and `PersistentVolumes` for on-disk storage needs
- **CI/CD and GitOps**: Manifests stored in Git; CI pipelines build images and push to registries
- **Operator Lifecycle Manager (OLM)**: Manages Operator installation and updates; cluster admins expose Operators to selected namespaces

## Exam-Relevant Points
- **Docker as container runtime is deprecated** in Kubernetes 1.20 (but Docker-built images still work with all runtimes including CRI-O)
- **CRI-O** runs on every node in OCP — it is the container runtime, not Docker
- **UBI images are freely redistributable** without a Red Hat subscription
- **S2I images** are accessible from the Developer perspective → +Add → Developer Catalog
- **`registry.redhat.io`** requires authentication; `registry.access.redhat.com` is deprecated
- **Pods** (not containers) are the basic unit of deployment, scaling, and management in Kubernetes
- **Services** provide stable networking; resolved by name within the cluster
- **StatefulSets** are for apps needing stable identity/numbering and independent storage (databases, zookeeper)
- **DaemonSets** ensure a pod runs on every node (or a subset via node labels) — used for DNS, monitoring
- **Templates** go in the `openshift` namespace for cluster-wide availability
- **OperatorHub** is available in every OCP 4.x cluster
- **`oc apply`** is the command to deploy Kubernetes manifests
- Operators encode operational knowledge (backups, upgrades, scaling) and automate maintenance tasks

