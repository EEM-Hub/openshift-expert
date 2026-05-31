---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-advanced-install-ztp
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-advanc.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:04

## Overview
This page covers advanced configuration of managed clusters using `SiteConfig` custom resources (CRs) in the GitOps Zero Touch Provisioning (ZTP) pipeline. It explains how to include custom installation manifests, filter which CRs are applied during installation, and delete/reprovision nodes — all driven declaratively through Git repositories managed by Argo CD.

## Key Concepts
- **SiteConfig CR** — A `ran.openshift.io/v1` custom resource that defines cluster installation parameters and controls which manifests are applied during provisioning.
- **Extra manifests** — Additional CRs (e.g., `MachineConfig`) injected into the cluster installation phase for efficiency.
- **`extraManifests.searchPaths`** — Replaces the deprecated `extraManifestPath`; specifies directories to search for extra manifest CRs. When defined, the pipeline does **not** fetch manifests from the `ztp-site-generate` container.
- **Filtering** — Controls which CRs from `/source-crs/extra-manifest` are applied:
  - `inclusionDefault: include` (default) — apply all, then selectively exclude.
  - `inclusionDefault: exclude` — apply none, then selectively include.
- **CR suppression** — The `crSuppression` field on a node prevents generation of specific CRs (e.g., `BareMetalHost`) to trigger deprovisioning.
- **Node deletion annotation** — `bmac.agent-install.openshift.io/remove-agent-and-node-on-delete=true` on `BareMetalHost` ensures both the Agent and node are cleaned up on deletion.

## Commands and Syntax

**Directory structure for custom manifests:**
```
siteconfig/
├── site1-sno-du.yaml
├── extra-manifest/
└── custom-manifest/
    └── 01-example-machine-config.yaml
```

**SiteConfig with searchPaths (preferred over deprecated extraManifestPath):**
```yaml
clusters:
- clusterName: "example-sno"
  networkType: "OVNKubernetes"
  extraManifests:
    searchPaths:
      - extra-manifest/
      - custom-manifest/
```

**Filtering — exclude a specific CR:**
```yaml
extraManifests:
  filter:
    exclude:
      - 03-sctp-machine-config-worker.yaml
```

**Filtering — exclude all defaults, include only custom:**
```yaml
extraManifests:
  filter:
    inclusionDefault: exclude
    include:
      - custom-sctp-machine-config-worker.yaml
```

**Node deletion via SiteConfig:**
```yaml
nodes:
- hostname: node6
  role: "worker"
  crAnnotations:
    add:
      BareMetalHost:
        bmac.agent-install.openshift.io/remove-agent-and-node-on-delete: "true"
```

**Suppress BareMetalHost to trigger deprovisioning:**
```yaml
nodes:
- hostName: node6
  role: "worker"
  crSuppression:
    - BareMetalHost
```

**Verify annotation:**
```bash
oc get bmh -n <namespace> <bmh-object> -ojsonpath='{.metadata}' | jq -r '.annotations["bmac.agent-install.openshift.io/remove-agent-and-node-on-delete"]'
```

**Verify deletion:**
```bash
oc get bmh -n <cluster-ns>
oc get agent -n <cluster-ns>
oc get nodes
```

## Relationships
- **GitOps ZTP pipeline** — SiteConfig is a core input to the ZTP workflow; it drives Argo CD–based cluster provisioning.
- **Argo CD** — The Git repo containing SiteConfig CRs must be an Argo CD source repository; changes trigger sync.
- **ztp-site-generate container** — Default extra manifests originate here; best practice is to extract them to Git.
- **BareMetalHost / Agent CRs** — SiteConfig controls their lifecycle for bare-metal node provisioning and deprovisioning.
- **MachineConfig** — Common extra manifest type applied at install time for node-level configuration.
- **Hub/spoke architecture** — SiteConfig lives on the hub cluster; it provisions and manages spoke (managed) clusters.

## Exam-Relevant Points
- `extraManifests.searchPaths` **supersedes** the deprecated `extraManifestPath` (since 4.14). If both are set, `searchPaths` wins.
- When `searchPaths` is defined, the pipeline **stops fetching** manifests from the `ztp-site-generate` container automatically.
- `inclusionDefault` has two values: `include` (default) and `exclude`. Know which direction the filter works.
- To delete a node via SiteConfig: first annotate with `remove-agent-and-node-on-delete=true`, then add `crSuppression: [BareMetalHost]`, wait for deprovisioning, then verify both `bmh` and `agent` are gone.
- To **reprovision** a deleted node: remove the suppression changes from SiteConfig and push — the pipeline regenerates the `BareMetalHost` CR and re-installs.
- Secrets should **not** be deleted until ArgoCD completes its resynchronization after node cleanup.
- Including `MachineConfig` CRs at install time (via extra manifests) is more efficient than applying them post-install.

