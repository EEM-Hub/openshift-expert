---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/api_overview/editing-kubelet-log-level-verbosity
source: sources/en-documentation-openshift_container_platform-417-html-api_overview-editing-kube.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:20

## Overview
This page covers how to modify kubelet log verbosity levels in OpenShift Container Platform for troubleshooting node issues. It describes both temporary (one-time) and persistent methods for changing log levels, explains the meaning of each verbosity level, and provides commands for gathering kubelet logs from cluster nodes.

## Key Concepts
- **Kubelet log verbosity** is controlled via the `KUBELET_LOG_LEVEL` environment variable, configured through systemd drop-in files
- The **default log level is 2**, which provides useful steady-state information and is the recommended default
- Log levels **0–4 are debug-level**; levels **5–8 are trace-level**
- Systemd drop-in files use numeric ordering — `30-logging.conf` overrides `20-logging.conf`
- **One-time changes** are made directly on the node and don't survive reboots
- **Persistent changes** use a `MachineConfig` object, which survives reboots and is managed by the Machine Config Operator

## Commands and Syntax

**One-time kubelet log level change (via debug node):**
```bash
oc debug node/<node>
chroot /host
systemctl cat kubelet                    # check current log level
echo -e "[Service]\nEnvironment=\"KUBELET_LOG_LEVEL=8\"" > /etc/systemd/system/kubelet.service.d/30-logging.conf
systemctl daemon-reload
systemctl restart kubelet
```

**Revert one-time change:**
```bash
rm -f /etc/systemd/system/kubelet.service.d/30-logging.conf
systemctl daemon-reload
systemctl restart kubelet
```

**Persistent log level via MachineConfig:**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: master
  name: 99-master-kubelet-loglevel
spec:
  config:
    ignition:
      version: 3.2.0
    systemd:
      units:
        - name: kubelet.service
          enabled: true
          dropins:
            - name: 30-logging.conf
              contents: |
                [Service]
                Environment="KUBELET_LOG_LEVEL=2"
```

**Gathering logs:**
```bash
oc adm node-logs --role master -u kubelet    # master kubelet logs
oc adm node-logs --role worker -u kubelet    # worker kubelet logs
journalctl -b -f -u kubelet.service          # from inside the node
sudo tail -f /var/log/containers/*           # container logs on node
# All nodes at once:
for n in $(oc get node --no-headers | awk '{print $1}'); do oc adm node-logs $n | gzip > $n.log.gz; done
```

## Relationships
- **MachineConfig / Machine Config Operator (MCO)**: Persistent log level changes are applied through MachineConfig objects, which the MCO rolls out to nodes
- **`oc debug node`**: The primary mechanism for accessing node internals for one-time troubleshooting
- **systemd**: Kubelet runs as a systemd service; log level is configured via systemd drop-in files
- **`oc adm node-logs`**: The cluster-external way to retrieve node-level service logs without SSH
- **Ignition**: MachineConfig uses Ignition spec (v3.2.0) to define systemd unit drop-ins

## Exam-Relevant Points
- The default kubelet log level is **2** (`KUBELET_LOG_LEVEL=2`)
- Log levels 0–4 = debug; 5–8 = trace
- One-time log changes go in `/etc/systemd/system/kubelet.service.d/30-logging.conf` and require `systemctl daemon-reload && systemctl restart kubelet`
- `oc adm node-logs --role <role> -u kubelet` gathers kubelet logs by node role without needing SSH
- Persistent changes require a **MachineConfig** with the `machineconfiguration.openshift.io/role` label targeting the correct pool (master/worker)
- `oc debug node/<node>` followed by `chroot /host` is the standard way to access a node's filesystem for troubleshooting

