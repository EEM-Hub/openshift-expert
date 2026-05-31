---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/imagepruner-imageregistry-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-imagepruner.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:09

## Overview

The ImagePruner is a Kubernetes custom resource (`imageregistry.operator.openshift.io/v1`) that configures automatic pruning of images from the OpenShift internal container image registry. It is managed by the Image Registry Operator and runs as a CronJob to periodically remove old, unused image references from image streams, helping reclaim registry storage.

## Key Concepts

- **ImagePruner** is a cluster-scoped singleton resource that controls the image pruning CronJob
- Compatibility level 1: Stable API within a major release for at least 12 months or 3 minor releases
- The pruner runs as a **CronJob** with a configurable schedule (default: `0 0 * * *` — daily at midnight)
- Preserves a configurable number of **tag revisions** per image stream tag (default: 3)
- Has a configurable **minimum age** before images are candidates for pruning (default: 60 minutes via `keepYoungerThanDuration`)
- `keepYoungerThan` (nanoseconds) is **DEPRECATED** in favor of `keepYoungerThanDuration` (duration string); if both set, the duration field wins
- Can be **suspended** without deletion via `suspend: true`
- Supports **job history retention** for both successful and failed jobs (default: 3 each)
- `ignoreInvalidImageReferences` allows the pruner to skip errors from unparseable image references
- Log levels: `Normal`, `Debug`, `Trace`, `TraceAll` (default: `Normal`)
- Supports full pod scheduling controls: `nodeSelector`, `tolerations`, `affinity`, and `resources`

## Commands and Syntax

```yaml
apiVersion: imageregistry.operator.openshift.io/v1
kind: ImagePruner
metadata:
  name: cluster
spec:
  schedule: "0 0 * * *"              # Cron schedule (default: daily midnight)
  keepTagRevisions: 3                 # Revisions per tag to keep
  keepYoungerThanDuration: "60m"      # Min age before pruning eligibility
  suspend: false                      # Pause pruning without deleting config
  successfulJobsHistoryLimit: 3       # Completed job records to retain
  failedJobsHistoryLimit: 3           # Failed job records to retain
  ignoreInvalidImageReferences: true  # Skip bad image refs
  logLevel: Normal                    # Normal | Debug | Trace | TraceAll
  nodeSelector:
    node-role.kubernetes.io/infra: ""
  tolerations:
    - key: "node-role.kubernetes.io/infra"
      effect: NoSchedule
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
```

## Relationships

- **Image Registry Operator** — manages and reconciles the ImagePruner resource
- **ImageStreams** — the pruner removes old image references from image stream tags based on `keepTagRevisions`
- **Internal Image Registry** — pruning frees storage in the registry backend
- **CronJob** — the operator translates the ImagePruner spec into a Kubernetes CronJob
- **Node scheduling** — supports the same affinity/toleration/nodeSelector model as standard Kubernetes workloads (relevant for infrastructure node placement)

## Exam-Relevant Points

- The **default schedule** is `0 0 * * *` (daily at midnight)
- The **default tag revisions kept** is **3**
- The **default minimum image age** is **60 minutes** (`keepYoungerThanDuration`)
- `keepYoungerThan` is **deprecated** — use `keepYoungerThanDuration` instead
- Setting `suspend: true` stops the pruner without removing its configuration
- The ImagePruner is managed by the **Image Registry Operator**, not created manually as a CronJob
- The resource lives at API group `imageregistry.operator.openshift.io/v1`
- Pruner pods can be scheduled on **infrastructure nodes** using `nodeSelector` and `tolerations`
- `failedJobsHistoryLimit` and `successfulJobsHistoryLimit` both default to **3**

