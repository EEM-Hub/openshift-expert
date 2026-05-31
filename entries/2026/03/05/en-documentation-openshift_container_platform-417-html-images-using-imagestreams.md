---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/using-imagestreams-with-kube-resources
source: sources/en-documentation-openshift_container_platform-417-html-images-using-imagestreams.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:40

## Overview
This page covers how to use OpenShift image streams with standard Kubernetes resources (not just OpenShift-native resources). By default, Kubernetes resources like Deployments, Jobs, and ReplicaSets cannot resolve image stream references — image lookup must be explicitly enabled either on the image stream itself or on individual resources.

## Key Concepts
- **Image streams** can be used with both OpenShift-native resources (`Build`, `DeploymentConfigs`) and standard Kubernetes resources (`Deployment`, `Job`, `ReplicationController`, `ReplicaSet`)
- **Image stream references** within the same project use a single-segment format: `<name>:<tag>` (e.g., `ruby:2.5`)
- **Image lookup policy** — two approaches to enable resolution:
  - **On the image stream**: sets `spec.lookupPolicy.local: true` — all resources referencing that image stream can resolve it
  - **On a specific resource**: sets the annotation `alpha.image.policy.openshift.io/resolve-names: '*'` on the pod template — only that resource can resolve image stream names
- Image streams must be in the **same project** as the referencing resource
- **Default/privileged projects** (`default`, `kube-public`, `kube-system`, `openshift`, `openshift-infra`, `openshift-node`, and projects with `openshift.io/run-level` label `0` or `1`) do not support image reference resolution

## Commands and Syntax
```bash
# Enable image lookup on an image stream (all resources can use it)
oc set image-lookup mysql

# List image streams with lookup status
oc set image-lookup imagestream --list

# Enable image lookup on a specific Deployment
oc set image-lookup deploy/mysql

# Disable image lookup on a resource
oc set image-lookup deploy/mysql --enabled=false
```

**ImageStream with lookup enabled:**
```yaml
spec:
  lookupPolicy:
    local: true
```

**Deployment with lookup enabled (annotation on pod template):**
```yaml
spec:
  template:
    metadata:
      annotations:
        alpha.image.policy.openshift.io/resolve-names: '*'
```

## Relationships
- **Image Streams** — this is a sub-topic of image stream management
- **Deployments vs DeploymentConfigs** — DeploymentConfigs natively support image streams; standard Deployments need explicit lookup enablement
- **Builds** — builds natively support image stream triggers
- **Pod Security / Admission Plugins** — image reference resolution does not work in highly privileged projects

## Exam-Relevant Points
- Know the two methods to enable image stream resolution for Kubernetes resources: on the image stream (`lookupPolicy.local: true`) vs. on the resource (annotation)
- The `oc set image-lookup` command is the key command — know the syntax for both image streams and specific resources
- Image stream references must use **single-segment** names (`mysql:latest`, not a full registry path) and must be in the **same project**
- The annotation name `alpha.image.policy.openshift.io/resolve-names: '*'` is applied to the **pod template metadata**, not the Deployment metadata
- Highly privileged default projects do **not** support image reference resolution

