---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/monitoring
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-monitoring.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:18

## Overview

This page covers monitoring capabilities for OpenShift Virtualization in OCP 4.17, including the cluster checkup framework for automated testing (network latency, DPDK, storage), Prometheus queries for virtual resource metrics, custom VM metrics via node-exporter, VM health checks (probes and watchdog), and runbooks for diagnosing alerts.

## Key Concepts

- **Cluster Checkup Framework**: Automated test workloads using native Kubernetes resources (ServiceAccount, Role, RoleBinding, ConfigMap, Job) to verify cluster functionality. **Technology Preview** — not supported for production use.
- **Three predefined checkup types**:
  - **Latency checkup**: Measures network connectivity and latency between two VMs on a secondary network interface using `ping`
  - **DPDK checkup**: Verifies VMs can run Data Plane Development Kit workloads with zero packet loss (requires `HyperConverged` CR with `spec.featureGates.deployKubeSecondaryDNS: true`)
  - **Storage checkup**: Validates cluster storage is optimally configured for OpenShift Virtualization
- **Prometheus queries** available for: vCPU metrics, network metrics, storage metrics, guest memory swapping, and live migration progress
- **VM health checks**: Readiness probes, liveness probes, guest agent ping probes, and watchdog devices
- **Custom VM metrics**: Exposed via `node-exporter` service deployed as a DaemonSet inside VMs
- **Runbooks**: Diagnostic procedures triggered by OpenShift Virtualization alerts
- **skipTeardown**: Storage checkup option (`Never` default, `onfailure` to retain resources for troubleshooting)
- **kiagnose**: The framework label used for checkup types (e.g., `kiagnose/checkup-type: kubevirt-vm-latency`)

## Commands and Syntax

**Latency checkup (CLI)**:
```bash
# Apply RBAC
oc apply -n <namespace> -f <latency_sa_roles_rolebinding>.yaml

# Apply config map
oc apply -n <namespace> -f <latency_config_map>.yaml

# Run the job
oc apply -n <namespace> -f <latency_job>.yaml

# Wait for completion
oc wait job kubevirt-vm-latency-checkup -n <namespace> --for condition=complete --timeout 6m

# Review results
oc get configmap kubevirt-vm-latency-checkup-config -n <namespace> -o yaml

# View logs on failure
oc logs job.batch/kubevirt-vm-latency-checkup -n <namespace>

# Cleanup
oc delete job -n <namespace> kubevirt-vm-latency-checkup
oc delete config-map -n <namespace> kubevirt-vm-latency-checkup-config
```

**Key ConfigMap parameters (latency)**:
- `spec.param.networkAttachmentDefinitionName` — required
- `spec.param.maxDesiredLatencyMilliseconds` — optional, fails checkup if exceeded
- `spec.param.sampleDurationSeconds` — optional
- `spec.param.sourceNode` / `spec.param.targetNode` — optional, must be specified together

**Storage checkup** requires `cluster-reader` ClusterRoleBinding for the service account. Uses image `quay.io/kiagnose/kubevirt-storage-checkup:main`.

**DPDK checkup** uses image `registry.redhat.io/container-native-virtualization/kubevirt-dpdk-checkup-rhel9:v4.17.0` and requires `NetworkAttachmentDefinition` with SR-IOV.

**Prometheus queries (examples)**:
```promql
# vCPU wait (scheduling latency)
kubevirt_vmi_vcpu_wait_seconds_total

# Network traffic bytes
kubevirt_vmi_network_traffic_bytes_total

# Storage IOPS (read)
kubevirt_vmi_storage_iops_read_total

# Live migration data remaining
kubevirt_vmi_migration_data_remaining_bytes
```

**VM health checks** — configured in `VirtualMachine` spec under `spec.template.spec`:
```yaml
readinessProbe:
  httpGet:
    port: 1500
  initialDelaySeconds: 120
  periodSeconds: 20
  failureThreshold: 3
  timeoutSeconds: 10
```

**Watchdog device**:
```yaml
spec:
  template:
    spec:
      domain:
        devices:
          watchdog:
            name: <watchdog>
            i6300esb:
              action: "poweroff"  # reset, shutdown, or poweroff
```
Requires `watchdog` package installed inside the VM with `systemctl enable --now watchdog.service`.

## Relationships

- **Networking**: Latency checkups require `NetworkAttachmentDefinition` and bridge interfaces on cluster nodes; DPDK checkups require SR-IOV
- **Storage**: Storage checkups validate StorageClass configuration and test DataVolume creation, live migration, and hot-plug operations via CDI
- **HyperConverged CR**: DPDK checkup requires `deployKubeSecondaryDNS` feature gate enabled
- **Prometheus/Monitoring Stack**: VM metrics integrate with the OCP monitoring stack; custom metrics use `node-exporter` with `ServiceMonitor`
- **RBAC**: Each checkup type requires specific ServiceAccount, Role, and RoleBinding configurations
- **VM Lifecycle**: Health probes (readiness/liveness) affect VM availability in Services; watchdog controls VM behavior on guest OS hang

## Exam-Relevant Points

- The cluster checkup framework is **Technology Preview** in OCP 4.17
- Latency checkup requires a **bridge interface** on cluster nodes before running; without it, VMs won't start and the job fails
- Latency checkup requires at least **two worker nodes** and a configured `NetworkAttachmentDefinition`
- Storage checkup service account needs **`cluster-reader` ClusterRoleBinding** (cluster-scoped, not namespace-scoped)
- Checkup results are stored **in the same ConfigMap** used for input (status fields are appended)
- The `maxDesiredLatencyMilliseconds` parameter causes the checkup to **fail** if exceeded (not just warn)
- Watchdog device type is `i6300esb` with actions: `poweroff`, `reset`, or `shutdown`
- Guest agent ping probe uses `spec.template.spec.readinessProbe.guestAgentPing` — requires QEMU guest agent running in the VM
- `node-exporter` for custom VM metrics runs as a **DaemonSet** inside the VM, not on the host
- Latency results are reported in **nanoseconds** (e.g., `status.result.avgLatencyNanoSec`)
- DPDK checkup verifies **zero packet loss** capability
- `skipTeardown: onfailure` retains storage checkup resources for troubleshooting

