---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/tls-security-profiles
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-t.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:47

## Overview
OpenShift Container Platform provides TLS security profiles to control which ciphers and TLS versions clients can use when connecting to cluster components. Based on Mozilla's recommended configurations, these profiles can be applied to three main areas: the Ingress Controller, the control plane (API server and related components), and the kubelet. Four profile types are available: Old, Intermediate (default), Modern, and Custom.

## Key Concepts
- **TLS security profiles** regulate ciphers and minimum TLS versions for cluster communication
- **Four profile types:**
  - **Old** — legacy compatibility, minimum TLS 1.0 (converted to 1.1 for Ingress Controller)
  - **Intermediate** — default for all components, minimum TLS 1.2, recommended for most clients
  - **Modern** — minimum TLS 1.3, for modern clients only; **not supported on the control plane**
  - **Custom** — user-defined ciphers and TLS version; use with caution as invalid configs can be catastrophic
- Profiles are based on **Mozilla recommended configurations**
- Effective cipher lists **may differ between components** even for the same profile name
- Predefined profile configurations **may change between OCP releases** on upgrade
- The Ingress Controller's default TLS profile **inherits from the API server** setting if not explicitly configured
- The control plane **does not support TLS 1.3** or the Modern profile

## Commands and Syntax

**View profile details:**
```bash
oc explain <component>.spec.tlsSecurityProfile.<profile>
# Components: ingresscontroller, apiserver, kubeletconfig
# Profiles: old, intermediate, custom
```

**Configure Ingress Controller TLS profile:**
```bash
oc edit IngressController default -n openshift-ingress-operator
```
```yaml
spec:
  tlsSecurityProfile:
    type: Custom  # Old, Intermediate, or Custom
    custom:
      ciphers:
      - ECDHE-ECDSA-CHACHA20-POLY1305
      - ECDHE-RSA-AES128-GCM-SHA256
      minTLSVersion: VersionTLS11
```

**Configure control plane TLS profile:**
```bash
oc edit APIServer cluster
```
```yaml
apiVersion: config.openshift.io/v1
kind: APIServer
metadata:
  name: cluster
spec:
  tlsSecurityProfile:
    type: Old
    old: {}
```

**Configure kubelet TLS profile:**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: set-kubelet-tls-security-profile
spec:
  tlsSecurityProfile:
    type: Custom
    custom:
      ciphers:
      - ECDHE-ECDSA-CHACHA20-POLY1305
      minTLSVersion: VersionTLS11
  machineConfigPoolSelector:
    matchLabels:
      pools.operator.machineconfiguration.openshift.io/worker: ""
```

**Verification commands:**
```bash
oc describe IngressController default -n openshift-ingress-operator
oc describe apiserver cluster
oc describe etcd cluster
oc debug node/<node_name>   # then chroot /host && cat /etc/kubernetes/kubelet.conf
```

## Relationships
- **APIServer CR** → propagates TLS settings to: Kubernetes API server, controller manager, scheduler, OpenShift API server, OAuth API server, OAuth server, etcd, MCO, Machine Config Server
- **IngressController CR** → defaults to API server's TLS profile if none set
- **KubeletConfig CR** → uses `machineConfigPoolSelector` to target specific node pools (ties to **MachineConfigPool**)
- Relates to **security and compliance** chapter, alongside certificate management and encryption
- **Machine Config Operator** applies kubelet TLS changes, triggering node reboots

## Exam-Relevant Points
- The **default TLS profile** for all components is **Intermediate** (minimum TLS 1.2)
- The **control plane does NOT support the Modern profile** (no TLS 1.3 support)
- The **Ingress Controller converts TLS 1.0 to TLS 1.1** for Old/Custom profiles
- The **APIServer CR name is `cluster`** (`oc edit APIServer cluster`)
- The Ingress Controller is in namespace **`openshift-ingress-operator`**
- KubeletConfig uses **`machineConfigPoolSelector`** to target nodes — nodes **reboot** when kubelet TLS is changed
- To verify kubelet TLS settings, check **`/etc/kubernetes/kubelet.conf`** on the node
- Custom TLS profile requires both `type: Custom` and the `custom:` block with `ciphers` and `minTLSVersion`
- TLS version values use the format **`VersionTLS11`**, **`VersionTLS12`**, **`VersionTLS13`**
- `cluster-admin` role is required to configure TLS security profiles

