---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/high-availability-for-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-hig.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:26

## Overview
This page covers high availability (HA) strategies for hosted control planes in OpenShift Container Platform 4.17, focusing on etcd cluster recovery, backup/restore procedures for both on-premise and AWS environments, and disaster recovery processes. The key architectural principle is that the control plane is decoupled from the data plane, so management cluster failures do not necessarily impact workloads.

## Key Concepts
- **Control plane / data plane decoupling**: In hosted control planes, workloads continue running even when the management cluster control plane fails — only the API becomes unavailable when both the control plane and worker nodes fail simultaneously.
- **etcd in hosted clusters**: Runs as a 3-node StatefulSet with each pod having its own PVC for data storage.
- **Pause reconciliation**: Before performing backup/restore operations, you must pause hosted cluster reconciliation using `spec.pausedUntil: "true"` and resume it afterward with `"null"`.
- **etcd snapshot**: The primary mechanism for backup — taken via `etcdctl snapshot save` and restored via `etcdutl snapshot restore`.
- **Secret encryption key**: Must be saved alongside etcd snapshots to enable restoration on a new cluster (`spec.secretEncryption.aescbc`).
- **API downtime**: Taking an etcd snapshot on AWS requires API downtime (stopping kube-apiserver, openshift-apiserver, openshift-oauth-apiserver).
- **Disaster recovery**: Involves restoring a hosted cluster from a previous working state, including the HostedCluster and NodePool CRs, and the etcd snapshot.

## Commands and Syntax

**Check etcd health:**
```bash
oc rsh -n openshift-etcd -c etcd <etcd_pod_name>
etcdctl endpoint status -w table
```

**Check/recover failing etcd pods:**
```bash
oc get pods -l app=etcd -n openshift-etcd
oc delete pods etcd-2 -n openshift-etcd   # delete failing pod; it auto-recreates
```

**Pause/resume hosted cluster reconciliation:**
```bash
# Pause
oc patch -n ${HOSTED_CLUSTER_NAMESPACE} hostedclusters/${CLUSTER_NAME} \
  -p '{"spec":{"pausedUntil":"true"}}' --type=merge

# Resume
oc patch -n ${HOSTED_CLUSTER_NAMESPACE} hostedclusters/${CLUSTER_NAME} \
  -p '{"spec":{"pausedUntil":"null"}}' --type=merge
```

**Take etcd snapshot (on-premise):**
```bash
oc exec -n ${CONTROL_PLANE_NAMESPACE} -c etcd -t ${ETCD_POD} -- \
  env ETCDCTL_API=3 /usr/bin/etcdctl \
  --cacert /etc/etcd/tls/etcd-ca/ca.crt \
  --cert /etc/etcd/tls/client/etcd-client.crt \
  --key /etc/etcd/tls/client/etcd-client.key \
  --endpoints=https://localhost:2379 \
  snapshot save /var/lib/snapshot.db
```

**Restore etcd snapshot:**
```bash
oc scale -n ${CONTROL_PLANE_NAMESPACE} statefulset/etcd --replicas=0
oc delete -n ${CONTROL_PLANE_NAMESPACE} pvc/data-etcd-1 pvc/data-etcd-2
# Create data access pod, copy snapshot in, then:
etcdutl snapshot restore /var/lib/restored.snap.db \
  --data-dir=/var/lib/data --skip-hash-check \
  --name etcd-0 --initial-cluster-token=etcd-cluster \
  --initial-cluster etcd-0=https://etcd-0.etcd-discovery.${CONTROL_PLANE_NAMESPACE}.svc:2380,...
# Scale back up:
oc scale -n ${CONTROL_PLANE_NAMESPACE} statefulset/etcd --replicas=3
```

**Force rollout of hosted cluster:**
```bash
oc annotate hostedcluster -n <ns> <name> \
  hypershift.openshift.io/restart-date=$(date --iso-8601=seconds)
```

**AWS: Stop etcd writers before snapshot:**
```bash
oc scale deployment -n <ns> --replicas=0 \
  kube-apiserver openshift-apiserver openshift-oauth-apiserver
```

**Save encryption key (for cross-cluster restore):**
```bash
oc get hostedcluster <name> -o=jsonpath='{.spec.secretEncryption.aescbc}'
oc get secret <name>-etcd-encryption-key -o=jsonpath='{.data.key}'
```

**Disaster recovery — restore HostedCluster:**
```bash
oc create -f <hosted_cluster_cr>.yaml
oc create -f <node_pool_cr>.yaml
# Then restore etcd snapshot into the new cluster's control plane namespace
```

## Relationships
- **etcd fundamentals**: Builds on general etcd operations (snapshot, restore, cluster membership) applied to the hosted control plane context.
- **Hosted control planes architecture**: Depends on understanding that HCP runs control planes as pods in a management cluster, with etcd as a StatefulSet.
- **PersistentVolumeClaims**: etcd data persistence relies on PVCs (`data-etcd-0`, `data-etcd-1`, `data-etcd-2`).
- **HyperShift operator**: The `hypershift.openshift.io/restart-date` annotation triggers rollouts; `pausedUntil` controls reconciliation.
- **AWS infrastructure**: AWS-specific procedures involve S3 for snapshot storage and use signature-based auth for uploads.
- **Secret encryption (AESCBC)**: Ties into cluster security — the encryption key must be preserved for cross-cluster restores.

## Exam-Relevant Points
- **Management cluster failure impact table**: Worker node failure, AZ failure, or control plane failure alone all leave both API and data plane *Available*. Only combined control plane + worker node failure makes the API *Not available* (data plane stays *Available*).
- **Failing etcd pods show `CrashLoopBackOff` or `Error` status** — recovery involves deleting the pod (it auto-recreates from the StatefulSet).
- **You must pause reconciliation before backup/restore** and resume it after.
- **On AWS, etcd snapshot requires API downtime** — you must scale down kube-apiserver, openshift-apiserver, and openshift-oauth-apiserver to 0 replicas first.
- **The control plane namespace follows the pattern**: `${HOSTED_CLUSTER_NAMESPACE}-${CLUSTER_NAME}` (e.g., `clusters-my-cluster`).
- **etcd runs as a 3-member StatefulSet** in hosted control planes, not as static pods on control plane nodes.
- **`etcdutl snapshot restore`** (not `etcdctl`) is used for restoring snapshots with `--skip-hash-check`.
- **The encryption secret must be saved separately** from the etcd snapshot for disaster recovery to a new cluster.
- **After restore, a manual rollout is required** using the `hypershift.openshift.io/restart-date` annotation, and the second/third etcd member PVCs must be deleted and recreated.

