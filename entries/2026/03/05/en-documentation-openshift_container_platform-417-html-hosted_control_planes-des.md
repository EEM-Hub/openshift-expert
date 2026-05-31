---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/destroying-a-hosted-cluster
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-des.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:25

## Overview
This page covers the procedures for destroying hosted clusters across all supported infrastructure platforms in OpenShift Container Platform 4.17. It details platform-specific CLI commands and web console steps for tearing down hosted control plane clusters on AWS, bare metal, OpenShift Virtualization, IBM Z, IBM Power, and non-bare-metal agent machines.

## Key Concepts
- Destroying a hosted cluster involves two distinct resources: the **managed cluster resource** (on multicluster engine Operator) and the **hosted cluster with its backend resources**
- On AWS and OpenShift Virtualization, you must delete the managed cluster resource *first* (`oc delete managedcluster`) before destroying the hosted cluster itself
- On bare metal, if you created the cluster without `--render` and `--render-sensitive` flags, backend resources must be removed **manually**
- On IBM Z (KVM), scaling the NodePool to 0 detaches compute nodes automatically; for **z/VM and LPAR**, compute nodes must be deleted manually
- After compute nodes detach from an IBM Z hosted cluster, agent status changes to `auto-assign`
- The `--cluster-grace-period` flag (e.g., `20m0s`) controls how long to wait for complete destruction on IBM Power

## Commands and Syntax

**AWS:**
```bash
oc delete managedcluster <hosted_cluster_name>

hcp destroy cluster aws \
  --name <hosted_cluster_name> \
  --infra-id <infra_id> \
  --role-arn <arn_role> \
  --sts-creds <path_to_sts_credential_file> \
  --base-domain <basedomain>

# Refresh expired STS credentials:
aws sts get-session-token --output json > sts-creds.json
```

**Bare metal (CLI):**
```bash
oc delete -f <hosted_cluster_config>.yaml
```

**OpenShift Virtualization:**
```bash
oc delete managedcluster <hosted_cluster_name>
hcp destroy cluster kubevirt --name <hosted_cluster_name>
```

**IBM Z (x86 bare metal with IBM Z compute):**
```bash
oc -n <namespace> scale nodepool <nodepool_name> --replicas 0
oc --kubeconfig <hosted_cluster_name>.kubeconfig get nodes
oc --kubeconfig <hosted_cluster_name>.kubeconfig delete node <compute_node_name>  # if stuck
oc -n <hosted_control_plane_namespace> delete agent <agent_name>
hcp destroy cluster agent --name <hosted_cluster_name> --namespace <namespace>
```

**IBM Power:**
```bash
hcp destroy cluster agent \
  --name=<hosted_cluster_name> \
  --namespace=<hosted_cluster_namespace> \
  --cluster-grace-period <duration>
```

**Non-bare-metal agent machines:**
```bash
hcp destroy cluster agent --name <hosted_cluster_name>
```

**Web console (bare metal and non-bare-metal agents):**
Infrastructure → Clusters → select cluster → Actions → Destroy clusters

## Relationships
- **Multicluster engine Operator**: manages the managed cluster resource that must be deleted as part of cleanup on AWS and OpenShift Virtualization
- **AWS STS credentials**: required for AWS cluster destruction; ties into IAM role and session token management
- **Agent-based installs**: IBM Z, IBM Power, and non-bare-metal agent platforms all use `hcp destroy cluster agent`
- **NodePool scaling**: IBM Z destruction requires scaling NodePool to 0 before cluster removal, connecting to NodePool lifecycle management
- **Hosted control planes (HCP)**: this is the teardown counterpart to the hosted cluster creation workflows covered in earlier chapters

## Exam-Relevant Points
- The `hcp destroy cluster` subcommand varies by platform: `aws`, `kubevirt`, or `agent`
- AWS destruction requires five parameters: `--name`, `--infra-id`, `--role-arn`, `--sts-creds`, `--base-domain`
- On AWS and OpenShift Virtualization, you must delete the managed cluster resource **before** destroying the hosted cluster
- Bare metal clusters created without `--render`/`--render-sensitive` flags require **manual** backend resource cleanup
- IBM Z on z/VM and LPAR requires manual compute node deletion (auto-detach only works with KVM in 4.17)
- The `--cluster-grace-period` flag is used with IBM Power to specify destruction timeout
- Web console destruction is available for bare metal and non-bare-metal agent platforms (Infrastructure → Clusters → Actions → Destroy clusters)

