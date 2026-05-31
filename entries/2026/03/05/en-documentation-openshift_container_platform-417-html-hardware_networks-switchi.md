---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks/switching-bf2-nic-dpu
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks-switchi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:21



## Overview

This page describes the procedure for switching an NVIDIA Bluefield-2 network device from data processing unit (DPU) mode to network interface controller (NIC) mode in OpenShift Container Platform 4.17. The process involves the SR-IOV Network Operator, MachineConfigPools, and MachineConfig resources to automate the mode switch across compute nodes.

## Key Concepts

- **Bluefield-2** is an NVIDIA SmartNIC/DPU that can operate in two modes: DPU mode and NIC mode
- **DPU mode** offloads infrastructure tasks to the Bluefield-2 card; **NIC mode** treats it as a standard network interface controller
- **Only DPU → NIC switching is supported**; switching from NIC back to DPU mode is unsupported
- The switch is performed via a systemd service (`dpu-switch.service`) deployed through a MachineConfig
- The MachineConfig executes a script inside the `sriov-network-config-daemon` container to perform the actual mode switch
- A node reboot is required after the switch; the systemd unit triggers `shutdown -r now` if the switch script succeeds
- A hardware restart may also be required depending on the Bluefield-2 firmware version

## Commands and Syntax

**Label compute nodes for SR-IOV:**
```bash
oc label node <node_name> node-role.kubernetes.io/sriov=
```

**Create MachineConfigPool (`sriov`):**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: sriov
spec:
  machineConfigSelector:
    matchExpressions:
    - {key: machineconfiguration.openshift.io/role, operator: In, values: [worker,sriov]}
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/sriov: ""
```

**MachineConfig for mode switch (`99-bf2-dpu`):**
- Deploys a script at `/etc/default/switch_in_sriov_config_daemon.sh`
- Creates a `dpu-switch.service` systemd unit that runs the switch script targeting NIC mode
- Optional: specify a PCI address for multi-device hosts: `switch_in_sriov_config_daemon.sh nic 0000:5e:00.0`
- Default behavior selects the first device; if multiple devices exist, PCI address **must** be specified
- PCI address must be the same across all nodes being switched

## Relationships

- **SR-IOV Network Operator**: Must be installed before performing this procedure; the switch script runs inside its config daemon container
- **MachineConfig / MachineConfigPool**: Standard OCP mechanisms used to deploy the switch automation to targeted nodes
- **Hardware Networks**: This topic falls under the broader hardware networking category in OCP
- **Node labeling**: Uses the `node-role.kubernetes.io/sriov=` label to target specific compute nodes via MachineConfigPool

## Exam-Relevant Points

- Switching Bluefield-2 from DPU to NIC requires the **SR-IOV Network Operator** to be installed first
- The switch is **one-way only** (DPU → NIC); NIC → DPU is not supported
- The procedure uses a **MachineConfigPool** with label `node-role.kubernetes.io/sriov` to target nodes
- Bluefield-2 firmware must be updated to the **latest version** before switching
- If multiple Bluefield-2 devices exist on a node, the **PCI address must be explicitly specified** and must be consistent across all switching nodes
- Nodes will **automatically reboot** after the mode switch; an additional **hardware restart** may be needed depending on firmware

