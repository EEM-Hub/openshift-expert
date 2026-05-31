---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/proxy-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-proxy-config-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:55



## Overview
The Proxy resource (`config.openshift.io/v1`) is a cluster-scoped configuration object that defines cluster-wide proxy settings for OpenShift Container Platform. The canonical (and only expected) instance is named `cluster`. It allows administrators to configure HTTP/HTTPS proxy URLs, no-proxy exclusions, and custom CA certificate bundles that the cluster components use for outbound connections.

## Key Concepts
- **Cluster-scoped singleton**: The Proxy resource is expected to exist as a single instance named `cluster` — it holds cluster-wide proxy configuration.
- **Compatibility Level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases.
- **spec vs status**: `spec` holds user-settable proxy values; `status` holds observed/effective values from the cluster (read-only, cannot be overridden).
- **trustedCA**: A reference to a ConfigMap in the `openshift-config` namespace containing a custom CA bundle under the key `ca-bundle.crt`.
- **Proxy validator workflow**: The proxy validator reads the CA bundle from the referenced ConfigMap, merges it with the system default trust bundle, and writes the merged result to a ConfigMap named `trusted-ca-bundle` in the `openshift-config-managed` namespace.
- **Environment variable behavior**: Empty values for `httpProxy`, `httpsProxy`, or `noProxy` mean "unset" and will not result in environment variables being set on pods.

## Commands and Syntax
```yaml
# Example: Proxy resource
apiVersion: config.openshift.io/v1
kind: Proxy
metadata:
  name: cluster
spec:
  httpProxy: "http://proxy.example.com:3128"
  httpsProxy: "http://proxy.example.com:3128"
  noProxy: ".cluster.local,169.254.169.254,10.0.0.0/8"
  readinessEndpoints:
    - "http://www.example.com"
  trustedCA:
    name: user-ca-bundle
```

```yaml
# Required ConfigMap for trustedCA (in openshift-config namespace)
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

**API endpoints:**
- `GET /apis/config.openshift.io/v1/proxies` — list Proxy objects
- `GET /apis/config.openshift.io/v1/proxies/cluster` — read the cluster proxy config
- `PATCH /apis/config.openshift.io/v1/proxies/cluster` — update proxy config

## Relationships
- **ConfigMaps**: The `trustedCA` field references a ConfigMap in `openshift-config`; the merged bundle is written to `trusted-ca-bundle` in `openshift-config-managed`.
- **Cluster Network Operator / Machine Config Operator**: These operators consume the Proxy config to propagate proxy environment variables to cluster components and nodes.
- **Install Config**: Proxy settings can be specified at install time via `install-config.yaml`, which creates the initial Proxy resource.
- **Builds and Pods**: Build configs and pods inherit proxy environment variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`) from this cluster-wide configuration.

## Exam-Relevant Points
- The Proxy resource canonical name is always `cluster`.
- The `trustedCA` ConfigMap must be in the `openshift-config` namespace with key `ca-bundle.crt`.
- The merged trust bundle is written to `trusted-ca-bundle` in `openshift-config-managed` (not `openshift-config`).
- `noProxy` accepts hostnames, CIDRs, and IPs as a comma-separated list.
- `readinessEndpoints` is used to verify proxy connectivity before applying the configuration.
- `status` fields are observed values and cannot be overridden by users — they reflect what the cluster is actually using.
- Empty proxy fields mean no environment variable is set (not an empty string).

