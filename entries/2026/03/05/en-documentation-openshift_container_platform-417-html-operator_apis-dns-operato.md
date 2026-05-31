---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/dns-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-dns-operato.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:07

## Overview

The DNS Operator (`operator.openshift.io/v1`) manages the CoreDNS component in OpenShift Container Platform, providing name resolution for pods and services within the cluster. It implements the Kubernetes DNS-based service discovery specification and exposes configuration for caching, logging, upstream resolvers, forwarding plugins, node placement of DNS pods, and DNS-over-TLS transport.

## Key Concepts

- **DNS Operator** manages CoreDNS as a cluster-wide name resolution service; API group is `operator.openshift.io/v1`
- **Compatibility Level 1**: Stable within a major release for minimum 12 months or 3 minor releases
- **Cache configuration** applies to all server blocks in the Corefile:
  - `positiveTTL`: default 900 seconds (15 minutes)
  - `negativeTTL`: default 30 seconds
  - Minimum configurable value is 1s; fractions of a second are rounded down
- **Log levels** for CoreDNS: `Normal` (errors only), `Debug` (errors + NXDOMAIN + NODATA), `Trace` (errors + all responses)
- **Operator log levels**: same options — `Normal`, `Debug`, `Trace`
- **Node placement** controls DNS pod scheduling via `nodeSelector` and `tolerations`
  - Default nodeSelector: `kubernetes.io/os: linux`
  - Default toleration: `node-role.kubernetes.io/master` taint — removing this risks outage if all workers go down
- **Servers** (`.spec.servers`): delegate name queries for subdomains outside the cluster domain; uses **longest suffix match** for routing
  - Cannot specify the cluster domain (e.g., `cluster.local`) as a zone
  - Server names must comply with RFC 6335 Service Name Syntax; zones must conform to RFC 1123
- **Upstream resolvers** (`.spec.upstreamResolvers`): configure forwarding for the default `"."` server
  - Default upstream: `/etc/resolv.conf` with policy `Sequential`
  - Two upstream types: `SystemResolvConf` (uses `/etc/resolv.conf`) and `Network` (requires IP address)
  - Maximum **15 upstreams** per ForwardPlugin
- **Forward plugin policies**: `Random` (default for `.spec.servers`), `RoundRobin`, `Sequential` (default for `.spec.upstreamResolvers`)
- **Protocol strategy**: `TCP` forces all upstream queries over TCP; omitted uses client's original protocol
- **Transport config** supports DNS-over-TLS:
  - Values: `""` (empty/default), `"Cleartext"`, `"TLS"`
  - TLS requires `serverName` to be set
  - Default TLS port is **853** (per RFC 7858 section 3.1)
  - CA bundle ConfigMap must be in `openshift-config` namespace with key `ca-bundle.crt` (PEM encoded)
  - Upstream server cert must have a SAN matching `serverName`
- **Status fields** (required): `clusterDomain` (e.g., `cluster.local`) and `clusterIP` (the DNS service VIP)

## Commands and Syntax

```yaml
# Example DNS operator custom resource
apiVersion: operator.openshift.io/v1
kind: DNS
metadata:
  name: default
spec:
  logLevel: Normal
  operatorLogLevel: Normal
  cache:
    positiveTTL: 900s
    negativeTTL: 30s
  nodePlacement:
    nodeSelector:
      kubernetes.io/os: linux
    tolerations:
    - key: node-role.kubernetes.io/master
      operator: Exists
      effect: NoSchedule
  servers:
  - name: my-dns-server
    zones:
    - a.foo.com
    forwardPlugin:
      policy: Random
      upstreams:
      - 10.0.0.1
      - 10.0.0.2:5353
      protocolStrategy: TCP
      transportConfig:
        transport: TLS
        tls:
          serverName: dns.example.com
          caBundle:
            name: my-ca-configmap   # in openshift-config namespace
  upstreamResolvers:
    policy: Sequential
    upstreams:
    - type: SystemResolvConf
    - type: Network
      address: 1.1.1.1
      port: 53
```

```bash
# Query cluster DNS directly
dig foo.com @<clusterIP>
```

## Relationships

- **CoreDNS**: The DNS Operator manages CoreDNS deployments (runs as a DaemonSet across nodes)
- **Kubernetes DNS specification**: Implements the upstream K8s DNS-based service discovery spec
- **Cluster Network Operator**: DNS Operator works alongside CNO; the `clusterIP` is the service VIP for DNS
- **Node scheduling**: Interacts with node taints/tolerations and node selectors (relates to scheduler, node roles)
- **ConfigMaps in `openshift-config`**: TLS CA bundles are referenced from this namespace
- **`/etc/resolv.conf`**: Default upstream resolver source when no explicit upstreams are configured
- **ClusterFirst DNS policy**: Pods using this policy use the `clusterIP` as their nameserver

## Exam-Relevant Points

- Default DNS cache TTLs: **positive = 900s**, **negative = 30s**
- DNS-over-TLS uses port **853** by default; requires `serverName` to be set
- CA bundle ConfigMap must be in **`openshift-config`** namespace with key **`ca-bundle.crt`**
- Maximum of **15 upstreams** per ForwardPlugin
- Forward policy defaults differ: **`Random`** for `.spec.servers`, **`Sequential`** for `.spec.upstreamResolvers`
- Longest suffix match determines server selection when multiple servers are configured
- You **cannot** specify the cluster domain (`cluster.local`) as a zone in `.spec.servers`
- Removing the default `node-role.kubernetes.io/master` toleration from DNS pods risks cluster DNS outage
- Upstream types are `SystemResolvConf` and `Network`; `Network` requires an `address` field
- The `protocolStrategy: TCP` forces upstream queries to TCP but does **not** affect client-to-CoreDNS protocol
- Status requires `clusterDomain` and `clusterIP` — these are the cluster's DNS domain suffix and service VIP

