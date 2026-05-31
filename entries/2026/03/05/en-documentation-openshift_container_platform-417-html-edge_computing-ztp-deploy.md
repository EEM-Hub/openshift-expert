---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-deploying-far-edge-sites
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-deploy.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:04

## Overview
This page covers how to provision OpenShift Container Platform clusters at scale using Red Hat Advanced Cluster Management (RHACM), the assisted service, and GitOps Zero Touch Provisioning (ZTP). It details the end-to-end pipeline from creating secrets and SiteConfig CRs to automated cluster installation and configuration, including integration with the Topology Aware Lifecycle Manager (TALM) for orchestrated policy application. The approach supports single-node, three-node, and standard clusters, including disconnected environments.

## Key Concepts

- **GitOps ZTP** generates installation and configuration CRs from manifests stored in Git, applied to a centralized hub cluster
- **TALM (Topology Aware Lifecycle Manager)** orchestrates the application of configuration CRs to managed clusters in the correct order
- **Inform policies**: ZTP creates all policies with `remediation action: inform` by default — RHACM reports compliance but does not apply changes until TALM enforces them
- **ClusterGroupUpgrade CR**: Automatically created by TALM for any `ManagedCluster` without a `ztp-done` label; created in the `ztp-install` namespace with a 4-hour (240 min) timeout and pre-caching disabled
- **Wave annotations** (`ztp-deploy-wave`): Control the order policies are applied; all CRs in a policy must share the same wave value; fewer policies = faster deployment
- **Phase labels**: `ztp-running` applied when post-install config starts; replaced by `ztp-done` when all policies are compliant — do not manipulate `ztp-done` after initial install
- **SiteConfig CR** (`ran.openshift.io/v1`): Declarative definition of a cluster site including network, BMC, storage, and node configuration
- **PolicyGenTemplate CRs are deprecated** — replaced by `PolicyGenerator` CRs from RHACM
- **Discovery ISO**: Generated automatically and booted on target hosts; kernel arguments can be customized via `InfraEnv` CR's `spec.kernelArguments`
- **Linked CRs**: ClusterGroupUpgrade has owner reference to ManagedCluster — deleting ManagedCluster deletes associated ClusterGroupUpgrade
- **cpuPartitioningMode: AllNodes** initiates workload partitioning at install time
- **installConfigOverrides**: Used to configure composable capabilities (e.g., `baselineCapabilitySet: None` with specific `additionalEnabledCapabilities`)
- Secrets (BMC credentials and pull secret) must be in a namespace matching the cluster name from SiteConfig

## Commands and Syntax

**Create cluster namespace and secrets:**
```bash
export CLUSTERNS=example-sno
oc create namespace $CLUSTERNS
```

**BMC and pull secret CR:**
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
  namespace: example-sno
data:
  .dockerconfigjson: <base64_pull_secret>
type: kubernetes.io/dockerconfigjson
```

**InfraEnv kernel arguments (append only in 4.17):**
```yaml
spec:
  kernelArguments:
    - operation: append
      value: audit=0
    - operation: append
      value: trace=1
```

**Reference custom InfraEnv in SiteConfig:**
```yaml
clusters:
  crTemplates:
    InfraEnv: "InfraEnv-example.yaml"
```

**Check default wave values:**
```bash
grep -r "ztp-deploy-wave" out/source-crs
```

**Verify kernel args on target host:**
```bash
ssh -i /path/to/privatekey core@<host_name>
cat /proc/cmdline
```

**Key SiteConfig fields:**
- `spec.baseDomain`, `pullSecretRef`, `clusterImageSetNameRef`, `sshPublicKey`
- `clusters[].networkType: "OVNKubernetes"`, `clusterNetwork`, `serviceNetwork`, `machineNetwork`
- `nodes[].bmcAddress` (Redfish), `bmcCredentialsName`, `bootMACAddress`, `bootMode: "UEFISecureBoot"`
- `nodes[].rootDeviceHints.deviceName`, `ignitionConfigOverride` (disk partitioning)
- `nodes[].nodeNetwork` with NMState config for static IP

## Relationships

- **RHACM** → manages ManagedCluster CRs, binds policies, runs assisted service
- **ArgoCD/GitOps** → syncs SiteConfig and policy CRs from Git to hub cluster
- **TALM** → enforces inform policies in wave order, manages phase labels (`ztp-running`/`ztp-done`)
- **Assisted Service** → generates Discovery ISO, handles host discovery and OCP installation
- **SiteConfig** → references Secrets, InfraEnv, and PolicyGenerator/PolicyGenTemplate CRs
- **PolicyGenerator** (replaces PolicyGenTemplate) → generates RHACM policies with wave annotations
- **ClusterGroupUpgrade** → links to ManagedCluster via owner reference; orchestrates policy rollout
- Related topics: SR-IOV, PTP, performance profiles, workload partitioning, vDU configuration, disconnected installations

## Exam-Relevant Points

- ZTP policies default to **inform** remediation action — TALM enforces them, not RHACM directly
- ClusterGroupUpgrade is auto-created in the **`ztp-install` namespace** with **240-minute timeout**
- The `ztp-done` label prevents TALM from recreating ClusterGroupUpgrade — deleting the CGU CR allows restart of a failed install
- **PolicyGenTemplate is deprecated** in favor of RHACM PolicyGenerator CRs
- All CRs in the same policy **must share the same `ztp-deploy-wave` annotation**
- Secrets **must be in a namespace matching the SiteConfig/cluster name**
- In OCP 4.17, InfraEnv kernel arguments support **append only** (no replace/delete)
- The managed site installation sequence: Discovery ISO → host hardware report → OCP install → klusterlet install → add-on services
- `baselineCapabilitySet: None` with explicit `additionalEnabledCapabilities` is used for core-reduction (composable OpenShift)
- Required capabilities for SNO vDU: **NodeTuning** (4.13+), **OperatorLifecycleManager** (4.15+), **Ingress** (4.16+)
- `bootMode: "UEFISecureBoot"` enables secure boot on managed hosts
- `cpuPartitioningMode: AllNodes` must be set at install time for workload partitioning

