---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/pod-vulnerability-scan
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-p.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:47

## Overview

This page covers the Red Hat Quay Container Security Operator, which scans container images running in active pods for known vulnerabilities by querying their source registries (Quay.io or Red Hat Quay with Clair scanning). The operator exposes vulnerability data via `ImageManifestVuln` custom resources in the Kubernetes API and surfaces results in the OpenShift web console. **Important: This operator is deprecated and will be replaced by Red Hat Advanced Cluster Security (ACS) for Kubernetes.**

## Key Concepts

- The operator watches containers in pods across all or specified namespaces
- It queries the container registry (not the cluster itself) for vulnerability information — the registry must support image scanning (Clair)
- Vulnerabilities are exposed as `ImageManifestVuln` objects (CRD: `imagemanifestvulns.secscan.quay.redhat.com`)
- The shorthand resource name is `vuln` (used with `oc get vuln`)
- Installed in the `openshift-operators` namespace, making it available cluster-wide
- Vulnerability results appear in the web console under **Home → Overview → Status → Image Vulnerabilities**
- After deleting a vulnerable pod, it may take several minutes for dashboard vulnerability info to reset

## Commands and Syntax

**Install via CLI — get latest version/channel:**
```bash
oc get packagemanifests container-security-operator \
  -o jsonpath='{range .status.channels[*]}{@.currentCSV} {@.name}{"\n"}{end}' \
  | awk '{print "STARTING_CSV=" $1 " CHANNEL=" $2 }' \
  | sort -Vr \
  | head -1
```

**Subscription CR (install via OLM):**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: container-security-operator
  namespace: openshift-operators
spec:
  channel: stable-3.8
  installPlanApproval: Automatic
  name: container-security-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  startingCSV: container-security-operator.v3.8.9
```

**Add custom certificates:**
```bash
oc create secret generic container-security-operator-extra-certs \
  --from-file=quay.crt -n openshift-operators
```

**Query vulnerabilities:**
```bash
oc get vuln --all-namespaces
oc describe vuln --namespace mynamespace sha256.ac50e3752...
```

**Uninstall — delete the CRD:**
```bash
oc delete customresourcedefinition imagemanifestvulns.secscan.quay.redhat.com
```

## Relationships

- **OperatorHub / OLM**: Installed via the standard Operator Lifecycle Manager pattern (Subscription CR, source: `redhat-operators`)
- **Red Hat Quay / Clair**: Depends on a registry that performs image scanning; the operator queries the registry, not scanning images itself
- **Red Hat ACS (Advanced Cluster Security)**: The official replacement for this deprecated operator
- **OpenShift Web Console**: Integrates with the console dashboard to display vulnerability counts and severity breakdowns
- **CRDs / Kubernetes API**: Extends the API with `ImageManifestVuln` resources

## Exam-Relevant Points

- The operator is **deprecated** — ACS for Kubernetes is the replacement
- Installed in `openshift-operators` namespace by default
- The operator does **not** scan images itself — it queries the source registry which must run Clair scanning
- CLI shorthand for querying vulnerabilities: `oc get vuln --all-namespaces`
- Uninstalling requires both removing the operator **and** deleting the `imagemanifestvulns.secscan.quay.redhat.com` CRD
- Custom certs are added via a secret named `container-security-operator-extra-certs` in `openshift-operators`
- Vulnerability details include package name, version, version format (e.g., rpm), and CVE description

