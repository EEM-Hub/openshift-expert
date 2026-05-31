---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/updating_clusters/preparing-to-update-a-cluster
source: sources/en-documentation-openshift_container_platform-417-html-updating_clusters-prepari.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:11

## Overview
This page covers the pre-update tasks that OpenShift Container Platform cluster administrators must complete before initiating a cluster update to version 4.17. It addresses conditional update risk assessment, etcd backup requirements, best practices for ensuring update success, and the specific procedures required for clusters using manually maintained cloud credentials via the Cloud Credential Operator (CCO).

## Key Concepts

- **Conditional updates**: Update targets available but not recommended due to known risks specific to your cluster. The CVO queries OSUS for update recommendations and evaluates risks against your cluster's characteristics.
- **Cluster Version Operator (CVO)**: Periodically queries the OpenShift Update Service (OSUS) for update recommendations; classifies targets as recommended or conditional.
- **OpenShift Update Service (OSUS)**: Provides update recommendations based on cluster characteristics and subscribed channel.
- **etcd backups**: Record cluster state and all resource objects; used only as a last resort in disaster recovery — **not a rollback mechanism**. Rolling back to a previous version is not supported.
- **`ClusterNotUpgradeable` alert**: Triggered when one or more Operators have not reported `Upgradeable: True` for more than an hour. Blocks minor version updates but generally not patch updates.
- **OpenShift SDN removal**: SDN network plugin is no longer supported in 4.17. Clusters **must migrate to OVN-Kubernetes** before upgrading to 4.17.
- **`maxUnavailable` default is `1`** for all machine config pools. Red Hat recommends not changing this, especially not setting it to `3` for the control plane pool.
- **PodDisruptionBudget (PDB)**: Must be configured so it does not prevent node draining during updates. Misconfigured PDBs can block cluster updates.
- **Cloud Credential Operator (CCO)**: Manages cloud provider credentials. Its `Upgradable` status defaults to `False` for clusters with manually maintained credentials.
- **CCO modes**: `Mint`, `Passthrough`, `Manual`, or default (`''` — mint or passthrough depending on install credentials).
- **`upgradeable-to` annotation**: Must be set on the `CloudCredential` resource to unblock minor version updates for manually maintained credential clusters.
- **`ccoctl` utility**: Used to configure and update cloud credentials for clusters using short-term credentials (AWS STS, GCP Workload Identity, Microsoft Entra Workload ID).

## Commands and Syntax

**Check CCO mode:**
```bash
oc get cloudcredentials cluster -o=jsonpath={.spec.credentialsMode}
```

**Check if root secret exists (AWS/GCP mint mode):**
```bash
oc get secret aws-creds -n=kube-system        # AWS
oc get secret gcp-credentials -n=kube-system   # GCP
```

**Check if cluster uses external credential management (manual mode):**
```bash
oc get authentication cluster \
  -o jsonpath --template='{ .spec.serviceAccountIssuer }'
```
- A cloud provider URL = short-term credentials via `ccoctl`
- Empty = manual mode without `ccoctl`

**Get available update pull specs:**
```bash
oc adm upgrade
```

**Extract CredentialsRequest CRs for new release:**
```bash
oc adm release extract --credentials-requests \
  --cloud=<platform> \
  --to=<output_dir> \
  <update_pull_spec>
```

**Set `upgradeable-to` annotation:**
```bash
oc annotate cloudcredential cluster \
  cloudcredential.openshift.io/upgradeable-to=<version>
```

## Relationships

- **Backup and Restore**: etcd backup/restore procedures are a prerequisite topic for update preparation.
- **Networking (OVN-Kubernetes)**: Migration from SDN to OVN-Kubernetes is a hard prerequisite for 4.17 updates.
- **Authentication and Authorization**: CCO mode, `serviceAccountIssuer`, and credential management tie into the authentication subsystem.
- **Cluster Operators**: The `Upgradeable` condition type across all Operators gates minor version updates.
- **Machine Config Operator**: `maxUnavailable` settings in machine config pools affect node update behavior.
- **Monitoring/Alerting**: Critical alerts (via Observe → Alerting) must be resolved before updating.

## Exam-Relevant Points

- **etcd restoration is NOT a rollback mechanism** — rolling back to a previous version is not supported.
- **OpenShift SDN must be migrated to OVN-Kubernetes before upgrading to 4.17** — the update is blocked otherwise.
- **`maxUnavailable` default is `1`** and should not be changed for the control plane pool.
- **Conditional updates** are available but not recommended; the CVO evaluates risks against cluster characteristics.
- **CCO `Upgradable` is `False` by default** for manually maintained credentials; z-stream updates are not blocked, but minor version updates are.
- **Platforms with no manual mode support** (RHOSP, vSphere) handle credential changes automatically — no `upgradeable-to` annotation needed.
- **IBM Cloud and Nutanix** always use `ccoctl`; **Azure Stack Hub** uses manual mode without `ccoctl`.
- **AWS, Azure (global), GCP** support multiple CCO modes — must determine the active mode before updating.
- The command `oc get cloudcredentials cluster -o=jsonpath={.spec.credentialsMode}` determines CCO mode.
- To check for short-term credential strategies, inspect `.spec.serviceAccountIssuer` on the `Authentication` object.
- **PodDisruptionBudget misconfiguration** can prevent nodes from draining during updates.
- Always choose update paths **recommended by OSUS** for safest updates.

