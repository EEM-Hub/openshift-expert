---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/kubernetes_nmstate/k8s-nmstate-troubleshooting-node-network
source: sources/en-documentation-openshift_container_platform-417-html-kubernetes_nmstate-k8s-nm.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:58

## Overview

This page covers troubleshooting Kubernetes NMState node network configuration in OpenShift Container Platform 4.17. It addresses two main scenarios: diagnosing and fixing incorrect NodeNetworkConfigurationPolicy (NNCP) configurations, and resolving DNS connectivity issues that arise when using NMState in disconnected environments.

## Key Concepts

- **Automatic rollback**: If a node network configuration fails, the policy is automatically rolled back. Failure triggers include: configuration cannot be applied, host loses default gateway connectivity, or host loses API server connectivity.
- **NodeNetworkConfigurationPolicy (NNCP)**: Cluster-wide resource that declares desired network state; shortname `nncp`.
- **NodeNetworkConfigurationEnactment (NNCE)**: Per-node resource showing the result of applying a policy; shortname `nnce`. Named as `<node-name>.<policy-name>`.
- **NodeNetworkState (NNS)**: Per-node resource showing the current network configuration; shortname `nns`.
- **FailedToConfigure**: Status indicating a policy could not be applied. Check enactments to determine if failure is cluster-wide (policy issue) or node-specific (node configuration issue).
- **Disconnected environment DNS issue**: NMState health checks probe `root-servers.net`; in disconnected environments, the DNS server must have an NS entry for this zone or health checks will fail.

## Commands and Syntax

```bash
# Check policy status
oc get nncp

# List all enactments (per-node policy results)
oc get nnce

# Get detailed failure message from an enactment
oc get nnce <node>.<policy> -o jsonpath='{.status.conditions[?(@.type=="Failing")].message}'

# View a node's current network state
oc get nns <node-name> -o yaml

# Edit a policy in-place to fix errors
oc edit nncp <policy-name>
```

**NNCP YAML structure** (Linux bridge example):
```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: ens01-bridge-testfail
spec:
  desiredState:
    interfaces:
      - name: br1
        type: linux-bridge
        state: up
        ipv4:
          dhcp: true
          enabled: true
        bridge:
          options:
            stp:
              enabled: false
          port:
            - name: ens1
```

**DNS fix for disconnected environments (bind9)**:
```bash
cat >> /etc/named.conf <<EOF
zone "root-servers.net" IN {
    type master;
    file "named.localhost";
};
EOF
systemctl restart named
```

**DNS fix for disconnected environments (dnsmasq)**:
```bash
echo 'server=/root-servers.net/<DNS_server_IP>' > /etc/dnsmasq.d/delegate-root-servers.net.conf
systemctl restart dnsmasq
```

## Relationships

- **Kubernetes NMState Operator**: This troubleshooting guide assumes the operator is installed and NNCP/NNCE/NNS resources are available.
- **Node networking**: Directly relates to host-level network interfaces (bridges, bonds, VLANs) managed declaratively.
- **Disconnected/air-gapped installs**: The DNS `root-servers.net` issue is specific to environments without internet access.
- **OpenShift Virtualization**: Linux bridge configuration via NMState is a common pattern for VM network attachment.

## Exam-Relevant Points

- NMState **automatically rolls back** failed configurations — no manual intervention needed for rollback itself.
- Three conditions trigger automatic rollback: failed apply, lost default gateway, lost API server connection.
- **Troubleshooting flow**: `oc get nncp` (policy status) → `oc get nnce` (per-node status) → inspect failing enactment with jsonpath → `oc get nns` (actual node state) → `oc edit nncp` (fix policy).
- If all enactments fail → problem is likely in the **policy**. If only some fail → problem is likely **node-specific**.
- The `jsonpath` filter `'{.status.conditions[?(@.type=="Failing")].message}'` extracts the error message from an enactment.
- In disconnected environments, NMState health checks require DNS to resolve `root-servers.net` — configure your DNS server (bind9 or dnsmasq) to handle this zone.
- Resource shortnames: `nncp` (policy), `nnce` (enactment), `nns` (state).

