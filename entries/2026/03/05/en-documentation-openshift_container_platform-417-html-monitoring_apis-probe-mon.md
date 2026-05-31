---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/probe-monitoring-coreos-com-v1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-probe-mon.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:19



## Overview

The Probe custom resource (`monitoring.coreos.com/v1`) defines monitoring configuration for probing a set of static targets or Ingress objects in OpenShift. It is part of the Prometheus Operator CRD suite and allows blackbox-style probing (e.g., HTTP checks) of endpoints, configured declaratively as Kubernetes resources.

## Key Concepts

- **Probe CRD**: A `monitoring.coreos.com/v1` resource that tells Prometheus how to probe external or internal targets for availability/health
- **Prober**: The component that performs the actual probing (e.g., Blackbox Exporter); configured via `.spec.prober` with a **mandatory `url`** field and optional `path` (defaults to `/probe`), `scheme`, and `proxyUrl`
- **Two target types**:
  - **staticConfig**: An explicit list of hosts to probe (takes precedence if both are defined)
  - **ingress**: Dynamically discovers targets from Ingress objects using label selectors and namespace selectors
- **Module**: Specifies how to probe the target, referencing a module configured in the prober (e.g., Blackbox Exporter module)
- **Authentication options**: Bearer token (via Secret), Basic Auth (username/password from Secrets), OAuth2, and generic Authorization header
- **TLS configuration**: Supports custom CA, client certificates, `insecureSkipVerify`, and `serverName` verification
- **RelabelConfigs**: Available at both metric level (`metricRelabelings`) and target level (`relabelingConfigs`) for dynamic label rewriting
- **Scrape limits**: `sampleLimit`, `targetLimit`, `labelLimit`, `labelNameLengthLimit`, `labelValueLengthLimit`, `keepDroppedTargets`
- **scrapeProtocols**: Configurable protocol negotiation order (requires Prometheus >= v2.49.0)
- **Bearer token Secret must be in the same namespace** as the Probe and accessible by the Prometheus Operator

## Commands and Syntax

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: example-probe
spec:
  jobName: blackbox-http
  interval: 30s
  scrapeTimeout: 10s
  module: http_2xx
  prober:
    url: blackbox-exporter.monitoring.svc:9115
    path: /probe
    scheme: http
  targets:
    staticConfig:
      static:
        - https://example.com
        - https://api.example.com
      labels:
        environment: production
      relabelingConfigs: []
---
# Ingress-based target discovery
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: ingress-probe
spec:
  prober:
    url: blackbox-exporter.monitoring.svc:9115
  targets:
    ingress:
      selector:
        matchLabels:
          probe: "true"
      namespaceSelector:
        any: true    # or matchNames: [ns1, ns2]
```

**Relabel action types**: `Replace` (default), `Uppercase`, `Lowercase` (>= v2.36.0), `DropEqual`, `KeepEqual` (>= v2.41.0), `HashMod`

## Relationships

- **Prometheus Operator**: The Probe CRD is managed by the Prometheus Operator, which translates it into Prometheus scrape configuration
- **Blackbox Exporter**: The typical prober used with Probe resources for HTTP, TCP, DNS, and ICMP checks
- **ServiceMonitor / PodMonitor**: Sibling CRDs — ServiceMonitor targets Services, PodMonitor targets Pods, Probe targets static URLs or Ingresses
- **Ingress objects**: Probe can auto-discover targets from Ingress resources via label/namespace selectors
- **Secrets and ConfigMaps**: Auth credentials (bearer tokens, basic auth, OAuth2 client secrets, TLS certs/keys) are referenced from Kubernetes Secrets/ConfigMaps

## Exam-Relevant Points

- The `spec` field is **required** on a Probe resource
- The `prober.url` field is **mandatory** — targets cannot be probed without it
- Default prober path is `/probe`; default scheme is `http`; default auth type is `Bearer`
- When both `staticConfig` and `ingress` targets are defined, **staticConfig takes precedence**
- `ingress.namespaceSelector.any: true` selects Ingress objects from **all namespaces**
- OAuth2 requires three fields: `clientId`, `clientSecret`, and `tokenUrl`
- Several features have minimum Prometheus version requirements: OAuth2 and label limits (>= v2.27.0), Uppercase/Lowercase relabel (>= v2.36.0), DropEqual/KeepEqual (>= v2.41.0), keepDroppedTargets (>= v2.47.0), scrapeProtocols (>= v2.49.0)
- The Probe's `interval` and `scrapeTimeout` fall back to Prometheus global settings if unspecified
- The ingress target's original address is available via `__tmp_prometheus_ingress_address` label for relabeling customization

