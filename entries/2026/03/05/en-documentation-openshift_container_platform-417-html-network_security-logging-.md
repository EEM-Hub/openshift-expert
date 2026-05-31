---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security/logging-network-security
source: sources/en-documentation-openshift_container_platform-417-html-network_security-logging-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:41



## Overview

This page covers audit logging for network security in OpenShift Container Platform 4.17 using the OVN-Kubernetes network plugin. It explains how OVN access control lists (ACLs) generate audit logs for `NetworkPolicy`, `EgressFirewall`, `AdminNetworkPolicy` (ANP), and `BaselineAdminNetworkPolicy` (BANP) resources, including configuration options, log format, and per-policy annotation-based enablement.

## Key Concepts

- **Audit logging is OVN-Kubernetes only** — not available with other network plugins
- OVN-Kubernetes uses **OVN ACLs** to enforce network policies; audit logging exposes ACL hit events
- **Actions logged**: `allow` and `deny` for NetworkPolicy/EgressFirewall/BANP; `allow`, `deny`, and `pass` for ANP
- **`pass` action** is unique to AdminNetworkPolicy — it delegates evaluation to NetworkPolicy or BANP rules; standard NetworkPolicy does not support `pass`
- Audit logs are **always** saved to `/var/log/ovn/acl-audit-log.log` on each OVN-Kubernetes pod, regardless of additional destination configuration
- Logging is enabled **per namespace** (for NetworkPolicy/EgressFirewall) via the `k8s.ovn.org/acl-logging` annotation, or **per ANP/BANP CR** via the same annotation
- Log severity levels: `alert`, `warning`, `notice`, `info`, `debug`
- ACL logging is **limited to 60 characters** for ANP name fields; longer names get truncated
- Log format is **syslog-compatible** (RFC5424), default facility is `local0`

## Commands and Syntax

**Global audit logging configuration** (Network operator CR):
```yaml
apiVersion: operator.openshift.io/v1
kind: Network
metadata:
  name: cluster
spec:
  defaultNetwork:
    ovnKubernetesConfig:
      policyAuditConfig:
        destination: "null"       # null | libc | udp:<host>:<port> | unix:<file>
        maxFileSize: 50           # max log file size in bytes (default 50MB)
        rateLimit: 20             # max messages/sec/node
        syslogFacility: local0
        maxLogFiles: <integer>    # max retained log files
```

**Enable audit logging per namespace** (for NetworkPolicy/EgressFirewall):
```yaml
kind: Namespace
apiVersion: v1
metadata:
  name: example1
  annotations:
    k8s.ovn.org/acl-logging: |-
      {
        "deny": "info",
        "allow": "info"
      }
```

**Enable audit logging on AdminNetworkPolicy**:
```yaml
metadata:
  annotations:
    k8s.ovn.org/acl-logging: '{ "deny": "alert", "allow": "alert", "pass": "warning" }'
```

**Enable audit logging on BaselineAdminNetworkPolicy**:
```yaml
metadata:
  annotations:
    k8s.ovn.org/acl-logging: '{ "deny": "alert", "allow": "alert" }'
```

**Log message format**:
```
<timestamp>|<message_serial>|acl_log(ovn_pinctrl0)|<severity>|name="<acl_name>", verdict="<verdict>", severity="<severity>", direction="<direction>": <flow>
```

- **ACL name prefixes**: `NP:` (NetworkPolicy), `ANP:` (AdminNetworkPolicy), `BANP:` (BaselineAdminNetworkPolicy)
- **verdict**: `allow` or `drop`
- **direction**: `to-lport` (ingress to pod) or `from-lport` (egress from pod)
- **flow**: OpenFlow-format packet info (proto, MACs, IPs, ports, TCP flags, TTL, etc.)

## Relationships

- **OVN-Kubernetes network plugin** — audit logging is exclusive to this plugin
- **NetworkPolicy / EgressFirewall** — audit logging enabled via namespace annotation
- **AdminNetworkPolicy (ANP)** — cluster-scoped, supports `allow`/`deny`/`pass` actions; annotation on the ANP CR itself
- **BaselineAdminNetworkPolicy (BANP)** — cluster-scoped fallback policy; supports `allow`/`deny` (no `pass`); annotation on the BANP CR
- **Network operator CR** (`operator.openshift.io/v1 Network`) — controls global audit config (rate limit, destination, file size)
- Log destinations can integrate with **syslog servers**, **journald** (libc), or **Unix domain sockets**

## Exam-Relevant Points

- Audit logging **only works with OVN-Kubernetes** — not available with other CNI plugins
- The annotation key for enabling audit logging is **`k8s.ovn.org/acl-logging`** — used on namespaces (for NetworkPolicy) or directly on ANP/BANP CRs
- Default rate limit is **20 messages/second/node**; default max file size is **50 MB**; default destination is **`null`** (no additional target beyond the local log file)
- Logs are always written to **`/var/log/ovn/acl-audit-log.log`** on each OVN-Kubernetes pod
- ANP supports three verdicts in logging: **allow, deny, pass**; NetworkPolicy supports only **allow and deny**
- The `pass` action on ANP delegates to NetworkPolicy or BANP for final evaluation
- Valid destination values: `null`, `libc`, `udp:<host>:<port>`, `unix:<file>`
- Severity levels for the annotation value: `alert`, `warning`, `notice`, `info`, `debug`
- ACL name in logs is limited to **60 characters** — long ANP names will be truncated
- Log direction `to-lport` = ingress; `from-lport` = egress

