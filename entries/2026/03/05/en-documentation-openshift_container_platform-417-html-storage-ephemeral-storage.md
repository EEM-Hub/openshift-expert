---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/ephemeral-storage-csi-vol-detach-non-graceful-shutdown
source: sources/en-documentation-openshift_container_platform-417-html-storage-ephemeral-storage.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:55

## Overview
This page describes how OpenShift handles volume detachment when a node shuts down non-gracefully (i.e., without the kubelet detecting the shutdown). It explains how to manually apply an `out-of-service` taint to a failed node so that persistent volumes automatically detach and can be reattached to other nodes.

## Key Concepts
- **Graceful shutdown**: kubelet detects upcoming shutdown via the node shutdown manager and Inhibitor Locks mechanism on Linux
- **Non-graceful shutdown**: kubelet does not detect the shutdown — caused by hardware/system failures, missing Inhibitor Locks triggers, or misconfigured `shutdownGracePeriod` / `shutdownGracePeriodCriticalPods` settings
- **out-of-service taint**: a manually applied taint (`node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`) that signals the cluster to detach volumes from the tainted node
- Applying this taint **deletes all pods** on the node, including evicting statefulset-backed pods so replacements are created on other nodes
- Volumes detach only after the taint is applied — they can then be attached to a different node
- **The taint must only be applied after confirming the node is fully shut down** — applying it to a running node risks filesystem corruption

## Commands and Syntax

Check node status:
```bash
oc get node <node_name>
```

Apply the out-of-service taint:
```bash
oc adm taint node <node_name> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
```

Remove the taint after the node restarts:
```bash
oc adm taint node <node_name> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute-
```

Resulting node spec:
```yaml
spec:
  taints:
  - effect: NoExecute
    key: node.kubernetes.io/out-of-service
    value: nodeshutdown
```

**Full procedure**: detect unhealthy node → confirm shutdown → apply taint → volumes detach → restart node → remove taint.

## Relationships
- **CSI drivers**: this feature works with CSI-backed persistent volumes to enable automatic detachment
- **Node taints and tolerations**: uses the standard Kubernetes taint mechanism (`NoExecute` effect)
- **StatefulSets**: tainted node causes statefulset pods to be evicted and rescheduled, which is critical for stateful workloads needing volume reattachment
- **Kubelet shutdown manager**: the graceful path relies on `shutdownGracePeriod` and `shutdownGracePeriodCriticalPods` configuration; misconfiguration leads to the non-graceful scenario
- **Persistent storage / PV lifecycle**: relates to volume attach/detach lifecycle and multi-attach prevention

## Exam-Relevant Points
- The taint key is `node.kubernetes.io/out-of-service` with value `nodeshutdown` and effect `NoExecute`
- **Never apply the out-of-service taint to a node that is still running** — filesystem corruption can result
- The taint must be **manually** applied; it is not automatic
- Applying the taint evicts **all** pods from the node, not just the ones using volumes
- The taint must be **removed** after the node is restarted
- Requires **cluster-admin** privileges
- Non-graceful shutdown can occur due to misconfigured `shutdownGracePeriod` and `shutdownGracePeriodCriticalPods`

