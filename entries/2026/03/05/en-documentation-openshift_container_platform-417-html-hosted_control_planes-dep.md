---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/deploying-hosted-control-planes-in-a-disconnected-environment
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-dep.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:25

## Overview

This page covers deploying hosted control planes (HCP) in a disconnected (air-gapped) OpenShift Container Platform environment. It details the architecture differences from standalone OCP, image mirroring procedures, TLS certificate configuration, and the specific steps for creating hosted clusters on both OpenShift Virtualization (KubeVirt) and bare-metal platforms. The page also covers DNS/ingress configuration and network considerations for IPv4, IPv6, and dual-stack deployments.

## Key Concepts

- **Disconnected environment**: An OCP deployment not connected to the internet, using hosted control planes as the base platform.
- **Control plane** runs in the management cluster, managed by the **Control Plane Operator**.
- **Data plane** runs in the hosted cluster workers, managed by the **HostedClusterConfig Operator**.
- Image mirroring is governed by **IDMS** (ImageDigestMirrorSet) or **ICSP** (ImageContentSourcePolicy) on the management cluster, and by **ImageContentSource** in the hosted cluster spec (translated to IDMS on the hosted cluster).
- **`oc-mirror` v2** is the tool used for mirroring, configured via `ImageSetConfiguration`.
- The `kubeVirtContainer: true` flag in ImageSetConfiguration mirrors the RHCOS boot container disk image for KubeVirt provider (oc-mirror v2 only).
- **Dual-stack networking** for HCP in disconnected environments is **Technology Preview** only — not supported for production.
- For KubeVirt-based HCP in disconnected environments, use **IPv4 or dual-stack** networking.
- The management cluster must run on **bare metal** for KubeVirt-based HCP.
- Hosted cluster names must be **cluster-wide unique**; never use `clusters` as a name.
- A hosted cluster **cannot** be created in the namespace of an MCE-managed cluster.
- Default ingress for KubeVirt hosted clusters becomes a subdomain: `*.apps.<hosted_cluster>.apps.<mgmt_cluster>.example.com`.
- Default hosted cluster ingress only supports **HTTPS (port 443)**; plain HTTP (port 80) is rejected.
- Applying ICSP/IDMS triggers a **MachineConfig change** that restarts kubelet (not the node) on each node.
- After nodes become READY, catalog sources must be applied, which triggers the **openshift-marketplace** Operator to download and process catalogs.
- **OLM catalog placement**: When using `management` (default) mode, the image stream for OLM catalogs is **not** automatically amended with ICSP overrides.

## Commands and Syntax

**Mirror images with oc-mirror v2:**
```bash
oc-mirror --v2 --config imagesetconfig.yaml \
  --workspace file://mirror-file docker://<registry>
```

**ImageSetConfiguration for mirroring:**
```yaml
apiVersion: mirror.openshift.io/v2alpha1
kind: ImageSetConfiguration
mirror:
  platform:
    channels:
    - name: candidate-4.17
      minVersion: <4.x.y-build>
      maxVersion: <4.x.y-build>
      type: ocp
    kubeVirtContainer: true
    graph: true
  operators:
  - catalog: registry.redhat.io/redhat/redhat-operator-index:v4.17
    packages:
    - name: lvms-operator
    - name: local-storage-operator
    - name: metallb-operator
    - name: kubevirt-hyperconverged
```

**Fully disconnected mirroring (two-step):**
```bash
# Step 1: Mirror to disk
oc mirror -c imagesetconfig.yaml file://<file_path> --v2

# Step 2: Disk to registry
oc mirror -c imagesetconfig.yaml \
  --from file://<file_path> docker://<mirror_registry_url> --v2
```

**Apply mirrored artifacts:**
```bash
oc apply -f oc-mirror-workspace/results-XXXXXX/imageContentSourcePolicy.yaml
# Wait for nodes to become READY, then:
oc apply -f catalogSource-XXXXXXXX-index.yaml
```

**Create hosted cluster on KubeVirt:**
```bash
hcp create cluster kubevirt \
  --name <hosted_cluster_name> \
  --node-pool-replicas <count> \
  --pull-secret <path> \
  --memory <value> \
  --cores <value> \
  --etcd-storage-class=<storage_class>
```

