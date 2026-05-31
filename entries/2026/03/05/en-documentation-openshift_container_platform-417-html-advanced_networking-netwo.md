---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/advanced_networking/network-bonding-considerations
source: sources/en-documentation-openshift_container_platform-417-html-advanced_networking-netwo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:17

## Overview
Network bonding (link aggregation) in OpenShift Container Platform combines multiple physical network interfaces into a single logical interface for fault tolerance and load balancing. OpenShift supports two bonding types: Open vSwitch (OVS) bonding and kernel bonding, each with different modes, capabilities, and configuration approaches.

## Key Concepts
- **Network bonding / link aggregation**: Combining multiple NICs into one logical interface for redundancy and/or load balancing
- **OVS bonding**: Uses Open vSwitch to create bonds; MAC address management is centralized at the OVS bridge level; physical MAC addresses do not handle traffic directly
- **OVS `active-backup` mode**: One active port handles traffic; standby ports monitor link status and take over on failure; all ports share the same MAC address
- **OVS `balance-slb` mode**: Source load balancing across multiple physical interfaces without requiring switch-side negotiation; balances only across different MAC/VLAN combinations
- **Limitation of balance-slb**: All OVN-Kubernetes pod traffic uses the same MAC and VLAN, so pod traffic **cannot** be load-balanced across interfaces — balance-slb is useful for VM workloads with different MACs
- **OVS bridge architecture**: `br-ex` receives VM traffic → patch ports connect to `br-phy` → `br-phy` controls the SLB bond → physical NICs (e.g., `eno0`, `eno1`)
- **Kernel bonding**: Built-in Linux kernel feature; bond interfaces exist **outside** the bridge data path; default if no OVS bonds are configured; less customizable than OVS bonding
- **Kernel bonding `fail_over_mac`**: Only value `0` (`none`) is supported by Red Hat — all interfaces share the bond's MAC. Values `1` (`active`) and `2` (`follow`) are **not supported**

## Commands and Syntax

**NMState config for OVS balance-slb bond** (key fragment):
```yaml
- name: br-phy
  type: ovs-bridge
  state: up
  bridge:
    allow-extra-patch-ports: true
    port:
      - name: patch-phy-to-ex
      - name: ovs-bond
        link-aggregation:
          mode: balance-slb
          port:
            - name: enp2s0
            - name: enp3s0
```

**Base64-encode NMState config for MachineConfig embedding:**
```bash
base64 -w0 <nmstate_configuration>.yml
```

**MachineConfig manifest to apply bonding config:**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: master
  name: 10-br-ex-master
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,<base64_encoded_nmstate_configuration>
        mode: 0644
        overwrite: true
        path: /etc/nmstate/openshift/cluster.yml
```

**Procedure summary:**
1. Define network interfaces in `install-config.yaml` under `networkConfig`
2. Create NMState `NodeNetworkConfigurationPolicy` with bridge/bond definitions
3. Base64-encode the NMState config
4. Embed in `MachineConfig` manifests for `master` and/or `worker` roles
5. Save manifests to `<installation_directory>/manifests`; MCO applies via rolling update

## Relationships
- **OVN-Kubernetes CNI plugin**: OVS bonding integrates natively with it
- **NMState operator**: Used to define network interface configurations (`NodeNetworkConfigurationPolicy`)
- **MachineConfig / MCO**: Delivers bonding configuration to nodes via Ignition
- **NetworkAttachmentDefinition (NAD)**: VMs connect to localnet NADs to access physical networks through the bonded interfaces
- **install-config.yaml**: Network interfaces must be defined here for bare-metal hosts
- **br-ex bridge**: Central OVS bridge in OVN-Kubernetes networking; bonding extends its connectivity via `br-phy`

## Exam-Relevant Points
- OVS bonding supports two modes: **`active-backup`** and **`balance-slb`**
- `balance-slb` does **not** load-balance OVN-Kubernetes pod traffic (same MAC/VLAN) — it benefits **VM workloads** with distinct MACs
- Kernel bonding only supports `fail_over_mac=0` (`none`); values `1` and `2` are **unsupported**
- Kernel bonding is the **default** when no OVS bonds are configured
- OVS manages MAC addresses at the **bridge level**, not at individual physical interfaces
- The NMState config is base64-encoded and delivered via **MachineConfig** at path `/etc/nmstate/openshift/cluster.yml`
- The `br-phy` bridge acts as the **SLB bond controller**; patch ports connect `br-ex` to `br-phy`
- MTU must be **manually set** on bond ports for `br-ex`

