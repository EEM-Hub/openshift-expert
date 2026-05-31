---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/configuring-ingress
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-conf.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:44

## Overview

The Ingress Operator in OpenShift Container Platform is responsible for enabling external access to cluster services by deploying and managing HAProxy-based Ingress Controllers. It implements the `IngressController` API, handles routing via OpenShift `Route` and Kubernetes `Ingress` resources, and provides extensive configuration options for TLS, logging, HTTP headers, endpoint publishing strategies, and performance tuning.

## Key Concepts

- **Ingress Operator** deploys and manages one or more **HAProxy-based Ingress Controllers** to route external traffic into the cluster
- Pods and services get internal IP addresses not accessible externally; the Ingress Operator bridges this gap
- The cluster-wide **Ingress configuration asset** (`config.openshift.io/v1`, kind: `Ingress`, name: `cluster`) defines the base domain (e.g., `apps.openshiftdemos.com`) used by the default Ingress Controller and for auto-generating Route hosts
- This asset is stored as `cluster-ingress-02-config.yml` in the `manifests/` directory during installation
- **Default replicas**: 2 per Ingress Controller
- **Default certificate**: If not specified, a wildcard certificate is auto-generated for the Ingress Controller domain and subdomains; its CA is integrated with the cluster trust store and the built-in OAuth server
- **Endpoint publishing strategies** vary by platform:
  - Cloud (AWS, Azure, GCP): `LoadBalancerService` with External scope (default)
  - Bare-metal/non-cloud: `NodePortService`, `HostNetwork`, or `Private`
- **Route admission policies**:
  - `Strict` (default): no shared hostnames across namespaces
  - `InterNamespaceAllowed`: different paths on same hostname allowed across namespaces
- **Wildcard policy**: `WildcardsDisallowed` (default) or `WildcardsAllowed`
- **TLS security profiles** (based on Mozilla recommendations):
  - `Old` — TLS 1.0 (converted to 1.1 for Ingress Controller)
  - `Intermediate` (default) — TLS 1.2 minimum
  - `Modern` — TLS 1.3 minimum
  - `Custom` — user-defined ciphers and TLS version
- The Ingress Operator **converts TLS 1.0 to 1.1** for Old or Custom profiles
- **Sharding** is implemented via `namespaceSelector` and `routeSelector` on the IngressController CR
- **Mutual TLS (mTLS)** is configured via `clientTLS` with `Required` or `Optional` client certificate policy
- **Logging**: access logs can go to a sidecar `Container` or to a `Syslog` endpoint; operational logs enabled by default
- **HTTP header forwarding policy** options: `Append` (default), `Replace`, `IfNone`, `Never`
- **tuningOptions** control HAProxy performance: timeouts, thread count (default 4, max 64), max connections (default 50000), header buffer sizes, health check intervals

## Commands and Syntax

**Cluster Ingress configuration:**
```yaml
apiVersion: config.openshift.io/v1
kind: Ingress
metadata:
  name: cluster
spec:
  domain: apps.openshiftdemos.com
```

**Edit the default IngressController:**
```bash
oc edit IngressController default -n openshift-ingress-operator
```

**Verify IngressController configuration:**
```bash
oc describe IngressController default -n openshift-ingress-operator
```

**Custom TLS security profile:**
```yaml
apiVersion: operator.openshift.io/v1
kind: IngressController
spec:
  tlsSecurityProfile:
    type: Custom
    custom:
      ciphers:
      - ECDHE-ECDSA-CHACHA20-POLY1305
      - ECDHE-RSA-CHACHA20-POLY1305
      - ECDHE-RSA-AES128-GCM-SHA256
      - ECDHE-ECDSA-AES128-GCM-SHA256
      minTLSVersion: VersionTLS11
```

**Node placement example:**
```yaml
nodePlacement:
  nodeSelector:
    matchLabels:
      kubernetes.io/os: linux
  tolerations:
  - effect: NoSchedule
    operator: Exists
```

**Access log cookie capture:**
```yaml
httpCaptureCookies:
- matchType: Exact
  maxLength: 128
  name: MYCOOKIE
```

**Syslog max length**: 480–4096 bytes (default 1024)

## Relationships

- **Installation program** generates the Ingress config asset during cluster deployment
- **OpenShift API Server Operator** consumes the Ingress domain for Route host generation
- **OAuth server** integrates with the Ingress Controller's certificate (generated or user-specified)
- **TLS security profiles** align with the API server's TLS profile (`apiservers.config.openshift.io/cluster`) as the default
- **Infrastructure resource** (`infrastructure.config.openshift.io/cluster`) determines default endpoint publishing strategy per platform
- **HAProxy** is the underlying load balancer/router technology for all Ingress Controllers
- **Routes and Ingress resources** are the objects that the Ingress Controller serves
- **Sharding** via selectors connects to namespace and route management patterns
- **Cluster trust store** integrates with auto-generated wildcard certificates

## Exam-Relevant Points

- The **default Ingress Controller** is named `default` and lives in the `openshift-ingress-operator` namespace
- Default replicas = **2**; default TLS profile = **Intermediate** (TLS 1.2 minimum)
- The Ingress Operator **always converts TLS 1.0 to 1.1** — important edge case
- Cloud platforms default to **LoadBalancerService with External scope**
- `routeAdmission.namespaceOwnership` defaults to **Strict** (no cross-namespace hostname sharing)
- `wildcardPolicy` defaults to **WildcardsDisallowed**
- Auto-generated wildcard certificates are valid for the domain **and its subdomains**, and integrate with the **OAuth server** and **cluster trust store**
- The `domain` field on an IngressController **cannot be updated** and **must be unique** across all Ingress Controllers
- HAProxy default thread count is **4** (max 64); default max connections is **50000**
- `headerBufferBytes` must be at least **16384** if HTTP/2 is enabled (default 32768)
- **Sharding** uses `namespaceSelector` and `routeSelector`
- Forwarded header policy defaults to **Append**
- `logEmptyRequests` defaults to **Log**; `HTTPEmptyRequestsPolicy` defaults to **Respond**
- TLS profile changes between releases can cause **Ingress Controller rollouts** — effective config may change on upgrade

