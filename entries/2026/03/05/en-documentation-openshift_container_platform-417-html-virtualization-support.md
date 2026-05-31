---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/support
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-support.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:21

## Overview
This page covers the support and troubleshooting capabilities for OpenShift Virtualization (part of OpenShift Container Platform 4.17). It describes how to open support tickets, collect diagnostic data using the `must-gather` tool, monitor cluster and VM health via the web console, and troubleshoot using events, pod logs, and guest system logs.

## Key Concepts
- **must-gather tool**: Collects diagnostic information including resource definitions and service logs for OpenShift Virtualization. Uses a dedicated CNV image (`cnv-must-gather-rhel9`).
- **Prometheus**: Time-series database and rule evaluation engine for metrics; sends alerts to Alertmanager. Retention should be set to minimum 7 days for support data collection.
- **Alertmanager**: Handles alerts from Prometheus and sends them to external notification systems.
- **HyperConverged CR**: Central configuration resource (`kubevirt-hyperconverged` in `openshift-cnv` namespace) used to configure log verbosity, guest system log access, and other OpenShift Virtualization settings.
- **Log verbosity**: Configurable per-component (virtAPI, virtController, virtHandler, virtLauncher, virtOperator) via `spec.logVerbosityConfig` in the HyperConverged CR. Values range from 1–9 (higher = more detailed).
- **Guest system logs**: Serial console log access for VMs, disabled by default. Controlled cluster-wide via `spec.virtualMachineOptions.disableSerialConsoleLog` in the HyperConverged CR, or per-VM.
- **QEMU guest agent**: Should be installed on Linux and Windows VMs before collecting diagnostic data.
- **VirtIO drivers**: Must be installed on Windows VMs for proper diagnostics.
- **Instance types info**: Not collected by default with must-gather; requires `--instancetypes` flag.

## Commands and Syntax

**Basic must-gather for OpenShift Virtualization:**
```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.17.33 \
  -- /usr/bin/gather
```

**Collect all must-gather images at once:**
```bash
oc adm must-gather --all-images
```

**Detailed VM info for a specific VM:**
```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.17.33 \
  -- NS=mynamespace VM=my-vm /usr/bin/gather --vms_details
```

**Collect image/image-stream info:**
```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.17.33 \
  /usr/bin/gather --images
```

**Collect instance types info:**
```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.17.33 \
  /usr/bin/gather --instancetypes
```

**Control parallel processes (default 5):**
```bash
-- PROS=5 /usr/bin/gather
```

**View namespace events:**
```bash
oc get events -n <namespace>
```

**View resource events:**
```bash
oc describe <resource> <resource_name>
```

**List OpenShift Virtualization pods:**
```bash
oc get pods -n openshift-cnv
```

**View pod logs:**
```bash
oc logs -n openshift-cnv <pod_name>
# Use --previous for logs from last failed attempt
# Use -f for real-time log monitoring
```

**Edit HyperConverged CR for log verbosity:**
```bash
oc edit hyperconverged kubevirt-hyperconverged -n openshift-cnv
```

**Log verbosity config example:**
```yaml
spec:
  logVerbosityConfig:
    kubevirt:
      virtAPI: 5
      virtController: 4
      virtHandler: 3
      virtLauncher: 2
      virtOperator: 6
```

**Guest system log access (cluster-wide default):**
```yaml
spec:
  virtualMachineOptions:
    disableSerialConsoleLog: false  # false = enabled
```

## Relationships
- **Monitoring stack**: Prometheus and Alertmanager are part of the broader OCP monitoring stack; configuring them is a prerequisite for effective support data collection.
- **OpenShift Data Foundation**: May require separate must-gather collection if ODF is in use for VM storage.
- **QEMU guest agent & VirtIO drivers**: Prerequisites from the VM management domain that affect support data quality.
- **Web console monitoring**: Ties into the Virtualization Overview, Top consumers, and Migrations tabs for health monitoring.
- **LokiStack**: Aggregated log viewing for OpenShift Virtualization pods uses the LokiStack integration.
- **Key OpenShift Virtualization pods**: virt-api, virt-controller, virt-handler, virt-launcher, virt-operator — all run in the `openshift-cnv` namespace.

## Exam-Relevant Points
- The must-gather image for OpenShift Virtualization is `registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v<version>`.
- The `NS` environment variable is **mandatory** when using the `VM` variable with must-gather.
- Default parallel processes for must-gather is **5** (controlled by `PROS` variable).
- Log verbosity is set in the **HyperConverged CR** under `spec.logVerbosityConfig.kubevirt`, with values **1–9**.
- Guest system log access is **disabled by default** and controlled via `disableSerialConsoleLog` in the HyperConverged CR.
- Per-VM guest log settings **take precedence** over cluster-wide defaults.
- OpenShift Virtualization pods run in the **`openshift-cnv`** namespace.
- Prometheus retention should be set to **minimum 7 days** before collecting support data.
- Memory dumps should be collected from VMs **before** remediation attempts.
- `oc adm must-gather --all-images` collects data for **all Operators and products** on the cluster.
- Instance types information requires the explicit `--instancetypes` flag — it is **not collected by default**.
- Sensitive data should be sent via **SSH, not the serial console**, as serial console output is logged.