**Verify hosted cluster pods:**
```bash
oc -n clusters-<hosted-cluster-name> get pods
oc get --namespace clusters hostedclusters
```

**Enable wildcard DNS on management cluster ingress:**
```bash
oc patch ingresscontroller -n openshift-ingress-operator default \
  --type=json \
  -p '[{ "op": "add", "path": "/spec/routeAdmission", "value": {wildcardPolicy: "WildcardsAllowed"}}]'
```

**TLS — Add registry CA to management cluster:**
- Create a ConfigMap with registry CAs (use `|` pipe notation only, not `| -`)
- Patch `image.config.openshift.io` with `spec.additionalTrustedCA`

**TLS — Add registry CA to hosted cluster workers:**
- Set `hc.spec.additionalTrustBundle` referencing a `user-ca-bundle` ConfigMap
- Create the `user-ca-bundle` ConfigMap with `ca-bundle.crt` key in the hosted cluster namespace

**OLM catalog override annotations on HostedCluster:**
- `hypershift.openshift.io/olm-catalogs-is-registry-overrides` — format: `"sr1=dr1,sr2=dr2"`
- Direct image annotations to bypass image stream:
  - `hypershift.openshift.io/certified-operators-catalog-image`
  - `hypershift.openshift.io/community-operators-catalog-image`
  - `hypershift.openshift.io/redhat-marketplace-catalog-image`
  - `hypershift.openshift.io/redhat-operators-catalog-image`

## Relationships

- **Disconnected environments**: Relies on `oc-mirror` tooling and registry mirroring covered in the disconnected installation documentation.
- **Multicluster engine Operator (MCE)**: Required dependency for deploying hosted clusters; must also be mirrored for disconnected use.
- **OpenShift Virtualization / KubeVirt**: Platform provider for hosted cluster worker VMs.
- **Bare metal**: Alternative platform for disconnected HCP; also the required management cluster platform for KubeVirt-based HCP.
- **IDMS/ICSP/ITMS**: Standard OCP image mirroring mechanisms that are extended to the hosted cluster context.
- **etcd storage**: Requires dedicated fast storage (e.g., LVM Storage) for hosted control plane etcd pods — connects to storage and performance topics.
- **MetalLB**: Used in bare-metal disconnected deployments for load balancing.
- **IngressController / DNS**: Wildcard DNS configuration connects to networking and ingress topics.

## Exam-Relevant Points

- In disconnected HCP, the **control plane runs on the management cluster** and the **data plane runs on the hosted cluster workers** — understand this split.
- **IDMS/ICSP applies to the management cluster**; **ImageContentSource in the hosted cluster spec** is translated to IDMS on the hosted cluster.
- `kubeVirtContainer: true` in ImageSetConfiguration is **oc-mirror v2 only** and mirrors the RHCOS boot container disk image.
- **Dual-stack in disconnected HCP is Technology Preview** — not production-supported.
- KubeVirt-based HCP requires the **management cluster to run on bare metal**.
- Hosted cluster names must be **unique cluster-wide**; `clusters` is a **reserved name** that cannot be used.
- ICSP/IDMS application **restarts kubelet** (not the full node); catalog sources should be applied **after** nodes return to READY.
- Default OLM catalog placement (`management` mode) does **not** automatically apply ICSP overrides to the OLM catalog image stream — requires manual annotation.
- Default KubeVirt hosted cluster ingress: **HTTPS only on port 443**; HTTP on port 80 is rejected.
- The ingress DNS pattern is `*.apps.<hosted_cluster_name>.apps.<mgmt_cluster_domain>`.
- Wildcard DNS routes must be explicitly enabled on the management cluster's IngressController with `wildcardPolicy: WildcardsAllowed`.
- Registry CA certificates must be configured in **two places**: the management cluster (`image.config.openshift.io`) and the hosted cluster workers (`spec.additionalTrustBundle`).
- ConfigMap data for registry CAs must use `|` (pipe) — using `| -` causes pod certificate reading issues.
- A KubeVirt hosted cluster typically takes **10–15 minutes** to fully provision.

