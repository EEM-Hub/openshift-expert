---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/advanced_networking/changing-cluster-network-mtu
source: sources/en-documentation-openshift_container_platform-417-html-advanced_networking-chang.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:17

## Overview
This page describes how to change the maximum transmission unit (MTU) for an OpenShift Container Platform cluster network after installation. The process is disruptive, requiring multiple rolling reboots of all cluster nodes, and is only supported with the OVN-Kubernetes network plugin. The migration involves a multi-step process: initiating the migration via CNO configuration, updating hardware MTU on nodes, and finalizing the migration.

## Key Concepts
- **Hardware MTU** vs **Cluster Network MTU**: The cluster network MTU is always less than the hardware MTU to account for overlay overhead. For OVN-Kubernetes, the overhead is **100 bytes**.
- MTU is auto-detected during installation from the primary network interface; post-install changes follow a migration workflow.
- **Only OVN-Kubernetes** supports changing the MTU value post-installation.
- If nodes have different MTU values, the cluster network MTU must be set to the **lowest node MTU minus the overlay overhead** (e.g., nodes with 9001 and 1500 → cluster MTU = 1400).
- The migration requires **at least two rolling reboots** of all nodes (one to prepare, one to finalize).
- You **cannot roll back** MTU during migration, only after migration completes.
- The Machine Config Operator (MCO) reboots **one node per pool at a time** by default.
- Use `ip -d link` to verify the maximum MTU (`maxmtu`) accepted by a network interface.

## Commands and Syntax

**Check current cluster MTU:**
```bash
oc describe network.config cluster
```

**Find primary network interface on a node:**
```bash
oc debug node/<node_name> -- chroot /host nmcli -g connection.interface-name c show ovs-if-phys0
```

**Begin MTU migration (patch CNO):**
```bash
oc patch Network.operator.openshift.io cluster --type=merge --patch \
  '{"spec": { "migration": { "mtu": { "network": { "from": <overlay_from>, "to": <overlay_to> } , "machine": { "to" : <machine_to> } } } } }'
```
- `<overlay_from>`: current cluster network MTU
- `<overlay_to>`: target cluster network MTU (must be `<machine_to>` minus 100 for OVN-Kubernetes)
- `<machine_to>`: target hardware MTU

**Check machine config pool status:**
```bash
oc get machineconfigpools
# Success: UPDATED=true, UPDATING=false, DEGRADED=false
```

**Verify node machine config state:**
```bash
oc describe node | egrep "hostname|machineconfig"
```

**Finalize MTU migration:**
```bash
oc patch Network.operator.openshift.io cluster --type=merge --patch \
  '{"spec": { "migration": null, "defaultNetwork":{ "ovnKubernetesConfig": { "mtu": <mtu> }}}}'
```

**Verify node interface MTU after migration:**
```bash
oc adm node-logs <node> -u ovs-configuration | grep configure-ovs.sh | grep mtu | grep <interface> | head -1
```

**DHCP MTU configuration (dnsmasq):**
```
dhcp-option-force=26,<mtu>
```

**NetworkManager conf.d file format:**
```ini
[connection-<interface>-mtu]
match-device=interface-name:<interface>
ethernet.mtu=<mtu>
```

**Butane config** creates MachineConfig objects that place the NetworkManager MTU config at `/etc/NetworkManager/conf.d/99-<interface>-mtu.conf` with separate configs for `master` and `worker` roles.

## Relationships
- **Cluster Network Operator (CNO)**: Validates migration parameters and writes temporary network configuration.
- **Machine Config Operator (MCO)**: Performs rolling reboots during migration steps; applies MachineConfig objects.
- **OVN-Kubernetes**: The only supported network plugin for MTU changes; has 100-byte overlay overhead.
- **Butane**: Used to generate MachineConfig YAML from `.bu` config files for NetworkManager settings.
- **NetworkManager**: Manages interface-level MTU on RHCOS nodes.
- Related to bare-metal/PXE installation networking, DHCP configuration, and jumbo frame support on switches/hypervisors.

## Exam-Relevant Points
- OVN-Kubernetes overlay overhead is exactly **100 bytes** — cluster MTU = hardware MTU - 100.
- Only **OVN-Kubernetes** supports post-install MTU changes (not OpenShift SDN).
- The migration is a **3-phase process**: (1) patch CNO with migration spec, (2) update hardware MTU on nodes, (3) finalize by setting `spec.migration` to `null` and updating `ovnKubernetesConfig.mtu`.
- The command to check current MTU is `oc describe network.config cluster`.
- The `Network.operator.openshift.io` resource (not `network.config`) is patched for migration.
- MCO updates **one machine per pool at a time** by default.
- Successful node update: `UPDATED=true`, `UPDATING=false`, `DEGRADED=false`.
- Node readiness is confirmed when `currentConfig` equals `desiredConfig` and state is `Done`.
- Three methods for hardware MTU: NetworkManager connection profile (default), DHCP, kernel command line/PXE.
- With mixed-MTU nodes, always use the **lowest** MTU minus overhead.

