---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security/egress-firewall
source: sources/en-documentation-openshift_container_platform-417-html-network_security-egress-f.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:40

## Overview

The Egress Firewall in OpenShift Container Platform allows cluster administrators to control outbound (egress) network traffic from pods within a project to external destinations outside the cluster. It is implemented as an `EgressFirewall` custom resource (CR) using the OVN-Kubernetes network plugin, and supports filtering by IP CIDR ranges, DNS names, node selectors, ports, and protocols.

## Key Concepts

- **Egress Firewall** restricts which external hosts pods can reach from within the cluster
- Implemented as an `EgressFirewall` CR with API group `k8s.ovn.org/v1`
- **One EgressFirewall CR per project** — no more, no less if you want egress control
- The CR **must be named `default`**
- Rules are evaluated **in order, first match wins** — subsequent rules are ignored for that connection
- Supports matching by: CIDR range, DNS name, `nodeSelector`, port number, and protocol (TCP/UDP/SCTP)
- Rule types: `Allow` or `Deny`
- Requires **OVN-Kubernetes** network plugin
- Only **cluster administrators** can create/edit/delete egress firewalls
- DNS names are polled based on TTL (default 30 minutes); DNS-based rules are recommended only for domains with **infrequent IP changes** due to race conditions
- **DNSNameResolver** CR (Tech Preview) provides improved DNS resolution and wildcard domain support
- Maximum **8,000 rules** per EgressFirewall object
- Violating restrictions results in a **broken egress firewall** where all external traffic is dropped

## Commands and Syntax

```bash
# List all egress firewalls across namespaces
oc get egressfirewall --all-namespaces

# View details of a specific egress firewall
oc describe egressfirewall <policy_name>

# Get egress firewall for a specific project
oc get -n <project> egressfirewall

# Export existing policy to YAML
oc get -n <project> egressfirewall <name> -o yaml > <filename>.yaml

# Create a new egress firewall
oc create -f <policy_name>.yaml -n <project>

# Update an existing egress firewall
oc replace -f <filename>.yaml

# Delete an egress firewall
oc delete -n <project> egressfirewall <name>

# Find API server IPs (needed for allow rules)
oc get ep kubernetes -n default
```

**Example EgressFirewall CR:**
```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
spec:
  egress:
  - type: Allow
    to:
      cidrSelector: 1.2.3.0/24
  - type: Deny
    to:
      cidrSelector: 0.0.0.0/0
```

**With ports:**
```yaml
  - type: Deny
    to:
      cidrSelector: 172.16.1.1/32
    ports:
    - port: 80
      protocol: TCP
    - port: 443
```

**With nodeSelector:**
```yaml
  - to:
      nodeSelector:
        matchLabels:
          region: east
    type: Allow
```

## Relationships

- **OVN-Kubernetes**: Egress firewall requires OVN-Kubernetes network plugin
- **NetworkPolicy**: Egress firewall controls traffic leaving the cluster; NetworkPolicy controls pod-to-pod traffic within the cluster
- **Routes**: Traffic going through routers bypasses egress firewall rules — users with Route CR permissions can bypass restrictions
- **Host networking**: Pods with host networking enabled are unaffected by egress firewall rules
- **CoreDNS**: DNS-based rules generally don't affect local DNS resolution, but external DNS servers need explicit allow rules
- **DNSNameResolver** (Tech Preview): Automatically created by OVN-Kubernetes cluster manager for DNS-based egress firewall rules
- **API Server access**: If deny-all (`0.0.0.0/0`) is used, API server IPs must be explicitly allowed

## Exam-Relevant Points

- Only **one** EgressFirewall CR allowed per project, and it **must be named `default`**
- Rules are processed **first-to-last, first match wins**
- Requires **OVN-Kubernetes** network plugin (not OpenShift SDN)
- Only **cluster administrators** can manage egress firewalls
- A deny rule for `0.0.0.0/0` **blocks API server access** — must add explicit allow rules for API server IPs
- Maximum of **8,000 rules** per project
- `cidrSelector` and `dnsName` **cannot be used in the same rule**
- If `port` is specified, `protocol` must also be specified
- Supported protocols: **TCP, UDP, SCTP**
- Route CR objects can **bypass** egress firewall rules
- Host-networked pods are **not affected** by egress firewall
- DNS name resolution has a default polling interval of **30 minutes**
- Broken egress firewall config causes **all external traffic to be dropped**
- Use `oc create` for new policies, `oc replace` for updates (not `oc apply`)

