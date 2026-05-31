---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/ingresscontroller-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-ingresscont.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:10

## Overview

The IngressController resource (`operator.openshift.io/v1`) defines a managed ingress controller for an OpenShift cluster. It handles routing external traffic to services via OpenShift Routes and Kubernetes Ingress resources. When created, it triggers deployment of an ingress controller (HAProxy-based router). The resource controls endpoint publishing strategy, TLS configuration, logging, route admission policies, and performance tuning.

## Key Concepts

- **IngressController** is a cluster-scoped operator-managed resource that deploys and configures HAProxy-based router pods
- **Compatibility Level 1**: Stable within a major release for minimum 12 months or 3 minor releases
- **Default certificate**: If unset, a wildcard certificate is auto-generated for the ingress domain and integrated with the cluster trust store and OAuth server
- **Connection coalescing**: When wildcard certs are shared across HTTP/2 routes, browsers may reuse connections inappropriately — a known issue
- **Domain** must be unique among all IngressControllers and cannot be updated after creation; defaults to `ingress.config.openshift.io/cluster .spec.domain`
- **Replicas** default depends on `defaultPlacement` in cluster ingress config — 1 for SingleReplica topology, 2 for HighlyAvailable
- **endpointPublishingStrategy cannot be updated** after creation
- **clientTLS** enables mutual TLS but only for edge-terminated and reencrypt routes (not cleartext HTTP or passthrough TLS)
- **httpEmptyRequestsPolicy**: "Respond" (default) sends 400/408; "Ignore" silently closes — relevant for LB health probes and preconnect
- **Custom error pages**: ConfigMap in `openshift-config` namespace with keys like `error-page-503.http`; only 503 and 404 are customizable

## Commands and Syntax

**Endpoint Publishing Strategy Types:**
| Type | Description |
|------|-------------|
| `LoadBalancerService` | Uses K8s LoadBalancer Service; default for AWS, Azure, GCP, IBMCloud, AlibabaCloud (External scope) |
| `HostNetwork` | Binds to node ports 80/443; default for Libvirt and unknown platforms |
| `NodePortService` | Uses K8s NodePort Service; dynamic port allocation |
| `Private` | No publishing; user must manually expose |

**AWS Load Balancer Types:**
- `Classic` — Layer 4/7 Classic Load Balancer
- `NLB` — Layer 4 Network Load Balancer (supports EIP allocations and subnet selection)

**GCP Load Balancer `clientAccess` values:**
- `Global` — accessible from any GCP region (default for external)
- `Local` — accessible only from the GCP region where the cluster is deployed (default for internal)

**TLS Security Profile Types:**
- `Old`, `Intermediate` (default), `Modern`, `Custom`
- Intermediate default: TLS 1.2–1.3, specific cipher list provided
- Profile configuration may change between OCP releases (rolling update on upgrade)

**Health check endpoint** (HostNetwork): `/healthz/ready` on the stats port (default 1936). LB should stop forwarding within 45 seconds of not-ready.

**Route admission policy** (`routeAdmission.wildcardPolicy`): `WildcardsAllowed` or `WildcardsDisallowed` (default)

**Namespace/route sharding:**
```yaml
spec:
  namespaceSelector:
    matchLabels: {}
    matchExpressions: []
  routeSelector:
    matchLabels: {}
    matchExpressions: []
```

**Tuning options (all optional with defaults):**
| Field | Default | Description |
|-------|---------|-------------|
| `headerBufferBytes` | 32768 | Per-connection header buffer |
| `headerBufferMaxRewriteBytes` | 8192 | Reserved for header rewriting |
| `healthCheckInterval` | 5s | Backend health check interval |
| `clientTimeout` | 30s | Client-side timeout |
| `clientFinTimeout` | 1s | Client FIN transmit timeout |
| `serverTimeout` | 30s | Server-side timeout |
| `serverFinTimeout` | 1s | Server FIN transmit timeout |
| `tunnelTimeout` | 1h | Tunnel/WebSocket timeout |
| `connectTimeout` | 5s | TCP connection timeout |
| `tlsInspectDelay` | 5s | TLS SNI collection delay |
| `maxConnections` | 0 (auto) | Per-process max connections; auto = 20000 for HostNetwork, else dynamically calculated |
| `reloadInterval` | 5s | Minimum time between router reloads |
| `threadCount` | 4 | Per-process thread count (1-64) |

