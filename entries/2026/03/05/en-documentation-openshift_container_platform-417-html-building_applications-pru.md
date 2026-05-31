---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/pruning-objects
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-pru.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:35

## Overview

This page covers how cluster administrators can prune (delete) old, unused API objects from an OpenShift Container Platform cluster to reclaim resources. Objects accumulate in etcd over time through normal operations. Prunable object types include groups, deployments, builds, and images, each with specific conditions and options controlling what gets removed.

## Key Concepts

- **Pruning** removes outdated API objects (and optionally associated registry data) that are no longer needed, freeing etcd storage and disk space
- All prune commands default to **dry-run mode** — nothing is deleted until `--confirm` is passed
- **Image pruning** has two mutually exclusive strategies: **by age and tag** (default) and **by size limit** (`--prune-over-size-limit`)
- Images are only pruned if they meet the pruning condition **AND** are not actively referenced by running pods, deployments, builds, etc.
- **Automatic image pruning** is managed by the `imagepruners.imageregistry.operator.openshift.io/cluster` Custom Resource, running as a CronJob (default: daily at midnight)
- The `--prune-registry` flag separates etcd metadata pruning from actual registry storage cleanup
- After manual image pruning, you **must redeploy the registry** to clear the blob metadata cache: `oc rollout restart deployment/image-registry -n openshift-image-registry`
- The `--namespace` flag on image pruning only removes image streams, not images (images are cluster-scoped)
- **Hard pruning** is required to remove registry storage for images previously pruned with `--prune-registry=false`

## Commands and Syntax

```bash
# General syntax
oc adm prune <object_type> <options>

# Prune groups (from LDAP sync)
oc adm prune groups --sync-config=ldap-sync-config.yaml --confirm

# Prune deployments (replication controllers from DeploymentConfig)
oc adm prune deployments --orphans --keep-complete=5 --keep-failed=1 \
    --keep-younger-than=60m --confirm

# Prune builds
oc adm prune builds --orphans --keep-complete=5 --keep-failed=1 \
    --keep-younger-than=60m --confirm

# Prune images (by age/tag — default)
oc adm prune images --keep-tag-revisions=3 --keep-younger-than=60m --confirm

# Prune images (by size limit)
oc adm prune images --prune-over-size-limit --confirm

# Prune only etcd metadata, not registry storage
oc adm prune images --keep-tag-revisions=3 --keep-younger-than=60m \
    --confirm --prune-registry=false

# Restart registry after pruning to clear cache
oc rollout restart deployment/image-registry -n openshift-image-registry
```

**Automatic image pruner CR spec fields:**
| Field | Default |
|---|---|
| `schedule` | `0 0 * * *` (daily midnight) |
| `suspend` | `false` |
| `keepTagRevisions` | `3` |
| `keepYoungerThanDuration` | `60m` |
| `successfulJobsHistoryLimit` | `3` |
| `failedJobsHistoryLimit` | `3` |

## Relationships

- **etcd storage** — pruning reduces etcd object count, important for cluster health
- **Image Registry Operator** — automatic pruning behavior depends on registry `managementState` (`Managed` vs `Removed`)
- **BuildConfig** — developers can enable automatic build pruning in their build configurations
- **LDAP sync** — group pruning uses the same sync config as LDAP group sync
- **DeploymentConfig vs Deployment** — deployment pruning targets replication controllers by default; `--replica-sets=true` (Tech Preview) extends to Deployment replica sets
- **LimitRanges** — `--prune-over-size-limit` uses project-level size limits to determine what to prune
- **Hard pruning** — separate procedure needed after `--prune-registry=false` to clean actual registry storage

## Exam-Relevant Points

- The `--confirm` flag is **required** on all prune commands to actually delete — without it, commands only perform a dry run
- Default retention values: `--keep-complete=5`, `--keep-failed=1`, `--keep-younger-than=60m`, `--keep-tag-revisions=3`
- `--prune-over-size-limit` **cannot** be combined with `--keep-tag-revisions` or `--keep-younger-than`
- Image pruning requires `system:image-pruner` cluster role or `cluster-admin`
- Image pruning requires an **exposed registry route**
- After manual image pruning, the **registry must be redeployed** to clear the blob cache
- `--namespace` flag on image pruning does **not** remove images (only image streams) because images are cluster-scoped
- The automatic image pruner operates independently of the Image Registry Operator's `managementState`
- When registry `managementState` is `Removed`, the auto-pruner sets `--prune-registry=false` (metadata only)
- An image managed by OpenShift must have `openshift.io/image.managed` annotation to be eligible for pruning
- The four conditions for age/tag pruning: managed annotation, older than threshold, not a recent tag revision, not referenced by active objects

