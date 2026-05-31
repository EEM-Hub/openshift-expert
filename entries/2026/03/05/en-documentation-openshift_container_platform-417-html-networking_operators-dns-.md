---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/dns-operator
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-dns-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:45

## Overview
The DNS Operator in OpenShift Container Platform deploys and manages CoreDNS instances that provide name resolution for pods within the cluster. It enables DNS-based Kubernetes Service discovery and resolves internal `cluster.local` names. The Operator deploys CoreDNS as a DaemonSet, creates a service for it, and configures the kubelet so pods use the CoreDNS service IP for DNS resolution.

## Key Concepts
- The DNS Operator implements the `dns` API from the `operator.openshift.io` API group
- CoreDNS is deployed as a **DaemonSet** (not a Deployment); the Operator itself is a Deployment
- The DNS Operator runs in the `openshift-dns-operator` namespace; CoreDNS pods run in `openshift-dns`
- Every OCP installation has a `dns.operator` resource named `default`
- The cluster domain is `cluster.local`; the cluster DNS IP is the **10th address** in the service CIDR range (e.g., `172.30.0.10`)
- Two DaemonSets exist: `dns-default` (CoreDNS) and `node-resolver` (manages `/etc/hosts`)
- The `node-resolver` DaemonSet adds an entry for `image-registry.openshift-image-registry.svc` to `/etc/hosts` on every node so the container runtime can resolve the image registry
- **managementState**: `Managed` (default) or `Unmanaged`; you **cannot upgrade** while set to `Unmanaged`
- CoreDNS log levels: `Normal` (errors class), `Debug` (denial+error classes), `Trace` (all classes)
- Operator log levels map to logrus: `Normal`→Info, `Debug`→Debug, `Trace`→Trace
- DNS forwarding allows per-zone upstream servers (`spec.servers`) and default upstream resolvers (`spec.upstreamResolvers`)
- `cluster.local` is **invalid** as a forwarding zone in `spec.servers.zones`
- Maximum of **15 upstreams** per `forwardPlugin`
- Upstream resolver types: `SystemResolvConf` (uses `/etc/resolv.conf`) and `Network` (explicit address)
- Forward policies: `Random`, `RoundRobin`, `Sequential`; default is `Random` for servers, `Sequential` for upstreamResolvers
- Cache tuning: `positiveTTL` defaults to 900s, `negativeTTL` defaults to 30s when omitted
- TLS forwarding: CoreDNS caches forwarded connections for 10 seconds; large clusters may create many TCP connections (one per node)
- `protocolStrategy: TCP` forces TCP for upstream DNS even if client used UDP

## Commands and Syntax

**Check DNS Operator deployment:**
```bash
oc get -n openshift-dns-operator deployment/dns-operator
```

**Check cluster operator status:**
```bash
oc get clusteroperator/dns
oc describe clusteroperators/dns
```

**View default DNS config:**
```bash
oc describe dns.operator/default
```

**Find service CIDR:**
```bash
oc get networks.config/cluster -o jsonpath='{$.status.serviceNetwork}'
```

**Edit DNS forwarding:**
```bash
oc edit dns.operator/default
```

**Set CoreDNS log level:**
```bash
oc patch dnses.operator.openshift.io/default -p '{"spec":{"logLevel":"Debug"}}' --type=merge
oc patch dnses.operator.openshift.io/default -p '{"spec":{"logLevel":"Trace"}}' --type=merge
```

**Set Operator log level:**
```bash
oc patch dnses.operator.openshift.io/default -p '{"spec":{"operatorLogLevel":"Debug"}}' --type=merge
```

**View CoreDNS config map:**
```bash
oc get configmap/dns-default -n openshift-dns -o yaml
```

**View DNS Operator logs:**
```bash
oc logs -n openshift-dns-operator deployment/dns-operator -c dns-operator
```

**View CoreDNS pod logs:**
```bash
oc -n openshift-dns logs -c dns <pod_name>
```

**Change managementState:**
```bash
oc patch dns.operator.openshift.io default --type merge --patch '{"spec":{"managementState":"Unmanaged"}}'
```

**DNS pod placement with taints:**
```bash
oc adm taint nodes <node_name> dns-only=abc:NoExecute
```

**DNS forwarding with TLS (YAML snippet):**
```yaml
spec:
  servers:
  - name: example_server
    zones:
    - example.com
    forwardPlugin:
      transportConfig:
        transport: TLS
        tls:
          caBundle:
            name: mycacert
          serverName: dnstls.example.com
      upstreams:
      - 1.1.1.1
```

**DNS pod placement with nodeSelector:**
```yaml
spec:
  nodePlacement:
    nodeSelector:
      node-role.kubernetes.io/control-plane: ""
```

## Relationships
- **Networking Operators** — DNS Operator is one of several networking operators (alongside Ingress, Cluster Network Operator)
- **CoreDNS** — the underlying DNS server managed by this Operator
- **kubelet** — configured by the Operator to point pods at CoreDNS
- **Service CIDR** — DNS cluster IP is derived from the service network range
- **Image Registry** — `node-resolver` DaemonSet ensures the image registry service is resolvable on every node
- **Cluster upgrades** — blocked when DNS Operator managementState is `Unmanaged`
- **Node scheduling** — DNS pod placement uses standard Kubernetes taints/tolerations/nodeSelectors

## Exam-Relevant Points
- DNS cluster IP = **10th address** in service CIDR (e.g., `172.30.0.10` for `172.30.0.0/16`)
- CoreDNS runs as a **DaemonSet** in `openshift-dns` namespace; the Operator runs as a **Deployment** in `openshift-dns-operator`
- The default DNS resource is always named `default`
- `cluster.local` **cannot** be used as a forwarding zone
- Max **15 upstreams** per forwardPlugin
- `managementState: Unmanaged` **blocks cluster upgrades**
- Two separate log levels: `logLevel` (CoreDNS pods) vs `operatorLogLevel` (DNS Operator)
- `node-resolver` must run on **every node** — it resolves the image registry for container runtime
- Default cache TTLs: positive=900s, negative=30s (when fields are omitted)
- Forward policy defaults differ: `Random` for `spec.servers`, `Sequential` for `spec.upstreamResolvers`
- TLS forwarding requires `caBundle` (ConfigMap name) and `serverName` for certificate validation
- ClusterOperator status conditions: `Available`, `Progressing`, `Degraded`, `Upgradeable`

