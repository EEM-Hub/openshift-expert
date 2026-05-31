---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_configuration/mco-coreos-layering
source: sources/en-documentation-openshift_container_platform-417-html-machine_configuration-mco.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:06

## Overview
RHCOS image layering allows OpenShift administrators to extend the base Red Hat Enterprise Linux CoreOS (RHCOS) image by layering additional content (RPMs, packages, drivers) onto it using standard Containerfile syntax. The base image is not modified; instead, a custom layered image is created and applied to specific node pools. The Machine Config Operator (MCO) manages the rollout, monitoring, and lifecycle of these custom images just as it does for the default RHCOS image.

## Key Concepts
- **Image layering** creates a custom layered image on top of the base RHCOS image without modifying the base
- **Two deployment methods**:
  - **On-cluster layering** (Technology Preview): Uses a `MachineOSConfig` CR; build runs entirely within the cluster
  - **Out-of-cluster layering**: Build the image externally, push to a registry, then reference it via a `MachineConfig` object using `osImageURL`
- The base RHCOS image must match the cluster version — obtain it with `oc adm release info --image-for rhel-coreos`
- All Containerfiles must end with `ostree container commit` after installing packages
- On-cluster Containerfiles use `FROM configs AS final` as the base stage; out-of-cluster Containerfiles use the full RHCOS image reference
- The MCO creates a `MachineOSBuild` object and a `machine-os-builder` pod for on-cluster builds
- You need a separate `MachineOSConfig` CR for each machine config pool
- **Do NOT** install realtime kernel or extensions RPMs as custom layered content — they conflict with MCO-managed RPMs and cause a `degraded` state
- You assume responsibility for any packages you layer
- Supported content types: OCP Hotfixes, RHEL packages, third-party packages (drivers, security agents, etc.)
- Packages with RHEL dependencies require an entitled RHEL host and the `etc-pki-entitlement` secret copied into the `openshift-machine-config-operator` namespace

## Commands and Syntax

**Get base RHCOS image for your cluster:**
```bash
oc adm release info --image-for rhel-coreos
```

**Copy global pull secret for on-cluster builds:**
```bash
oc create secret docker-registry global-pull-secret-copy \
  --namespace "openshift-machine-config-operator" \
  --from-file=.dockerconfigjson=<(oc get secret/pull-secret -n openshift-config -o go-template='{{index .data ".dockerconfigjson" | base64decode}}')
```

**MachineOSConfig CR (on-cluster layering):**
```yaml
apiVersion: machineconfiguration.openshift.io/v1alpha1
kind: MachineOSConfig
metadata:
  name: layered
spec:
  machineConfigPool:
    name: <mcp_name>
  buildInputs:
    containerFile:
    - containerfileArch: noarch
      content: |-
        FROM configs AS final
        RUN rpm-ostree install tree && \
            ostree container commit
    imageBuilder:
      imageBuilderType: PodImageBuilder
    baseImagePullSecret:
      name: global-pull-secret-copy
    renderedImagePushspec: image-registry.openshift-image-registry.svc:5000/openshift/os-image:latest
    renderedImagePushSecret:
      name: <push-secret>
  buildOutputs:
    currentImagePullSecret:
      name: <pull-secret>
```

**Key fields:** `containerfileArch` must be `noarch`; `imageBuilderType` must be `PodImageBuilder`; `buildOutputs.currentImagePullSecret` must differ from the push secret.

**Check build status:**
```bash
oc get machineosbuilds
oc describe machineosbuild <object_name>
```

**Apply custom image to nodes (label for MCP):**
```bash
oc label node <node_name> 'node-role.kubernetes.io/<mcp_name>='
```

**Verify custom image on a node:**
```bash
oc debug node/<node_name>
chroot /host
rpm-ostree status
```

**Out-of-cluster Containerfile pattern:**
```dockerfile
FROM quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:...
RUN dnf install -y <package> && \
    dnf clean all && \
    ostree container commit
```

**Remove custom layered image:** Delete the `MachineOSConfig` or `MachineConfig` object referencing it.

## Relationships
- **Machine Config Operator (MCO)**: Manages rollout of custom layered images, performs cordon/drain/reboot cycle
- **Machine Config Pools (MCP)**: Custom images are associated with specific MCPs; one `MachineOSConfig` per pool
- **MachineConfig**: Out-of-cluster layering uses `osImageURL` in MachineConfig to point to the custom image
- **MachineOSBuild / MachineOSConfig**: On-cluster layering resources (v1alpha1 API)
- **RHCOS**: The base operating system being extended; image layering preserves all RHCOS functionality
- **Feature Gates**: On-cluster layering requires `TechPreviewNoUpgrade` feature set enabled
- **RHEL Entitlements**: Required for packages with RHEL dependencies; `etc-pki-entitlement` secret must be present
- **Hotfix Policy**: Integrates with Red Hat CEE for applying hotfixes before official releases

## Exam-Relevant Points
- On-cluster layering is **Technology Preview** — not supported for production under SLAs
- The command to get the correct base image: `oc adm release info --image-for rhel-coreos`
- Every Containerfile must end with `ostree container commit`
- On-cluster Containerfiles start with `FROM configs AS final`; out-of-cluster ones use the full image reference
- `containerfileArch` must be set to `noarch`; `imageBuilderType` must be `PodImageBuilder`
- Do NOT layer realtime kernel or extensions RPMs — causes MCO `degraded` state
- MCO rollout process: render new MC → cordon → drain → write config → apply image → reboot
- The push secret and pull secret for on-cluster builds must be **different** secrets
- On-cluster layering requires the `TechPreviewNoUpgrade` feature gate
- Verify deployment with `rpm-ostree status` on the node (via `oc debug node`)
- The `MachineOSBuild` status shows `SUCCEEDED: True` when the build is complete
- The digested image pull spec is found in `status.finalImagePullspec` of `MachineOSBuild`

