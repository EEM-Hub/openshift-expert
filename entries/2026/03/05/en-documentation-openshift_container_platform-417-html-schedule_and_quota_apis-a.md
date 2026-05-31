---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis/appliedclusterresourcequota-quota-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis-a.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:41

## Overview

AppliedClusterResourceQuota is an OpenShift-specific API resource (`quota.openshift.io/v1`) that projects (mirrors) ClusterResourceQuota objects into individual project scopes. It allows project administrators to see which cluster-wide resource quotas apply to their project and view the associated resource usage, without needing cluster-admin privileges.

## Key Concepts

- **AppliedClusterResourceQuota** is a read-only projection of a `ClusterResourceQuota` into a specific project/namespace — it is not created directly by users.
- It enables **project-scoped visibility** of cluster-wide quotas: project admins can discover what quotas constrain their project.
- **Compatibility level 1**: Stable within a major release for at least 12 months or 3 minor releases.
- The **spec.selector** determines which projects a ClusterResourceQuota applies to, using either label selectors, annotation selectors, or both (both must match if both are specified).
- The **status.namespaces** array breaks down usage per project, enabling fast deletion reconciliation without recalculating across all projects.
- The **status.total** field shows the aggregate enforced quota and current usage across all matched projects.

## Commands and Syntax

**API Endpoints (read-only, GET only):**

| Endpoint | Description |
|----------|-------------|
| `GET /apis/quota.openshift.io/v1/appliedclusterresourcequotas` | List all AppliedClusterResourceQuotas cluster-wide |
| `GET /apis/quota.openshift.io/v1/namespaces/{namespace}/appliedclusterresourcequotas` | List AppliedClusterResourceQuotas in a specific namespace |
| `GET /apis/quota.openshift.io/v1/namespaces/{namespace}/appliedclusterresourcequotas/{name}` | Read a specific AppliedClusterResourceQuota by name |

**CLI equivalent:**
```bash
oc get appliedclusterresourcequotas -n <project>
oc describe appliedclusterresourcequota <name> -n <project>
```

## Relationships

- **ClusterResourceQuota**: The parent resource that AppliedClusterResourceQuota mirrors. ClusterResourceQuota is the cluster-scoped object an admin creates; AppliedClusterResourceQuota is the per-project read-only view.
- **ResourceQuota**: Standard Kubernetes per-namespace quota. ClusterResourceQuota extends this concept across multiple projects.
- **Project selectors**: Links to OpenShift Projects via label and annotation selectors, connecting quota enforcement to project/namespace management.
- **ResourceQuotaStatus / ResourceQuotaSpec**: Reuses standard Kubernetes quota spec/status types for defining limits and tracking usage.

## Exam-Relevant Points

- AppliedClusterResourceQuota is **read-only** — only GET operations are available; the actual quota is managed via ClusterResourceQuota.
- Project admins can view applied quotas without cluster-admin access — this is a key **RBAC visibility** feature.
- The selector requires **at least one** of `labels` or `annotations`; if both are present, the project must match **both**.
- Per-namespace usage breakdown in `status.namespaces[]` enables efficient quota tracking without full cluster recalculation.
- API group is `quota.openshift.io/v1` — this is an **OpenShift-specific** API, not upstream Kubernetes.

