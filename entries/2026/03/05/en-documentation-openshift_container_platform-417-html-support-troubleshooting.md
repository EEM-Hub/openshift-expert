---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/troubleshooting
source: sources/en-documentation-openshift_container_platform-417-html-support-troubleshooting.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:07

## Overview

This chapter covers troubleshooting OpenShift Container Platform 4.17 across the full lifecycle: installation failures (bootstrap, control plane, worker nodes), cluster operator issues, pod/container problems, networking, storage, node health, CRI-O runtime, and monitoring/logging. It provides systematic diagnostic procedures using `oc`, SSH, and `openshift-install` commands.

## Key Concepts

- **Installation proceeds through 12 stages**: Ignition creation → bootstrap boot → control plane fetch → etcd cluster formation → temporary control plane → production control plane handoff → bootstrap shutdown → worker setup → Operator installation → day-2 configuration
- **Two infrastructure modes**: Installer-Provisioned Infrastructure (IPI, recommended) vs User-Provisioned Infrastructure (UPI, requires manual load balancer, storage, DNS)
- **Ignition files expire after 24 hours** — installation must begin within that window
- **Bootstrap node** hosts temporary resources; `bootkube.service` etcd "connection refused" errors are **normal** until control plane nodes join
- **RHCOS nodes are immutable** — changes are applied via Operators, not SSH. SSH is a last resort when API/kubelet is down
- **CRI-O** is the container runtime on all nodes (not Docker)
- **OVN-Kubernetes** is the default SDN — check `openshift-ovn-kubernetes` namespace for network issues
- **Cluster Network Operator (CNO)** runs in `openshift-network-operator` namespace
- **`must-gather`** is the primary diagnostic data collection tool; can target specific Operators with `--image`
- **ClusterOperator conditions**: Available, Progressing, Degraded — check with `oc get clusteroperators`
- **Worker node not joining**: check CSRs (`oc get csr`), approve pending ones with `oc adm certificate approve <csr>`
- **kubeadmin password** location: `<install_directory>/auth/kubeadmin-password`
- Load balancer must proxy ports **6443** (API), **22623** (MCS), **80**, and **443**

## Commands and Syntax

### Installation & Bootstrap
```bash
# Set installer log level to debug
./openshift-install --dir <install_dir> wait-for bootstrap-complete --log-level debug

# Create Ignition configs (expire in 24h)
./openshift-install create ignition-configs --dir=./install_dir

# Monitor installation log
tail -f ~/<install_dir>/.openshift_install.log

# Monitor bootstrap
ssh core@<bootstrap_fqdn> journalctl -b -f -u bootkube.service

# Collect bootstrap container logs
ssh core@<bootstrap_fqdn> 'for pod in $(sudo podman ps -a -q); do sudo podman logs $pod; done'
```

### Node Diagnostics
```bash
# Node status and details
oc get nodes
oc describe node <node_name>

# Kubelet and CRI-O logs via oc
oc adm node-logs --role=master -u kubelet
oc adm node-logs --role=master -u crio

# Kubelet/CRI-O logs via SSH (when API is down)
ssh core@<node_fqdn> journalctl -b -f -u kubelet.service
ssh core@<node_fqdn> journalctl -b -f -u crio.service

# Log files from /var/log subdirectories
oc adm node-logs --role=master --path=openshift-apiserver
oc adm node-logs --role=master --path=openshift-apiserver/audit.log
```

### Cluster Operators & Networking
```bash
# Check cluster operators
oc get clusteroperators

# OVN-Kubernetes status
oc get daemonsets -n openshift-ovn-kubernetes
oc get pods -n openshift-ovn-kubernetes
oc logs <ovn-k_pod> -n openshift-ovn-kubernetes

# Network configuration
oc get network.config.openshift.io cluster -o yaml

# Network Operator
oc get pods -n openshift-network-operator
oc logs pod/<network_operator_pod> -n openshift-network-operator
```

### CSR Management (Worker Join Issues)
```bash
oc get csr
oc adm certificate approve <csr_name>
```

### Load Balancer Verification
```bash
# Check HAProxy status
ssh <user>@<lb> systemctl status haproxy

# Verify ports (RHEL 7+)
ssh <user>@<lb> ss -nltupe | grep -E ':80|:443|:6443|:22623'

# Verify wildcard DNS
dig <wildcard_fqdn> @<dns_server>
```

### Diagnostic Data Collection
```bash
# Standard must-gather
oc adm must-gather

# Operator-specific must-gather
oc adm must-gather --image=<operator_must_gather_image>

# Collect into specific directory
oc adm must-gather --dest-dir=<directory>
```

### Pod/Container Troubleshooting
```bash
oc get pods -n <namespace>
oc describe pod <pod> -n <namespace>
oc logs <pod> -n <namespace>
oc logs <pod> -c <container> -n <namespace>    # specific container
oc logs <pod> -p -n <namespace>                 # previous terminated container

# Access running container
oc exec -it <pod> -- /bin/bash

# Copy files from pod
oc cp <namespace>/<pod>:<path> <local_path>
```

## Relationships

- **Installation → Bootstrap → etcd → Control Plane → Workers → Operators**: linear dependency chain; failure at any stage blocks subsequent stages
- **Ignition configs** tie into Machine Config Operator for day-2 node management
- **OVN-Kubernetes / CNO** depend on proper network configuration in `install-config.yaml`
- **CRI-O** underpins all pod operations; CRI-O failures manifest as pod scheduling failures
- **ClusterOperators** depend on healthy control plane and networking; degraded operators often trace back to node or network issues
- **CSR approval** connects to Machine API and worker node lifecycle
- **`must-gather`** integrates with all Operators and produces `sosreport`-style diagnostics for Red Hat support

## Exam-Relevant Points

- **Ignition files are valid for 24 hours only** — installation must start within that window
- **Installation log levels**: `info` (default), `warn`, `error`, `debug` — set with `--log-level`
- **Required load balancer ports**: 6443 (Kubernetes API), 22623 (Machine Config Server), 80, 443
- **`bootkube.service` etcd connection refused errors are expected** during bootstrap and resolve once control plane nodes join
- **`oc adm node-logs --role=master -u kubelet`** is the preferred way to get node logs (over SSH)
- **`oc adm must-gather`** is the standard tool for collecting cluster diagnostic data for support cases
- **Pending CSRs must be approved** for worker nodes to join the cluster: `oc get csr` then `oc adm certificate approve`
- **`ss` replaces `netstat`** on RHEL 7+ (provided by `iproute` package)
- **SSH uses `core` user** on RHCOS nodes: `ssh core@<node>`
- **UPI requires manual provisioning** of load balancer, DNS, storage; default storage classes are NOT defined
- **Cloud provider integration cannot mix providers** — one provider per cluster only
- **12-stage installation sequence** — know the order (Ignition → bootstrap → etcd → temp control plane → production control plane → bootstrap teardown → workers → Operators)

