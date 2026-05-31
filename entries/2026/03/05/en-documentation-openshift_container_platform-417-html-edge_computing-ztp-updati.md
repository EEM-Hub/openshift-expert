---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-updating-gitops
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-updati.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:10

## Overview
This page describes the process for updating GitOps Zero Touch Provisioning (ZTP) infrastructure on an OpenShift Container Platform hub cluster. GitOps ZTP can be updated independently from the hub cluster, RHACM, and managed clusters. The update process is designed to avoid impact on already-deployed managed clusters by labeling them, stopping ArgoCD applications, installing new tooling, and carefully rolling out configuration changes.

## Key Concepts
- **GitOps ZTP** can be updated independently of the hub cluster, RHACM, and managed OpenShift clusters
- **`PolicyGenTemplate` CRs are deprecated** — replaced by RHACM `PolicyGenerator` CRs
- The **`ztp-done` label** protects existing managed clusters from being affected during the upgrade (clusters provisioned with TALM get this label automatically)
- **Non-cascaded delete** of the `clusters` app preserves generated resources; **cascaded delete** of the `policies` app removes old policies
- After upgrade, changed policies appear as `Non-Compliant` in `inform` mode — they are **not automatically pushed** to managed clusters
- **`ClusterGroupUpgrade` CRs** (via TALM) are used to deliberately roll out policy changes to managed clusters
- All `PolicyGenerator` files must be in a **Namespace prefixed with `ztp`**
- The `ztp-site-generate` container image (`registry.redhat.io/openshift4/ztp-site-generate-rhel8:v4.17`) provides reference CRs and deployment patches
- The `multicluster-operators-subscription` image version **must match the RHACM version** (RHEL 8 for RHACM 2.8-2.9, RHEL 9 for RHACM 2.10+)

## Commands and Syntax

**Extract ZTP container contents:**
```bash
mkdir -p ./update
podman run --log-driver=none --rm registry.redhat.io/openshift4/ztp-site-generate-rhel8:v4.17 extract /home/ztp --tar | tar x -C ./update
```

**Label existing clusters with `ztp-done`:**
```bash
oc get managedcluster -l 'local-cluster!=true'
oc label managedcluster -l 'local-cluster!=true' ztp-done=
```

**Stop existing ArgoCD applications:**
```bash
# Non-cascaded delete for clusters app (preserves resources)
oc delete -f update/argocd/deployment/clusters-app.yaml

# Cascaded delete for policies app (removes old policies)
oc patch -f policies-app.yaml -p '{"metadata": {"finalizers": ["resources-finalizer.argocd.argoproj.io"]}}' --type merge
oc delete -f update/argocd/deployment/policies-app.yaml
```

**Patch ArgoCD and apply new deployment:**
```bash
oc patch argocd openshift-gitops -n openshift-gitops --type=merge \
  --patch-file out/argocd/deployment/argocd-openshift-gitops-patch.json

oc patch multiclusterengines.multicluster.openshift.io multiclusterengine --type=merge \
  --patch-file out/argocd/deployment/disable-cluster-proxy-addon.json

oc apply -k out/argocd/deployment
```

**Update AgentServiceConfig for ISO images:**
```yaml
apiVersion: agent-install.openshift.io/v1beta1
kind: AgentServiceConfig
metadata:
  name: agent
spec:
  osImages:
    - cpuArchitecture: x86_64
      openshiftVersion: "4.17"
      rootFSUrl: https://<host>/<path>/rhcos-live-rootfs.x86_64.img
      url: https://<host>/<path>/rhcos-live.x86_64.iso
```

**Kustomization file structure for PolicyGenerator:**
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
generators:
  - site1.yaml
  - site2.yaml
resources:
  - common-ns.yaml
  - site1-ns.yaml
```

## Relationships
- **RHACM / PolicyGenerator** — replaces deprecated PolicyGenTemplate for policy management
- **TALM (Topology Aware Lifecycle Manager)** — controls rollout of policy changes to managed clusters via `ClusterGroupUpgrade` CRs
- **ArgoCD / OpenShift GitOps** — orchestrates GitOps ZTP; patched during upgrade with new plugin
- **Assisted Service / AgentServiceConfig** — provides ISO images for cluster provisioning
- **MCE (Multicluster Engine)** — provides the `multicluster-operators-subscription` image; `cluster-proxy-addon` should be disabled
- **SiteConfig CRs** — define cluster configurations; must be in `kustomization.yaml` generator sections

## Exam-Relevant Points
- GitOps ZTP is updated **independently** from hub cluster, RHACM, and managed clusters
- The `ztp-done` label **must be applied to all existing clusters** before upgrading (except TALM-provisioned clusters which get it automatically)
- `clusters` app uses **non-cascaded delete** (preserves resources); `policies` app uses **cascaded delete** (removes old policies)
- `PolicyGenTemplate` is **deprecated** in favor of `PolicyGenerator`
- All `PolicyGenerator` CRs must be in namespaces **prefixed with `ztp`**
- `pre-sync.yaml` and `post-sync.yaml` are **no longer required** from OCP 4.10+
- After upgrade, policies are in **`inform` mode** — not pushed automatically; require `ClusterGroupUpgrade` CRs via TALM
- The `multicluster-operators-subscription` image must **match the RHACM version** (RHEL 9 base from MCE 2.10+)
- The extracted `update/` directory contains four key subdirectories: `extra-manifest`, `source-crs`, `argocd/deployment`, `argocd/example`

