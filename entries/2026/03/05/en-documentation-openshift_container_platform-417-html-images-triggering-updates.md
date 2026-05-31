---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/triggering-updates-on-imagestream-changes
source: sources/en-documentation-openshift_container_platform-417-html-images-triggering-updates.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:39

## Overview
This page explains how OpenShift Container Platform automatically triggers updates to deployments and builds when image stream tags change. It covers both native OpenShift resources (DeploymentConfigs, BuildConfigs) which have built-in trigger fields, and standard Kubernetes resources (Deployments, StatefulSets, etc.) which require an annotation-based approach to achieve the same behavior.

## Key Concepts
- **Image stream tag triggers** cause automatic rollouts when a referenced image stream tag is updated with a new image version.
- **OpenShift-native resources** (DeploymentConfigs, BuildConfigs) have trigger fields built into their API definitions.
- **Kubernetes resources** lack native trigger fields and instead use the `image.openshift.io/triggers` annotation to opt into image stream change triggers.
- The trigger annotation is a JSON array specifying which ImageStreamTag to watch, which container image field to update, and whether the trigger is paused.
- The `fieldPath` uses a JSON path expression to target a specific container by name or index (e.g., `spec.template.spec.containers[?(@.name=="web")].image`).
- The `paused` field (default `false`) can temporarily disable a trigger without removing it.
- The `namespace` field in the trigger is optional — defaults to the resource's own namespace.

## Commands and Syntax

**Set image trigger on a Deployment via CLI:**
```bash
oc set triggers deploy/example --from-image=example:latest -c web
```
This sets the `image.openshift.io/triggers` annotation automatically.

**Annotation format (for manual configuration):**
```yaml
metadata:
  annotations:
    image.openshift.io/triggers: '[{"from":{"kind":"ImageStreamTag","name":"example:latest","namespace":"myapp"},"fieldPath":"spec.template.spec.containers[?(@.name==\"web\")].image","paused":false}]'
```

**Supported Kubernetes resources for this annotation:**
- CronJobs, Deployments, StatefulSets, DaemonSets, Jobs, ReplicationControllers, Pods

## Relationships
- **Image Streams / Image Stream Tags** — triggers watch these for changes; understanding image streams is prerequisite.
- **DeploymentConfigs vs Deployments** — DeploymentConfigs have native trigger support; Deployments require the annotation approach.
- **BuildConfigs** — also support native image change triggers (covered separately).
- **`oc set triggers`** — the CLI command that abstracts annotation management for both OpenShift and Kubernetes resources.

## Exam-Relevant Points
- Know that Kubernetes-native resources (Deployments, StatefulSets) use the `image.openshift.io/triggers` **annotation** — not a spec field — to trigger on image stream changes.
- The `oc set triggers` command is the recommended way to configure image triggers on Deployments: `oc set triggers deploy/<name> --from-image=<stream>:<tag> -c <container>`.
- The trigger `from.kind` must be `ImageStreamTag` — no other kinds are supported.
- The `fieldPath` must precisely match a container by name or index — it cannot use wildcards.
- Setting `paused: true` disables the trigger without removing the annotation.
- Unless the Deployment is paused, updating the pod template via trigger automatically causes a new rollout.

