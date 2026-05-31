---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/troubleshooting-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-tro.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:29

## Overview
This page covers troubleshooting procedures for hosted control planes (HCP) in OpenShift Container Platform 4.17. It addresses gathering diagnostic data via `must-gather`, resolving common issues on OpenShift Virtualization and bare metal platforms, restarting control plane components, and diagnosing problems with monitoring, networking, ingress, and storage.

## Key Concepts
- **must-gather for HCP** produces output for both the management cluster (cluster-scoped resources, hypershift-dump, namespaced resources, network logs) and the hosted cluster (cluster-scoped and namespaced resources). No secret objects are included, but secret names may be referenced.
- **Default hosted cluster namespace** is `clusters` — if `hosted-cluster-namespace` is omitted from must-gather, it assumes this default.
- **Troubleshooting order on OpenShift Virtualization**: start at top-level `HostedCluster` and `NodePool` resources, then work down the stack to find root cause.
- **Worker nodes in NotReady state** during cluster creation is normal while the networking stack rolls out, but should not persist beyond ~15 minutes.
- **Control plane restart** is triggered by changing the `hypershift.openshift.io/restart-date` annotation on the `HostedCluster` resource. The annotation value is treated as a string, not a timestamp.
- **Monitoring/metrics** require a `ConfigMap` in the hosted cluster's namespace on the management cluster, pointing to a metrics set (`SRE` or `All`). Telemetry is via Remote Write to the monitoring stack on the management cluster.
- **Ingress and console operators** require wildcard DNS routes enabled on the infrastructure cluster (for default Ingress), or correct load balancer + wildcard DNS configuration (for custom base domains).
- **RHCOS image mirroring** in disconnected environments must be done manually — `oc-mirror` does not automatically mirror RHCOS images to the internal registry. An `ImageDigestMirrorSet` is used to configure the mirror.
- **Late binding non-bare-metal clusters** require manual steps (clean root disks, reboot with Discovery ISO) to return nodes to the pool.

## Commands and Syntax

**Gather must-gather (connected)**:
```bash
oc adm must-gather \
  --image=registry.redhat.io/multicluster-engine/must-gather-rhel9:v<mce_version> \
  /usr/bin/gather hosted-cluster-namespace=HOSTEDCLUSTERNAMESPACE \
  hosted-cluster-name=HOSTEDCLUSTERNAME \
  --dest-dir=NAME ; tar -cvzf NAME.tgz NAME
```

**Gather must-gather (disconnected)**:
```bash
REGISTRY=registry.example.com:5000
IMAGE=$REGISTRY/multicluster-engine/must-gather-rhel8@sha256:<digest>
oc adm must-gather --image=$IMAGE /usr/bin/gather \
  hosted-cluster-namespace=HOSTEDCLUSTERNAMESPACE \
  hosted-cluster-name=HOSTEDCLUSTERNAME --dest-dir=./data
```

**Generate kubeconfig for hosted cluster**:
```bash
hcp create kubeconfig --namespace <ns> --name <name> > <name>.kubeconfig
```

**Restart all control plane components**:
```bash
oc annotate hostedcluster -n <ns> <name> \
  hypershift.openshift.io/restart-date=$(date --iso-8601=seconds)
```

**Enable wildcard DNS routes** (required for default Ingress):
```bash
oc patch ingresscontroller -n openshift-ingress-operator default \
  --type=json -p '[{"op":"add","path":"/spec/routeAdmission","value":{wildcardPolicy:"WildcardsAllowed"}}]'
```

**Check VM status for NodePool**:
```bash
oc get vm -n <namespace>
```

**Check failing pods in hosted cluster**:
```bash
oc get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
```

**Identify KCCM pod**:
```bash
oc get pods -n <hcp_namespace> -l app=cloud-controller-manager
```

**Identify kubevirt-csi pods**:
```bash
oc get pods -n openshift-cluster-csi-drivers -o wide -l app=kubevirt-csi-driver   # node
oc get pods -n <hcp_namespace> -l app=kubevirt-csi-driver                          # controller
```

**Mirror RHCOS image manually (disconnected)**:
```bash
oc get clusterversion version -ojsonpath='{.status.desired.image}'
oc image extract --file /release-manifests/0000_50_installer_coreos-bootimages.yaml <payload_image> --confirm
cat 0000_50_installer_coreos-bootimages.yaml | yq -r .data.stream \
  | jq -r '.architectures.x86_64.images.kubevirt."digest-ref"'
oc image mirror <rhcos_image> <internal_registry>
```

**ImageDigestMirrorSet for RHCOS**:
```yaml
apiVersion: config.openshift.io/v1
kind: ImageDigestMirrorSet
metadata:
  name: rhcos-boot-kubevirt
spec:
  repositoryDigestMirrors:
    - mirrors:
        - <internal_registry>
      source: quay.io/openshift-release-dev/ocp-v4.0-art-dev
```

## Relationships
- **multicluster engine Operator (MCE)**: Required for hosted control planes; provides the must-gather image and Assisted Service
- **OpenShift Virtualization**: Platform provider for hosted clusters using KubeVirt VMs as worker nodes
- **Assisted Installer**: Used for bare metal node provisioning; pull secret issues cause ignition URL errors (port 22642)
- **kubevirt-cloud-controller-manager (KCCM)**: Handles load balancers for hosted clusters on OpenShift Virtualization
- **kubevirt-csi-driver**: Manages PVC/PV operations for hosted clusters on OpenShift Virtualization
- **Red Hat Advanced Cluster Management (RHACM)**: MCE can be standalone or part of RHACM; HCP documentation lives within RHACM docs
- **Monitoring stack**: Hosted cluster metrics are forwarded via Remote Write to the management cluster's monitoring

## Exam-Relevant Points
- The `must-gather` image for HCP comes from `registry.redhat.io/multicluster-engine/must-gather-rhel9:v<mce_version>`, not the standard OCP must-gather image
- Default namespace for hosted clusters is `clusters`
- Prerequisites for must-gather: `cluster-admin` on management cluster, `hcp` CLI, `oc` CLI, kubeconfig pointing to management cluster
- To restart all HCP control plane components, annotate the `HostedCluster` with `hypershift.openshift.io/restart-date` — useful for certificate rotation
- Components restarted include: kube-apiserver, kube-controller-manager, kube-scheduler, etcd, ingress-operator, cluster-version-operator, oauth-openshift, and many others
- Wildcard DNS (`WildcardsAllowed` on the IngressController) is required for default Ingress behavior on OpenShift Virtualization hosted clusters
- In disconnected environments, RHCOS images must be manually mirrored and an `ImageDigestMirrorSet` must be created
- On bare metal, if nodes fail to join with port 22642 in the ignition URL, the root cause is typically an invalid or incomplete pull secret — check assisted-service logs
- Worker nodes in `NotReady` state for >15 minutes during cluster creation indicates a problem
- VMs stuck in provisioning → check CDI import pods; VMs stuck in starting → check virt-launcher pods; VMs running but not registering → check VNC/console for ignition issues

