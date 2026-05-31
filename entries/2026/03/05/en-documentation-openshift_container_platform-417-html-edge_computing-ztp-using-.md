---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-using-hub-cluster-templates-pgt
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-using-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:10



## Overview

This page covers using RHACM hub cluster template functions within PolicyGenerator or PolicyGenTemplate custom resources (CRs) for GitOps Zero Touch Provisioning (ZTP) in OpenShift. Hub templates allow dynamic customization of configuration policies per target cluster, eliminating the need for separate per-site or per-group policies by pulling values from ConfigMap CRs at policy evaluation time.

## Key Concepts

- **Hub cluster templates** are evaluated on the RHACM hub cluster and dynamically inject cluster-specific values into policies using Go template syntax delimited by `{{hub ... hub}}`
- **PolicyGenTemplate is deprecated** — replaced by RHACM `PolicyGenerator` CRs with equivalent and improved functionality
- **Policy templates are namespace-scoped** — referenced objects (e.g., ConfigMaps) must be in the same namespace as the policy
- **ConfigMap CRs** store group and site configuration data that hub templates reference at policy evaluation time
- **ConfigMap size limit**: 1 MiB (Kubernetes limit), further reduced by `last-applied-configuration` annotation; use `argocd.argoproj.io/sync-options: Replace=true` to bypass the annotation limit
- **Cluster grouping**: Clusters are categorized by labels (e.g., hardware type, region/zone) enabling one policy to serve many clusters
- **ConfigMap changes are NOT automatically synced** to existing policies — manual sync is required

## Commands and Syntax

**Hub template functions:**
- `fromConfigMap "<namespace>" "<configmap-name>" "<key>"` — reads a value from a ConfigMap
- `.ManagedClusterName` — resolves to the target cluster's name (for site-specific values)
- `.ManagedClusterLabels` — map of managed cluster labels (for group-specific values); accessed via `index .ManagedClusterLabels "label-key"`
- `| toLiteral` — outputs the value as a literal (for arrays/objects stored as JSON strings)
- `| toInt` — converts string value to integer
- `printf` — Go format strings for constructing dynamic ConfigMap keys

**Apply cluster labels:**
```shell
oc patch managedclusters.cluster.open-cluster-management.io/du-sno-1-zone-1 \
  --type merge -p '{"metadata":{"labels":{"hardware-type": "hardware-type-1", "group-du-sno-zone": "zone-1"}}}'
```

**Sync ConfigMap changes to policies (two options):**
```shell
# Option 1: Delete and let ArgoCD recreate
oc delete policy <policy_name> -n <policy_namespace>

# Option 2: Trigger reprocessing via annotation
oc annotate policy <policy_name> -n <policy_namespace> \
  policy.open-cluster-management.io/trigger-update="1"
```

**ConfigMap structure pattern:**
- `group-hardware-types-configmap` — hardware-specific config (CPU pinning, hugepages, SR-IOV NIC names)
- `group-zones-configmap` — regional config (log forwarding endpoints)
- `site-data-configmap` — per-site config (VLAN IDs)

**Key naming convention in ConfigMaps:**
Keys are prefixed with the label value or cluster name, e.g., `hardware-type-1-cpu-isolated`, `du-sno-1-zone-1-sriov-network-vlan-1`

## Relationships

- **TALM (Topology Aware Lifecycle Manager)** — manages the policy lifecycle and supports hub templates
- **RHACM governance/policy framework** — hub templates are an RHACM feature used within configuration policies
- **GitOps ZTP** — hub templates are used within the ZTP pipeline managed by ArgoCD
- **PolicyGenerator vs PolicyGenTemplate** — PolicyGenerator is the replacement; both support hub templates with slightly different syntax
- **SR-IOV, PerformanceProfile, ClusterLogForwarder** — common Day-2 configurations parameterized via hub templates
- **ArgoCD** — monitors Git repos for PolicyGenerator/PolicyGenTemplate CRs and deploys resulting policies

## Exam-Relevant Points

- Hub template syntax uses `{{hub ... hub}}` delimiters (not standard Go `{{ }}`)
- `fromConfigMap` is the primary function for pulling values from ConfigMaps in hub templates
- Use `.ManagedClusterName` for site-specific values and `.ManagedClusterLabels` for group-specific values
- ConfigMaps must be in the **same namespace** as the generated policy
- `toLiteral` is required when the ConfigMap value is a JSON array/object that should be interpreted as YAML structure, not a string
- `toInt` is required when a string value from a ConfigMap must be an integer in the policy (e.g., VLAN IDs, hugepage counts)
- ConfigMap updates require **manual sync** — either delete the policy or use the `policy.open-cluster-management.io/trigger-update` annotation
- PolicyGenTemplate is **deprecated** in favor of PolicyGenerator
- The `argocd.argoproj.io/sync-options: Replace=true` annotation avoids the `last-applied-configuration` size limitation on large ConfigMaps

