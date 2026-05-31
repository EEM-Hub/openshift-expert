---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-preparing-the-hub-cluster
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-prepar.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:08

## Overview

This page covers the preparation steps required to configure an OpenShift Container Platform hub cluster for GitOps Zero Touch Provisioning (ZTP) using Red Hat Advanced Cluster Management (RHACM). It addresses disconnected environment setup, mirror registry configuration, assisted service enablement, ArgoCD configuration, and the software components validated for telco RAN DU deployments.

## Key Concepts

- **GitOps ZTP** enables automated, zero-touch provisioning of managed clusters at scale using ArgoCD, RHACM, and TALM
- **Disconnected environment** requires a mirror registry for OCP release images, OLM catalog, and RHCOS ISO/RootFS images
- **Hub cluster** is the central management cluster running RHACM that manages spoke/managed clusters
- **Assisted Service** is deployed automatically when MultiClusterHub Operator is enabled on RHACM; it handles OCP cluster deployment
- **AgentServiceConfig CR** is the central configuration resource for the assisted service, referencing ISO/RootFS images and mirror registry settings
- **Scale benchmark**: 3,500 virtual SNO clusters managed from a single RHACM hub cluster in lab testing
- **Factors affecting hub scale**: CPU/memory/storage, network bandwidth/latency, managed cluster complexity, number of managed policies, RHACM version
- **Each ArgoCD application can manage a maximum of 300 SiteConfig CRs**
- **Mirror registries are automatically added to the unauthenticated ignore list** — no need to list them under `spec.unauthenticatedRegistries`
- **NTP server is required** during cluster installation in disconnected environments
- **TLS for HTTP server**: root certificate must be signed by a trusted authority; untrusted HTTPS is not supported

## Commands and Syntax

**Download RHCOS images to mirror host:**
```bash
export ISO_IMAGE_NAME=rhcos-4.17.1-x86_64-live.x86_64.iso
export ROOTFS_IMAGE_NAME=rhcos-4.17.1-x86_64-live-rootfs.x86_64.img
export OCP_VERSION=4.17.1

sudo wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/4.17/${OCP_VERSION}/${ISO_IMAGE_NAME} -O /var/www/html/${ISO_IMAGE_NAME}
sudo wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/4.17/${OCP_VERSION}/${ROOTFS_IMAGE_NAME} -O /var/www/html/${ROOTFS_IMAGE_NAME}
```

**AgentServiceConfig CR with osImages:**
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

**Mirror registry ConfigMap (namespace must be `multicluster-engine`):**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: assisted-installer-mirror-config
  namespace: multicluster-engine
  labels:
    app: assisted-service
data:
  ca-bundle.crt: |
    -----BEGIN CERTIFICATE-----
    <certificate_contents>
    -----END CERTIFICATE-----
  registries.conf: |
    unqualified-search-registries = ["registry.access.redhat.com", "docker.io"]
    [[registry]]
       prefix = ""
       location = "quay.io/example-repository"
       mirror-by-digest-only = true
       [[registry.mirror]]
       location = "mirror1.registry.corp.com:5000/example-repository"
```

**Unauthenticated registries in AgentServiceConfig:**
```yaml
spec:
  unauthenticatedRegistries:
  - example.registry.com
  - example.registry2.com
```

**ArgoCD patch for GitOps ZTP plugin:**
- RHACM 2.8/2.9: `registry.redhat.io/rhacm2/multicluster-operators-subscription-rhel8:v<version>`
- RHACM 2.10+: `registry.redhat.io/rhacm2/multicluster-operators-subscription-rhel9:v<version>`

**Apply ArgoCD patch:**
```bash
oc patch argocd openshift-gitops -n openshift-gitops --type=merge --patch-file out/argocd/deployment/argocd-openshift-gitops-patch.json
```

**Verify unauthenticated registry access:**
```bash
oc debug node/<node_name>
podman login -u kubeadmin -p $(oc whoami -t) <unauthenticated_registry>
```

## Relationships

- **RHACM** → installs and manages spoke clusters via the assisted service
- **OLM** → manages Operators on the hub cluster (GitOps, TALM, etc.)
- **ArgoCD / OpenShift GitOps** → drives the GitOps ZTP pipeline using SiteConfig and PolicyGenerator CRs
- **TALM (Topology Aware Lifecycle Manager)** → handles lifecycle management and updates for managed clusters
- **Assisted Service** → deployed by MultiClusterHub; uses AgentServiceConfig CR for configuration
- **SiteConfig CRs** → generate Day 1 installation CRs for managed clusters
- **PolicyGenerator/PolicyGentemplate CRs** → generate Day 2 configuration policies
- **Disconnected mirror registry** → serves container images, RHCOS ISO/RootFS to hub and spoke clusters
- Connects to: cluster installation, SNO deployment, telco RAN DU profile, edge computing

## Exam-Relevant Points

- Hub cluster validated spec: 3x Dell R650 servers with NVMe for etcd and containers
- Lab-validated scale: **3,500 SNO clusters** from a single hub
- Network test conditions: **50ms RTT, 0.02% packet loss, 20 Mbps bandwidth**
- ConfigMap for mirror registry must be in namespace **`multicluster-engine`** with label `app: assisted-service`
- Registries in `registries.conf` must be **scoped by repository, not by registry**
- RHCOS images must match or be ≤ the OCP version being installed; **QCOW2 images are not supported** for ZTP
- `multicluster-operators-subscription` image version **must match RHACM version**; RHEL 9 base starting with MCE 2.10
- TALM backup/pre-cache images in disconnected mirror **must match the TALM version on the hub**
- ArgoCD application limit: **max 300 SiteConfig CRs per application**
- `PUBLIC_CONTAINER_REGISTRIES` defaults: `quay.io` and `registry.svc.ci.openshift.org`
- Validated software versions for telco RAN DU 4.17: RHACM 2.11/2.12, GitOps ZTP plugin 4.17, OpenShift GitOps 1.16, TALM 4.17

