---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/helmchartrepository-helm-openshift-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-helmchartrepo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:49



## Overview
The HelmChartRepository custom resource (API group `helm.openshift.io/v1beta1`) is a cluster-scoped configuration object that defines proxied Helm chart repositories in OpenShift. It allows administrators to register external Helm chart repositories so that charts are discoverable and installable through the OpenShift console and CLI. It is a Compatibility Level 2 API (stable within a major release for at least 9 months or 3 minor releases).

## Key Concepts
- **Cluster-wide scope**: HelmChartRepository is not namespaced — it applies across the entire cluster.
- **`spec.connectionConfig.url`**: The URL of the Helm chart repository.
- **`spec.connectionConfig.ca`**: Optional reference to a ConfigMap (in `openshift-config` namespace) containing a PEM-encoded CA bundle. The key must be `ca-bundle.crt`. If omitted, default system roots are used.
- **`spec.connectionConfig.tlsClientConfig`**: Optional reference to a Secret (in `openshift-config` namespace) for mutual TLS. Uses keys `tls.crt` (client cert) and `tls.key` (private key).
- **`spec.disabled`**: Boolean flag to disable the repository without deleting it.
- **`spec.name`** and **`spec.description`**: Optional human-readable metadata for UI display.
- **Status conditions**: Standard Kubernetes conditions (`lastTransitionTime`, `message`, `reason`, `status`, `type`) report repository health.

## Commands and Syntax
```yaml
apiVersion: helm.openshift.io/v1beta1
kind: HelmChartRepository
metadata:
  name: my-helm-repo
spec:
  name: "My Helm Charts"
  description: "Internal chart repository"
  connectionConfig:
    url: "https://charts.example.com"
    ca:
      name: my-ca-bundle        # ConfigMap in openshift-config
    tlsClientConfig:
      name: my-tls-secret       # Secret in openshift-config
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/helm.openshift.io/v1beta1/helmchartrepositories` | GET (list), POST (create), DELETE (collection) |
| `/apis/helm.openshift.io/v1beta1/helmchartrepositories/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/helm.openshift.io/v1beta1/helmchartrepositories/{name}/status` | GET, PUT, PATCH |

## Relationships
- **ConfigMaps and Secrets in `openshift-config`**: CA bundles and TLS client certs must reside in this namespace — consistent with other OpenShift cluster-wide TLS configuration patterns (e.g., Proxy, APIServer).
- **OpenShift Web Console**: Registered repositories appear in the Developer perspective's Helm chart catalog.
- **ProjectHelmChartRepository**: The namespace-scoped counterpart (`helm.openshift.io/v1beta1`) allows project-level Helm repo configuration.
- **Helm Operator / Developer Catalog**: Charts from registered repositories are surfaced for deployment.

## Exam-Relevant Points
- HelmChartRepository is **cluster-scoped** (not namespaced).
- CA ConfigMaps and TLS Secrets must be in the **`openshift-config`** namespace.
- The CA bundle key must be **`ca-bundle.crt`**; TLS keys must be **`tls.crt`** and **`tls.key`**.
- Setting `spec.disabled: true` disables a repo without removing it.
- API group is `helm.openshift.io/v1beta1` — it is a **v1beta1** API (Compatibility Level 2).
- The `spec` field is **required**; `status` is observed/read-only.

