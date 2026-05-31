---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/workloads-apis
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-workloads-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:33

## Overview
This page provides a reference catalog of all Workloads API resources available in OpenShift Container Platform 4.17. It covers both standard Kubernetes workload objects (Pod, Deployment, StatefulSet, etc.) and OpenShift-specific extensions (BuildConfig, DeploymentConfig) under the `build.openshift.io/v1` and `apps.openshift.io/v1` API groups.

## Key Concepts

- **BuildConfig** (`build.openshift.io/v1`) — Defines a build process for container images. Three build types: Dockerfile-based, Source-to-Image (S2I), and custom builds. Builds are numbered and reference their parent config. Can be triggered by webhooks, base image changes, or manual requests.
- **Build** (`build.openshift.io/v1`) — Encapsulates inputs for producing a deployable image, tracks execution status, and references the Pod that ran the build.
- **DeploymentConfig** (`apps.openshift.io/v1`) — OpenShift-specific deployment resource analogous to a single microservice. Supports full restart, rolling updates, custom strategies, and pre/post hooks. **Deprecated** — use Kubernetes `Deployment` instead.
- **DeploymentConfig** is triggered by configuration changes or ImageStream tag changes; triggers can be disabled for manual control. Each deployment is represented as a ReplicationController.
- **Deployment** (`apps/v1`) — Standard Kubernetes declarative update mechanism for Pods and ReplicaSets.
- **DaemonSet** (`apps/v1`) — Runs a Pod on every (or selected) node.
- **StatefulSet** (`apps/v1`) — Pods with stable network identities (DNS/hostname) and stable storage (PersistentVolumeClaims). A given network identity always maps to the same storage identity.
- **ReplicaSet** (`apps/v1`) — Ensures a specified number of Pod replicas are running.
- **ReplicationController** (`v1`) — Older replica management (largely replaced by ReplicaSet).
- **Job** (`batch/v1`) — Runs a task to completion.
- **CronJob** (`batch/v1`) — Scheduled recurring Jobs.
- **Pod** (`v1`) — The smallest deployable unit; a collection of containers scheduled onto a host.
- **Compatibility level 1** — All OpenShift-specific resources here are stable within a major release for minimum 12 months or 3 minor releases.

## Commands and Syntax

No CLI commands on this page — it is a pure API reference index. Relevant API groups:

| Resource | API Group | Version |
|----------|-----------|---------|
| BuildConfig, Build, BuildLog, BuildRequest | `build.openshift.io` | v1 |
| DeploymentConfig, DeploymentConfigRollback, DeploymentLog, DeploymentRequest | `apps.openshift.io` | v1 |
| Deployment, DaemonSet, ReplicaSet, StatefulSet | `apps` | v1 |
| Job, CronJob | `batch` | v1 |
| Pod, ReplicationController | core | v1 |

## Relationships

- **BuildConfig → Build → Pod**: A BuildConfig creates Builds, each Build runs in a Pod, output images are pushed to a registry.
- **DeploymentConfig → ReplicationController → Pod**: Each DC deployment creates a ReplicationController (contrast with Deployment → ReplicaSet → Pod).
- **DeploymentConfig vs Deployment**: DC is OpenShift-specific and deprecated; Deployment is the Kubernetes-native replacement.
- **ImageStreams** trigger DeploymentConfigs and BuildConfigs (cross-reference to Image APIs).
- **StatefulSet** relates to PersistentVolumeClaims (Storage APIs) and Services (Network APIs) for stable identity.

## Exam-Relevant Points

- **Three build strategies**: Dockerfile, Source-to-Image (S2I), and Custom — know when to use each.
- **DeploymentConfig is deprecated** in favor of Kubernetes Deployments. This is a common exam distinction.
- **DeploymentConfig uses ReplicationControllers**; Deployment uses ReplicaSets — know the difference.
- **Build triggers**: webhook, base image change, manual — understand all three.
- **BuildConfig outputs** are pushed to a container image registry; builds without output can be used for testing/verification.
- **StatefulSet guarantees**: stable network identity (DNS + hostname) and stable storage identity, with a 1:1 mapping between them.
- **API group awareness**: `build.openshift.io/v1` and `apps.openshift.io/v1` are OpenShift-specific; `apps/v1` and `batch/v1` are standard Kubernetes.

