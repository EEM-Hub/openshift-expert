---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-manual-install
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-manual.md
---
# Manually Installing a Single-Node OpenShift Cluster with GitOps ZTP

**Date:** 2026-03-05
**Time:** 14:06

Here are the structured study notes:

---

# Manually Installing a Single-Node OpenShift Cluster with GitOps ZTP

**Source:** OCP 4.17 Docs — Edge Computing, Chapter 5

## Overview
You can manually deploy a single managed single-node OpenShift (SNO) cluster using Red Hat Advanced Cluster Management (RHACM) and the assisted service. This manual approach uses the `ztp-site-generate` container to produce installation and configuration CRs from `SiteConfig` and `PolicyGenerator` templates. For deploying multiple clusters at scale, the automated `SiteConfig` method is preferred instead.

## Key Concepts
- **Day 0 CRs** — Installation-time custom resources generated from `SiteConfig` CR; includes AgentClusterInstall, BareMetalHost, ClusterDeployment, InfraEnv, ManagedCluster, NMStateConfig, MachineConfig, and Namespace resources.
- **Day 2 CRs** — Post-install configuration CRs generated from `PolicyGenerator` CRs; organized by common, group (du-sno, du-3node, du-standard), and site-specific policies.
- **`ztp-site-generate` container** (`registry.redhat.io/openshift4/ztp-site-generate-rhel8:v4.17`) — Contains the `generator` entrypoint that produces CRs from templates. Two modes: `generator install` (Day 0) and `generator config` (Day 2).
- **SiteConfig CR** (`ran.openshift.io/v1`) — Defines cluster topology, networking, BMC details, node configuration, and labels that map to policy binding rules.
- **PolicyGenerator CRs** — Define Day 2 configuration policies using ACM policy framework, organized hierarchically: common → group → site-specific.
- **Composable capabilities** — `installConfigOverrides` in SiteConfig can set `baselineCapabilitySet: "None"` with only required capabilities enabled (NodeTuning for 4.13+, OLM for 4.15+, Ingress for 4.16+).
- **cpuPartitioningMode: AllNodes** — Initiates workload partitioning at install time; specific CPU sets configured later via PolicyTemplate.
- **Cluster labels** — `common: true`, `group-du-sno: ""`, `sites: "example-sno"` map clusters to layered policy binding rules.
- **Two required secrets** — BMC credentials secret (Opaque type) and pull secret (`kubernetes.io/dockerconfigjson` type), both must be in the same namespace as the SiteConfig.
- **Discovery ISO kernel arguments** — Editable via `InfraEnv` resource `spec.kernelArguments` for environment-specific boot requirements.
- **extraManifests.searchPaths** — Points to a git directory with extra CRs to apply during installation, bypassing the default fetch from `ztp-site-generate` container.

## Commands and Syntax

### Extract reference CRs from container
```bash
mkdir -p ./out
podman run --log-driver=none --rm \
  registry.redhat.io/openshift4/ztp-site-generate-rhel8:v4.17 \
  extract /home/ztp --tar | tar x -C ./out
```

### Generate Day 0 installation CRs
```bash
mkdir -p ./site-install
podman run -it --rm \
  -v `pwd`/out/argocd/example/siteconfig:/resources:Z \
  -v `pwd`/site-install:/output:Z,U \
  registry.redhat.io/openshift4/ztp-site-generate-rhel8:v4.17 \
  generator install site-1-sno.yaml /output
```

### Generate only MachineConfig CRs (use `-E` flag)
```bash
podman run -it --rm \
  -v `pwd`/out/argocd/example/siteconfig:/resources:Z \
  -v `pwd`/site-machineconfig:/output:Z,U \
  registry.redhat.io/openshift4/ztp-site-generate-rhel8:v4.17 \
  generator install -E site-1-sno.yaml /output
```

### Generate Day 2 configuration CRs
```bash
mkdir -p ./ref
podman run -it --rm \
  -v `pwd`/out/argocd/example/acmpolicygenerator:/resources:Z \
  -v `pwd`/ref:/output:Z,U \
  registry.redhat.io/openshift4/ztp-site-generate-rhel8:v4.17 \
  generator config -N . /output
```

### Required Secrets
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: example-sno-bmc-secret
  namespace: example-sno  # Must match SiteConfig namespace
data:
  password: <base64_password>
  username: <base64_username>
type: Opaque
---
apiVersion: v1
kind: Secret
metadata:
  name: pull-secret
  namespace: example-sno  # Must match SiteConfig namespace
data:
  .dockerconfigjson: <base64_pull_secret>
type: kubernetes.io/dockerconfigjson
```

### SiteConfig key fields
```yaml
apiVersion: ran.openshift.io/v1
kind: SiteConfig
spec:
  baseDomain: "example.com"
  pullSecretRef:
    name: "assisted-deployment-pull-secret"
  clusterImageSetNameRef: "openshift-4.16"
  clusters:
    - clusterName: "example-sno"
      networkType: "OVNKubernetes"
      cpuPartitioningMode: AllNodes
      installConfigOverrides: |
        {"capabilities": {"baselineCapabilitySet": "None",
         "additionalEnabledCapabilities": ["NodeTuning","OperatorLifecycleManager","Ingress"]}}
      nodes:
        - hostName: "example-node1.example.com"
          role: "master"
          bmcAddress: "idrac-virtualmedia+https://..."
          bootMode: "UEFISecureBoot"
          rootDeviceHints:
            deviceName: "/dev/disk/by-path/..."
```

### Verify deployment
```bash
oc describe node example-node.example.com
```

## Relationships
- **RHACM / Assisted Service** — Hub cluster orchestrates SNO deployment via assisted installer
- **SiteConfig method** — For multi-cluster deployments, use the automated SiteConfig pipeline instead of manual CR generation
- **Workload partitioning** — `cpuPartitioningMode: AllNodes` set at install; CPU pinning configured via Day 2 PolicyTemplate
- **vDU requirements** — Target hosts must meet networking, firmware, and hardware requirements for vDU workloads
- **NMState** — Node network configuration defined inline in SiteConfig, generates NMStateConfig CR
- **Ignition** — `ignitionConfigOverride` enables disk partitioning (e.g., separate `/var/lib/containers` partition)
- **crun** — Strongly recommended for 4.13+ via extra manifests

## Exam-Relevant Points
- The `ztp-site-generate` container has two generator modes: `generator install` (Day 0) and `generator config` (Day 2)
- The `-E` flag generates **only** MachineConfig CRs from the SiteConfig
- BMC secret and pull secret must be in the **same namespace** as the SiteConfig CR
- `baselineCapabilitySet: "None"` disables all optional components; must explicitly enable NodeTuning (4.13+), OLM (4.15+), and Ingress (4.16+)
- `cpuPartitioningMode: AllNodes` must be set at install time — cannot be changed post-install
- `networkType: "OVNKubernetes"` is the expected CNI for SNO
- `bootMode: "UEFISecureBoot"` enables secure boot on the bare-metal host
- Cluster labels (`common`, `group-du-sno`, `sites`) control which PolicyGenerator policies bind to which clusters
- Day 0 CRs are applied to the hub cluster to trigger installation; Day 2 CRs are applied after installation completes
- For SNO with static IPs, the node-specific, API, and Ingress IPs should all be the **same address**