**Logging access log format:**
```yaml
spec:
  logging:
    access:
      destination:
        type: Container | Syslog
      httpLogFormat: "" # custom HAProxy log format
      httpCaptureHeaders:
        request: [{name: "X-Forwarded-For", maxLength: 256}]
        response: [{name: "Content-Type", maxLength: 256}]
```

**HTTP header configuration:**
```yaml
spec:
  httpHeaders:
    forwardedHeaderPolicy: Append | Replace | IfNone | Never
    uniqueId:
      name: "unique-id"
      format: "%{+X}o %ci:%cp_%fi:%fp_%Ts_%rt:%pid"
    headerNameCaseAdjustments: ["Host", "Cache-Control"]
    actions:
      request: [{action: {type: Set|Delete}, name: "X-Header", value: "val"}]
      response: [{action: {type: Set|Delete}, name: "X-Header", value: "val"}]
```

## Relationships

- **Ingress Operator** manages IngressController resources and reconciles router deployments
- **infrastructure.config.openshift.io/cluster** — platform detection for default endpoint strategy
- **ingress.config.openshift.io/cluster** — cluster-wide ingress defaults (domain)
- **dns.config.openshift.io/cluster** — DNS zone management for wildcard records (AWS, Azure, GCP only)
- **apiservers.config.openshift.io/cluster** — default TLS security profile
- **OpenShift Routes & Kubernetes Ingress** — the resources served by the controller
- **OAuth server** — auto-integrated with the ingress controller's certificate
- **ConfigMaps in openshift-config** — used for clientTLS CA bundles and custom error pages
- **Secrets in openshift-ingress** — default certificate storage

## Exam-Relevant Points

- **Default endpoint publishing strategy is platform-dependent**: LoadBalancerService (External) for AWS/Azure/GCP/IBMCloud/AlibabaCloud; HostNetwork for Libvirt and others
- **endpointPublishingStrategy and domain cannot be updated** after creation
- **Default TLS profile is Intermediate** (TLS 1.2-1.3); profiles may change on upgrade causing rollouts
- **Wildcard DNS management is only supported on AWS, Azure, and GCP**
- **Custom error pages** require a ConfigMap in `openshift-config` namespace; only 503 and 404 supported
- **clientTLS (mTLS)** works only with edge-terminated and reencrypt routes, NOT passthrough or cleartext
- **routeAdmission.wildcardPolicy** defaults to `WildcardsDisallowed`; `namespaceOwnership` defaults to `Strict`
- **Shard ingress controllers** using `namespaceSelector` and/or `routeSelector`
- **LoadBalancer scope** values: `External` and `Internal`
- **AWS LB types**: Classic and NLB; NLB supports EIP allocations (external scope only, max 10, must match subnet count)
- **Subnet selection** for AWS: by ID or name, max 10, must be from different AZs
- **Health check path**: `/healthz/ready` on stats port (default 1936); LB must stop forwarding within 45 seconds of not-ready
- **Replica defaults**: 1 for SingleReplica topology, 2 for HighlyAvailable
- **tunnelTimeout** (default 1h) applies to WebSocket connections
- **maxConnections**: 0 means auto-calculated; -1 means unlimited; for HostNetwork auto defaults to 20000
- **HTTP header actions** can Set or Delete request/response headers; up to 20 actions per list
- **httpCaptureHeaders**: max 1 header capture for request, max 1 for response, maxLength 1-1024
- **dnsManagementPolicy**: `Managed` (default) or `Unmanaged` — controls whether the operator manages wildcard DNS records
- **PROXY protocol** support configurable on HostNetwork and NodePort strategies; enabling it without a PROXY-capable LB breaks connections
- **allowedSourceRanges** on LoadBalancer restricts access by CIDR; defaults to 0.0.0.0/0 and ::/0

