---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/advanced_networking/using-ptp-hardware
source: sources/en-documentation-openshift_container_platform-417-html-advanced_networking-using.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:18

## Overview
This page covers Precision Time Protocol (PTP) hardware configuration in OpenShift Container Platform 4.17. It explains PTP concepts (grandmaster, boundary, and ordinary clocks), the linuxptp and gpsd software packages used for synchronization, how to install and configure the PTP Operator, and how to set up various clock configurations including grandmaster clocks with GNSS sources, boundary clocks, and dual/triple NIC setups for telco RAN deployments.

## Key Concepts
- **PTP (Precision Time Protocol)** provides sub-microsecond clock accuracy using hardware support, more accurate than NTP
- **Three PTP clock types**: Grandmaster (authoritative time source, syncs to GNSS), Boundary (relays timing between upstream/downstream), Ordinary (single-port, source or destination)
- **Best Master Clock (BMC) algorithm** automatically creates and updates the leader-follower clock hierarchy
- **linuxptp package** provides `ts2phc`, `ptp4l`, `phc2sys`, and `pmc` daemons
- **gpsd package** provides `ubxtool`, `gpspipe`, `gpsd` for GNSS clock synchronization
- **PTP Operator** discovers PTP-capable devices, manages linuxptp services, and provides clock event notifications
- PTP Operator works **only on bare-metal infrastructure**
- **NTP/chronyd must be disabled** before enabling PTP (use MachineConfig CR)
- GNSS timing supported **only with Intel E810 Westport Channel NICs**
- **DPLL (Digital Phase-Locked Loop)** synchronizes clock phases between PTP nodes
- **Leap seconds** can disrupt RAN networks if unhandled
- **Fast event notifications** use pub-sub REST API via `cloud-event-proxy` sidecar over HTTP
- **Dual-NIC** configurations: one NIC gets GNSS, second receives timing via SMA1 Tx/Rx connections
- **3-card NIC** grandmaster clocks supported for D-RAN configurations
- **Highly available boundary clocks** use dual NICs with A-BMCA algorithm (ITU-T G.8275.1) to maintain sync if one source fails
- UDP hardware timestamping doesn't work with OVN-Kubernetes on `br-ex` interface (migration concern from openshift-sdn)

## Commands and Syntax

**Install PTP Operator (CLI):**
```bash
# Create namespace
oc create -f ptp-namespace.yaml    # namespace: openshift-ptp

# Create OperatorGroup
oc create -f ptp-operatorgroup.yaml

# Subscribe
oc create -f ptp-sub.yaml          # channel: "stable", source: redhat-operators

# Verify
oc get csv -n openshift-ptp -o custom-columns=Name:.metadata.name,Phase:.status.phase
```

**Discover PTP devices:**
```bash
oc get NodePtpDevice -n openshift-ptp -o yaml
```

**Key CRDs:**
- `NodePtpDevice.ptp.openshift.io` — auto-created per node listing PTP-capable NICs
- `PtpConfig` — configures linuxptp services (ptp4l, phc2sys, ts2phc)

**PtpConfig CR structure (grandmaster example):**
```yaml
apiVersion: ptp.openshift.io/v1
kind: PtpConfig
metadata:
  name: grandmaster
  namespace: openshift-ptp
spec:
  profile:
    - name: "grandmaster"
      ptp4lOpts: "-2 --summary_interval -4"
      phc2sysOpts: -r -u 0 -m -N 8 -R 16 -s $iface_master -n 24
      ptpSchedulingPolicy: SCHED_FIFO
      ptpSchedulingPriority: 10
      plugins:
        e810:
          enableDefaultConfig: false
          settings:
            LocalMaxHoldoverOffSet: 1500
            LocalHoldoverTimeout: 14400
            MaxInSpecOffset: 1500
```

**Namespace YAML:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-ptp
  annotations:
    workload.openshift.io/allowed: management
  labels:
    name: openshift-ptp
    openshift.io/cluster-monitoring: "true"
```

## Relationships
- **PTP Operator** → installed via OLM (Subscription, OperatorGroup in `openshift-ptp` namespace)
- **MachineConfig** → used to disable chronyd before enabling PTP
- **OVN-Kubernetes** → migration from openshift-sdn affects UDP hardware timestamping on br-ex
- **Telco RAN / vRAN** → primary consumer of PTP; loss of sync can shut down radios
- **cloud-event-proxy sidecar** → delivers PTP fast event notifications to applications
- **Intel E810 NIC plugin** → hardware-specific configuration in PtpConfig CR
- **ITU-T G.8275.1** → standard for A-BMCA algorithm used in HA boundary clock leader selection

## Exam-Relevant Points
- PTP provides **sub-microsecond** accuracy with hardware support; more accurate than NTP
- PTP Operator runs **only on bare-metal** infrastructure
- **NTP must be disabled** (chronyd via MachineConfig) before enabling PTP
- GNSS sources require **Intel E810 Westport Channel NICs only**
- PTP Operator namespace is `openshift-ptp` with label `openshift.io/cluster-monitoring: "true"`
- The Operator auto-discovers PTP devices and creates `NodePtpDevice` CRs per node
- Three clock types: **Grandmaster** (GNSS-synced), **Boundary** (multi-port relay), **Ordinary** (single port)
- `ptp4l` implements boundary and ordinary clocks; `ts2phc` is used for grandmaster clock configs
- `phc2sys` synchronizes the **system clock to the PHC** on the NIC
- Fast event notifications use **pub-sub REST API** via `cloud-event-proxy` sidecar
- Dual-NIC boundary clocks provide **high availability** — node maintains sync if one timing source fails
- E810 NIC configuration uses a **plugin** stanza in the `PtpConfig` CR

