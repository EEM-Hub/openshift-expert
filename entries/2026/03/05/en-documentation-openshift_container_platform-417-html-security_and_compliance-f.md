---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/file-integrity-operator
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-f.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:45

## Overview

The File Integrity Operator (FIO) is an OpenShift security operator that continuously monitors cluster nodes for unauthorized file modifications. It deploys a DaemonSet running privileged AIDE (Advanced Intrusion Detection Environment) containers on each node, maintaining a baseline database and reporting any files changed since initialization. It is installed via OLM into the `openshift-file-integrity` namespace and follows a "Rolling Stream" lifecycle independent of OCP releases.

## Key Concepts

- **AIDE (Advanced Intrusion Detection Environment)**: The underlying open-source intrusion detection tool that FIO wraps; it compares current file states against a known-good database
- **FileIntegrity CR**: The custom resource that defines a file integrity scan configuration for a set of nodes
- **FileIntegrityNodeStatus CR**: Per-node status CRD reporting scan results (Succeeded, Failed)
- **DaemonSet deployment**: FIO runs as a DaemonSet so every matching node gets an AIDE container
- **`NodeHasIntegrityFailure` alert**: Default PrometheusRule fires a warning if a node has an integrity failure for more than 1 second
- **Metrics prefix**: `file_integrity_operator_` — displayed on the monitoring dashboard
- **`initialDelay`**: CR field specifying seconds to wait before the first AIDE integrity check (added in v1.2.0)
- **`config.maxBackups`**: Configures max AIDE database/log backups kept on node after re-init (default: 5, added in v0.1.24)
- **Re-init**: Process to reinitialize the AIDE database baseline; triggered via annotation
- **Not supported on HCP (Hosted Control Planes) clusters**
- **Supported architectures**: x86_64, IBM Power (ppc64le), IBM Z / LinuxONE (s390x)
- **FIPS mode compatible** (since v1.3.3)
- **All cluster nodes must have the same release version** for the operator to function properly
- **Rolling Stream Operator**: Updates ship asynchronously from OCP releases; channel is `stable`

## Commands and Syntax

**CLI Installation (3-step: Namespace, OperatorGroup, Subscription):**

```yaml
# 1. Namespace
apiVersion: v1
kind: Namespace
metadata:
  labels:
    openshift.io/cluster-monitoring: "true"
    pod-security.kubernetes.io/enforce: privileged  # Required in OCP 4.17+
  name: openshift-file-integrity
```

```yaml
# 2. OperatorGroup
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: file-integrity-operator
  namespace: openshift-file-integrity
spec:
  targetNamespaces:
  - openshift-file-integrity
```

```yaml
# 3. Subscription
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: file-integrity-operator
  namespace: openshift-file-integrity
spec:
  channel: "stable"
  installPlanApproval: Automatic
  name: file-integrity-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

**Verification:**
```bash
oc get csv -n openshift-file-integrity
oc get deploy -n openshift-file-integrity
```

**Re-init on failed nodes only:**
```bash
oc annotate fileintegrities/<name> file-integrity.openshift.io/re-init-on-failed=
```

## Relationships

- **Machine Config Operator (MCO)**: FIO excludes dynamic MCO-managed paths from default AIDE policy to prevent false positives (e.g., `/etc/machine-config-daemon/currentconfig`)
- **Cluster Version Operator (CVO)**: Paths like `/etc/cvo/updatepayloads` excluded from default policy
- **Operator Lifecycle Manager (OLM)**: FIO is installed and updated via OLM Subscriptions; supports disconnected environments
- **Prometheus / Monitoring**: FIO exposes metrics with `file_integrity_operator_` prefix and ships a default PrometheusRule for `NodeHasIntegrityFailure`
- **Pod Security Standards**: Namespace must have `pod-security.kubernetes.io/enforce: privileged` label
- **CSI drivers**: Historical issue where FIO mount propagation could break multipath CSI (fixed in v1.3.3)
- **Compliance Operator**: Both are security-focused operators; FIO focuses on file integrity while Compliance Operator handles broader compliance scanning

## Exam-Relevant Points

- FIO installs into the **`openshift-file-integrity`** namespace (not configurable)
- The namespace requires the **`privileged` pod security label** in OCP 4.17+
- FIO uses **AIDE** as its underlying integrity checking engine
- FIO deploys as a **DaemonSet** running **privileged containers** on each node
- The default alert **`NodeHasIntegrityFailure`** fires after **1 second** of integrity failure
- The re-init annotation `file-integrity.openshift.io/re-init-on-failed=` reinitializes **only failed nodes** (since v1.3.6)
- `config.maxBackups` defaults to **5** backups
- **All nodes must run the same OS release version** for FIO to work correctly
- FIO is a **Rolling Stream** operator (updates independent of OCP version)
- **Not supported on Hosted Control Planes (HCP)**
- Subscription channel is **`stable`** (since v1.2.0)
- FIO supports **FIPS mode** (since v1.3.3)

