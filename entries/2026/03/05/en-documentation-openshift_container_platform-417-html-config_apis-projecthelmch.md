---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/projecthelmchartrepository-helm-openshift-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-projecthelmch.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:54



## Overview
The `ProjectHelmChartRepository` is a namespace-scoped custom resource in OpenShift (API group `helm.openshift.io/v1beta1`) that configures a proxied Helm chart repository for use within a specific project/namespace. Unlike the cluster-scoped `HelmChartRepository`, this resource allows individual project owners to add Helm chart repositories scoped to their namespace. It has Compatibility Level 2 (stable within a major release for 9 months or 3 minor releases).

## Key Concepts
- **Namespace-scoped**: Unlike `HelmChartRepository` (cluster-wide), `ProjectHelmChartRepository` is limited to the namespace where it is created
- **API group**: `helm.openshift.io/v1beta1` — note the `v1beta1` maturity level
- **Required field**: `spec` is the only required top-level field
- **`spec.connectionConfig`**: Holds connection details to the chart repository including URL and auth
- **`spec.disabled`**: Boolean flag to disable the repo within the namespace without deleting it
- **`spec.name` / `spec.description`**: Optional human-readable fields for UI display
- **Authentication options**:
  - `basicAuthConfig`: References a Secret with `username` and `password` keys
  - `tlsClientConfig`: References a Secret with `tls.crt` and `tls.key` keys
  - `ca`: References a ConfigMap with `ca-bundle.crt` key for custom CA trust
- **Secret/ConfigMap namespace constraint**: All referenced Secrets and ConfigMaps must reside in the **same namespace** as the `ProjectHelmChartRepository`
- **Status conditions**: Standard Kubernetes conditions with `lastTransitionTime`, `message`, `reason`, `status`, `type`

## Commands and Syntax
```yaml
apiVersion: helm.openshift.io/v1beta1
kind: ProjectHelmChartRepository
metadata:
  name: my-repo
  namespace: my-project
spec:
  name: "My Chart Repo"
  description: "Custom Helm charts for my project"
  disabled: false
  connectionConfig:
    url: https://charts.example.com
    basicAuthConfig:
      name: my-repo-credentials    # Secret in same namespace
    ca:
      name: my-repo-ca-bundle      # ConfigMap in same namespace
    tlsClientConfig:
      name: my-repo-tls            # Secret in same namespace
```

**API endpoints**:
- `GET /apis/helm.openshift.io/v1beta1/projecthelmchartrepositories` — list across all namespaces
- `POST /apis/helm.openshift.io/v1beta1/namespaces/{ns}/projecthelmchartrepositories` — create
- `GET/PUT/PATCH/DELETE .../{name}` — CRUD on specific resource
- `GET/PUT/PATCH .../{name}/status` — status subresource

## Relationships
- **HelmChartRepository** (cluster-scoped): The cluster-wide equivalent; `ProjectHelmChartRepository` provides namespace-level granularity
- **Secrets**: Used for basic auth credentials and TLS client certificates
- **ConfigMaps**: Used for custom CA bundles
- **Helm/Developer Catalog**: Repositories configured here surface charts in the OpenShift Developer Catalog within that namespace
- **RBAC**: Being namespace-scoped, project members can manage their own chart repos without cluster-admin privileges

## Exam-Relevant Points
- `ProjectHelmChartRepository` is **namespace-scoped** vs `HelmChartRepository` which is **cluster-scoped** — know the distinction
- API group is `helm.openshift.io/v1beta1`
- Secrets and ConfigMaps for auth/TLS/CA **must be in the same namespace** as the resource
- The `disabled: true` flag disables a repo without deleting it
- Basic auth secret keys: `username` and `password`
- TLS secret keys: `tls.crt` and `tls.key`
- CA ConfigMap key: `ca-bundle.crt`
- If CA is empty, **default system roots** are used
- Compatibility Level 2: stable for minimum 9 months or 3 minor releases

