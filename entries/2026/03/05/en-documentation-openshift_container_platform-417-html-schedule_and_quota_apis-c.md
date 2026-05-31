---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis/clusterresourcequota-quota-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:42

## Overview

ClusterResourceQuota is an OpenShift-specific API resource (`quota.openshift.io/v1`) that extends Kubernetes ResourceQuota to operate at the cluster scope, enforcing resource limits across multiple projects/namespaces. It allows administrators to set aggregate quotas that span projects matched by label or annotation selectors, and can be converted to synthetic ResourceQuota objects for quota evaluation reuse.

## Key Concepts

- **Cluster-scoped quota**: Unlike standard Kubernetes `ResourceQuota` (namespace-scoped), `ClusterResourceQuota` applies resource limits across multiple projects simultaneously
- **Project selection**: Projects are matched via two selector types:
  - **AnnotationSelector**: Match projects by annotation key/value pairs
  - **LabelSelector**: Match projects by labels
- **Selector scale guidance**: Should target active projects "on the scale of dozens" — matched projects contend on object creation through this resource
- **Spec requires two fields**: `quota` (the resource limits) and `selector` (which projects are affected)
- **Status tracks per-namespace usage**: `status.namespaces` slices usage by project for fast deletion reconciliation without recalculating across all projects
- **Status total**: `status.total` shows the aggregate enforced quota and current usage across all matched projects
- **Compatibility level 1**: Stable within a major release for minimum 12 months or 3 minor releases
- **Scope filtering**: Quotas can use `scopes` and `scopeSelector` to filter which objects are tracked (same as upstream Kubernetes ResourceQuota)

## Commands and Syntax

**API Group/Version**: `quota.openshift.io/v1`

**API Endpoints**:
```
# Collection operations
GET/POST/DELETE  /apis/quota.openshift.io/v1/clusterresourcequotas

# Individual resource operations
GET/PUT/PATCH/DELETE  /apis/quota.openshift.io/v1/clusterresourcequotas/{name}

# Status subresource
GET/PUT/PATCH  /apis/quota.openshift.io/v1/clusterresourcequotas/{name}/status

# Watch (deprecated — use 'watch' parameter on list instead)
GET  /apis/quota.openshift.io/v1/watch/clusterresourcequotas
GET  /apis/quota.openshift.io/v1/watch/clusterresourcequotas/{name}
```

**Minimal object structure**:
```yaml
apiVersion: quota.openshift.io/v1
kind: ClusterResourceQuota
metadata:
  name: <name>
spec:
  quota:
    hard:
      <resource>: <limit>
  selector:
    annotations:
      <key>: <value>
    # or
    labels:
      matchLabels:
        <key>: <value>
```

**fieldValidation options** (POST/PUT/PATCH): `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict`

## Relationships

- **Extends Kubernetes ResourceQuota**: Mirrors ResourceQuota but at cluster scope; convertible to synthetic ResourceQuota for evaluation reuse
- **Targets OpenShift Projects**: Uses project selectors (annotations/labels) — tightly coupled to the OpenShift Project concept
- **Related to LimitRange**: While ClusterResourceQuota caps aggregate usage across projects, LimitRange constrains individual pod/container resource requests within a namespace
- **Schedule and Quota API group**: Part of the broader scheduling and quota API category in OpenShift

## Exam-Relevant Points

- ClusterResourceQuota is an **OpenShift-specific** resource (not available in vanilla Kubernetes) — API group is `quota.openshift.io/v1`
- Projects can be selected by **annotations** or **labels** — know both selector types
- The selector should target **dozens of active projects** — performance degrades with too many actively-creating projects
- Both `quota` and `selector` are **required** fields in the spec
- `status.total` shows enforced limits and current usage **across all projects**
- `status.namespaces` provides **per-project breakdown** for efficient reconciliation
- The watch endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `scopeSelector` operators: `In`, `NotIn`, `Exists`, `DoesNotExist`
- For a resource to match, **both** `scopes` AND `scopeSelector` must be satisfied (if both specified)

