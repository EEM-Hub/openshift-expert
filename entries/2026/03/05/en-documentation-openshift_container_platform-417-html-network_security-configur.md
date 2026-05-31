---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security/configuring-ipsec-ovn
source: sources/en-documentation-openshift_container_platform-417-html-network_security-configur.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:40

Here is the structured summary:

---

## Overview

OpenShift Container Platform supports IPsec encryption for both internal pod-to-pod traffic between nodes (using Transport mode on the OVN-Kubernetes cluster network) and external traffic between pods and IPsec endpoints outside the cluster. IPsec is disabled by default and can be enabled during or after cluster installation. It uses libreswan for negotiation and X.509 certificates managed by the Cluster Network Operator (CNO) for pod-to-pod encryption, while external traffic requires user-supplied PKCS#12 certificates.

## Key Concepts

- **IPsec is disabled by default** — must be explicitly enabled via `networks.operator.openshift.io` CR
- **Three modes of operation:**
  - **Disabled** (default) — no encryption
  - **Full** — pod-to-pod encryption + optional external traffic encryption
  - **External** — only external traffic encryption (no pod-to-pod)
- **Transport mode** is used for pod-to-pod (not Tunnel mode)
- **Encryption cipher:** AES-GCM-16-256 (ICV=16 bytes, key length=256 bits)
- **Certificate management:** CNO generates self-signed X.509 CA (valid 10 years); node certs valid 5 years, auto-rotated after 4.5 years
- **MTU reduction:** Must reduce cluster MTU by **46 bytes** for ESP header overhead
- **Traffic encrypted (pod-to-pod):** pods on different nodes; host-network pod to cluster-network pod
- **Traffic NOT encrypted:** same-node pods; both on host network; cluster-network pod to host-network pod
- **Network ports required:** UDP 500 (IKE), UDP 4500 (NAT-T), ESP protocol
- **Support limitations:**
  - IBM Cloud: NAT-T only (no ESP)
  - Hosted control planes: IPsec not supported at all
  - RHEL compute nodes: not supported (libreswan incompatibility, OCPBUGS-53316)
  - ESP hardware offloading: not supported on OVS-attached interfaces
  - External traffic: no IPv6; cert CNs must not start with `ovs_`
  - External traffic platforms: bare metal, Google Cloud, RHOSP, VMware vSphere only

## Commands and Syntax

### Enable IPsec
```bash
oc patch networks.operator.openshift.io cluster --type=merge -p \
  '{"spec":{"defaultNetwork":{"ovnKubernetesConfig":{"ipsecConfig":{"mode":"<Full|External>"}}}}}'
```

### Verify IPsec enabled
```bash
oc get pods -n openshift-ovn-kubernetes -l=app=ovnkube-node
oc -n openshift-ovn-kubernetes rsh ovnkube-node-<XXXXX> ovn-nbctl --no-leader-only get nb_global . ipsec
# Returns "true" if enabled
```

### Disable IPsec
```bash
oc patch networks.operator.openshift.io cluster --type=merge -p \
  '{"spec":{"defaultNetwork":{"ovnKubernetesConfig":{"ipsecConfig":{"mode":"Disabled"}}}}}'
```

### External traffic prerequisites
- `routingViaHost=true` in `ovnKubernetesConfig.gatewayConfig`
- NMState Operator installed
- Butane tool installed

### External traffic configuration
1. Create `NodeNetworkConfigurationPolicy` with `type: ipsec` and libreswan parameters (`left`, `right`, `leftcert`, `rightsubnet`, `ikev2: insist`)
2. Import PKCS#12 certs into NSS database via `pk12util` and `certutil`
3. Create Butane configs for master/worker → convert to MachineConfigs → `oc apply`

### Verify MachineConfig rollout
```bash
oc get mcp   # UPDATED=true, UPDATING=false, DEGRADED=false
oc get mc | grep ipsec
```

### Remove external IPsec tunnel
- `NodeNetworkConfigurationPolicy` with interface state `absent`

## Relationships

- **OVN-Kubernetes:** IPsec is implemented within the OVN-Kubernetes network plugin
- **CNO:** Manages IPsec config and auto-generates/rotates certificates for pod-to-pod
- **MCO:** Applies IPsec MachineConfigs, reboots nodes one-by-one per pool
- **NMState Operator:** Required for external IPsec (`NodeNetworkConfigurationPolicy`)
- **Butane:** Creates MachineConfig resources for certificate import into NSS
- **MachineConfigPools:** Can be paused during upgrades to combine CNO+MCO reboots into a single reboot

## Exam-Relevant Points

- IPsec **disabled by default**; three modes: Disabled, Full, External
- Pod-to-pod uses **Transport mode** only (Tunnel mode not supported for pod-to-pod)
- Cipher: **AES-GCM-16-256**
- Must reduce MTU by **46 bytes** for ESP header
- CA valid **10 years**; node certs valid **5 years**, rotated at **4.5 years**
- Same-node pod traffic is **never encrypted** by IPsec
- **UDP 500** (IKE) and **UDP 4500** (NAT-T) plus ESP must be allowed
- **Not supported** on hosted control planes or RHEL compute nodes
- External IPsec requires: NMState Operator, Butane, `routingViaHost=true`, PKCS#12 certs
- IBM Cloud: **NAT-T only** (no ESP)
- Upgrade tip: Pause `MachineConfigPools` before upgrade, unpause after, to avoid double node reboot
- Verification command: `ovn-nbctl get nb_global . ipsec` → should return `true`
- MCO reboots nodes **one at a time** per pool by default

