---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/build-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-build-config-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:46



## Overview

The `Build` resource (`config.openshift.io/v1`) is a cluster-scoped configuration object that controls the behavior of OpenShift builds across the entire cluster. Its canonical name is `"cluster"` and it defines default settings (which can be overridden per-BuildConfig) and overrides (which are forced on all builds). It covers proxy configuration, default environment variables, image labels, resource requirements, node scheduling, and tolerations for build pods.

## Key Concepts

- **Cluster-singleton resource**: The Build config object has the canonical name `"cluster"` — there is exactly one per cluster.
- **Compatibility Level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases.
- **`spec.buildDefaults`**: Sets default values that apply to all builds unless overridden in individual BuildConfig objects.
  - `defaultProxy`: Default proxy settings (HTTP_PROXY, HTTPS_PROXY, NO_PROXY) for all build operations (image pull/push, source download). Can be overridden per-build via env vars.
  - `gitProxy`: Proxy settings specifically for git operations (e.g., `git clone`). Overrides `defaultProxy` for git; unset values inherit from `defaultProxy`.
  - `env`: Default environment variables applied to builds if not already defined on the build.
  - `imageLabels`: Docker labels applied to resulting images; users can override by specifying the same label name.
  - `resources`: Resource requirements (requests/limits) for build execution.
- **`spec.buildOverrides`**: Settings that **override** (take precedence over) individual build configurations.
  - `forcePull`: Boolean that forces or disables force-pull for all builds regardless of individual build settings.
  - `imageLabels`: Docker labels that **overwrite** user-provided labels with the same name (opposite of defaults behavior).
  - `nodeSelector`: Selector constraining which nodes can run build pods.
  - `tolerations`: Tolerations that replace any existing tolerations on build pods.
- **`spec.additionalTrustedCA`**: Reference to a ConfigMap in `openshift-config` namespace with additional CAs for builds. **DEPRECATED** — use `image.config.openshift.io/cluster` instead.
- **trustedCA ConfigMap**: Must contain key `ca-bundle.crt`; lives in `openshift-config` namespace; merged with system trust bundle and written to `trusted-ca-bundle` in `openshift-config-managed`.

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET    /apis/config.openshift.io/v1/builds          # list
POST   /apis/config.openshift.io/v1/builds          # create
DELETE /apis/config.openshift.io/v1/builds          # delete collection

# Individual resource operations
GET    /apis/config.openshift.io/v1/builds/{name}   # read
PUT    /apis/config.openshift.io/v1/builds/{name}   # replace
PATCH  /apis/config.openshift.io/v1/builds/{name}   # partial update
DELETE /apis/config.openshift.io/v1/builds/{name}   # delete

# Status subresource
GET    /apis/config.openshift.io/v1/builds/{name}/status
PUT    /apis/config.openshift.io/v1/builds/{name}/status
PATCH  /apis/config.openshift.io/v1/builds/{name}/status
```

**Example: Editing the cluster build config via CLI:**
```bash
oc edit build.config.openshift.io/cluster
```

**Example trustedCA ConfigMap:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: user-ca-bundle
  namespace: openshift-config
data:
  ca-bundle.crt: |
    -----BEGIN CERTIFICATE-----
    Custom CA certificate bundle.
    -----END CERTIFICATE-----
```

## Relationships

- **BuildConfig objects**: Individual BuildConfigs can override `buildDefaults` settings but cannot override `buildOverrides` settings.
- **image.config.openshift.io/cluster**: The preferred location for additional trusted CAs (replaces deprecated `additionalTrustedCA`).
- **Proxy config (proxy.config.openshift.io/cluster)**: `defaultProxy` and `gitProxy` follow the same proxy schema as the cluster-wide proxy config.
- **Node scheduling**: `buildOverrides.nodeSelector` and `buildOverrides.tolerations` interact with node taints and labels to control build pod placement.
- **openshift-config namespace**: ConfigMaps for trustedCA and additionalTrustedCA must reside here.
- **openshift-config-managed namespace**: Where the merged `trusted-ca-bundle` ConfigMap is written by the proxy validator.

## Exam-Relevant Points

- The Build config resource canonical name is always `"cluster"` — it is cluster-scoped, not namespaced.
- **Defaults vs. Overrides distinction**: `buildDefaults` values can be overridden by individual builds; `buildOverrides` values **cannot** be overridden and are forced on all builds.
- `buildOverrides.imageLabels` **overwrites** user labels; `buildDefaults.imageLabels` are overridden **by** user labels.
- `additionalTrustedCA` is **deprecated** — the correct approach is `image.config.openshift.io/cluster`.
- `gitProxy` overrides `defaultProxy` for git operations; unset gitProxy fields inherit from defaultProxy.
- `forcePull` in buildOverrides globally controls force-pull behavior regardless of individual build settings.
- Trusted CA ConfigMaps must use the key `ca-bundle.crt` and live in `openshift-config` namespace.
- Build pods can be constrained to specific nodes via `buildOverrides.nodeSelector` and `buildOverrides.tolerations`.
- The API group is `config.openshift.io/v1`, not `build.openshift.io`.

