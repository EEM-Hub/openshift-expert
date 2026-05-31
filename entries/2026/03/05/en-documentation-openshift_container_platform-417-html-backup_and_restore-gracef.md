---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/backup_and_restore/graceful-restart-cluster
source: sources/en-documentation-openshift_container_platform-417-html-backup_and_restore-gracef.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:30



## Overview
This page describes the procedure to gracefully restart an OpenShift Container Platform 4.17 cluster after it has been gracefully shut down. It covers powering on nodes, uncordoning them, approving pending CSRs, and verifying cluster health. It also notes conditions under which the cluster may fail to recover (etcd corruption, hardware failure, network issues) and points to the etcd restore procedure as a fallback.

## Key Concepts
- A graceful restart assumes a prior **graceful shutdown** was performed
- The cluster **may not recover** even after a graceful restart due to etcd data corruption, node hardware failure, or network connectivity issues
- **Control plane nodes must come up first**, then worker nodes
- Nodes are **cordoned** during shutdown and must be **uncordoned** during restart to become schedulable
- **Certificate Signing Requests (CSRs)** may be pending after restart and must be manually approved for nodes to reach `Ready` state
- If `admin.kubeconfig` is unavailable, the **`localhost-recovery.kubeconfig`** file on a control plane node can be used as an alternative
- Wait approximately **10 minutes** after starting machines before checking control plane node status
- Cluster health is verified by checking that all **ClusterOperators** are not degraded and all nodes are `Ready`

## Commands and Syntax

**Uncordon a specific node:**
```bash
oc adm uncordon <node>
```

**Check control plane node status:**
```bash
oc get nodes -l node-role.kubernetes.io/master
```

**Check worker node status:**
```bash
oc get nodes -l node-role.kubernetes.io/worker
```

**List pending CSRs:**
```bash
oc get csr
```

**Inspect a CSR:**
```bash
oc describe csr <csr_name>
```

**Approve a CSR:**
```bash
oc adm certificate approve <csr_name>
```

**Uncordon all nodes at once:**
```bash
for node in $(oc get nodes -o jsonpath='{.items[*].metadata.name}'); do echo ${node} ; oc adm uncordon ${node} ; done
```

**Verify cluster operators:**
```bash
oc get clusteroperators
```

**Verify all nodes:**
```bash
oc get nodes
```

## Relationships
- **Graceful shutdown** — this procedure is the counterpart; shutdown must precede restart
- **etcd backup and restore** — if restart fails, the fallback is restoring cluster state from an etcd backup
- **CSR approval** — ties into node certificate management and the kubelet certificate rotation mechanism
- **ClusterOperators** — post-restart health check relies on the ClusterOperator status framework (AVAILABLE, PROGRESSING, DEGRADED)
- **Node scheduling** — uses the cordon/uncordon mechanism shared with node maintenance workflows

## Exam-Relevant Points
- The restart order is: **control plane nodes first, then worker nodes**
- You must **uncordon** nodes after restart — they remain cordoned from the graceful shutdown
- If nodes are not `Ready`, check for **pending CSRs** and approve them with `oc adm certificate approve`
- The label selector for control plane nodes is `node-role.kubernetes.io/master`; for workers it is `node-role.kubernetes.io/worker`
- Use `oc get clusteroperators` to verify no operator has `DEGRADED=True` after restart
- The `localhost-recovery.kubeconfig` file is the alternative credential when `admin.kubeconfig` is unavailable
- If the cluster fails to recover, **restore from etcd backup** is the documented recovery path
- The `cluster-admin` role is required to perform this procedure

