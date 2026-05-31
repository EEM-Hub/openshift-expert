---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extensions/cluster-extensions
source: sources/en-documentation-openshift_container_platform-417-html-extensions-cluster-extens.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:15

## Overview

This page covers managing cluster extensions in OpenShift Container Platform 4.17 using Operator Lifecycle Manager (OLM) v1, which is a **Technology Preview** feature. It describes how to find, install, update, and delete extensions from catalogs using the `ClusterExtension` custom resource, including the required RBAC setup via service accounts.

## Key Concepts

- **OLM v1 is Technology Preview** — not supported for production use, no Red Hat SLA
- **ClusterExtension CR** — the declarative API object (apiVersion: `olm.operatorframework.io/v1alpha1`) used to install/manage extensions
- **OLM v1 does NOT have built-in permissions** to install extensions — unlike OLM v0, you must create a ServiceAccount with explicit RBAC
- **Supported extensions must meet ALL criteria:**
  - Use `registry+v1` bundle format
  - Support `AllNamespaces` install mode
  - Must NOT use webhooks
  - Must NOT declare dependencies via `olm.gvk.required`, `olm.package.required`, or `olm.constraint`
- **Known issue (OCPBUGS-36364):** OLM v1 cannot authenticate private registries (including Red Hat-provided catalogs)
- **Known issue:** Incorrect RBAC causes OLM v1 to get stuck; reconciliation stops entirely
- **`OperatorConditions` API** from OLM v0 is NOT supported in OLM v1 — workaround is to pin to a specific version
- **Catalog server** runs in `openshift-catalogd` namespace; accessed via port-forward on port 8080→443
- **Version pinning** — you can pin extensions to exact versions or use version ranges (semver)
- **Upgrade constraints** can be enforced or bypassed with `upgradeConstraintPolicy: SelfCertified`

## Commands and Syntax

**Port-forward the catalog server:**
```bash
oc -n openshift-catalogd port-forward svc/catalogd-catalogserver 8080:443
```

**Download catalog JSON:**
```bash
curl -L -k https://localhost:8080/catalogs/<catalog_name>/all.json \
  -C - -o /<path>/<catalog_name>.json
```

**Query packages in a catalog:**
```bash
jq -s '.[] | select(.schema == "olm.package") | .name' <catalog>.json
```

**Query channels in a package:**
```bash
jq -s '.[] | select(.schema == "olm.channel") | select(.package == "<pkg>") | .name' <catalog>.json
```

**Query versions in a channel:**
```bash
jq -s '.[] | select(.package == "<pkg>") | select(.schema == "olm.channel") | select(.name == "<channel>") | .entries | .[] | .name' <catalog>.json
```

**ClusterExtension CR for installation:**
```yaml
apiVersion: olm.operatorframework.io/v1alpha1
kind: ClusterExtension
metadata:
  name: pipelines-operator
spec:
  packageName: openshift-pipelines-operator-rh
  installNamespace: <namespace>
  serviceAccount:
    name: <service_account>
  channel: <channel>
  version: "<version>"
```

**Service account setup (3 resources needed):**
1. `ServiceAccount` in extension namespace
2. `ClusterRole` with required permissions
3. `ClusterRoleBinding` linking the two

**Install/apply the extension:**
```bash
oc apply -f pipelines-operator.yaml
```

**Check extension status:**
```bash
oc get clusterextension pipelines-operator -o yaml
```

**Update an extension:** Edit the CR to change `version` or `channel`, then `oc apply`.

**Delete an extension:**
```bash
oc delete clusterextension pipelines-operator
```

## Relationships

- **OLM v1 vs OLM v0 (existing OLM):** OLM v1 is the next-generation replacement; key differences include no built-in permissions, no OperatorConditions API support, and declarative CLI-based management
- **Catalogs:** Extensions are sourced from catalogs added to the cluster (see catalog management)
- **RBAC:** Tightly coupled — ServiceAccount + ClusterRole + ClusterRoleBinding required before installation
- **File-Based Catalogs (FBC):** Catalog data uses schemas like `olm.package`, `olm.channel`, `olm.bundle`
- **Semver/version ranges:** Version constraints use semver syntax for controlling updates

## Exam-Relevant Points

- OLM v1 is **Technology Preview** in OCP 4.17 — not production-supported
- Extensions must support **`AllNamespaces` install mode** and use **`registry+v1` bundle format**
- Extensions must **NOT use webhooks** or declare dependencies via `olm.gvk.required`/`olm.package.required`/`olm.constraint`
- OLM v1 requires **explicit ServiceAccount and RBAC** — it has no built-in install permissions (unlike OLM v0)
- The catalog server runs in namespace **`openshift-catalogd`**
- The `ClusterExtension` API version is **`olm.operatorframework.io/v1alpha1`**
- CR spec fields: `packageName`, `installNamespace`, `serviceAccount.name`, `channel` (optional), `version` (optional)
- `upgradeConstraintPolicy: SelfCertified` bypasses upgrade path constraints (use with caution)
- `jq` is the required tool for querying catalog contents
- Cannot authenticate private registries in OLM v1 (known issue OCPBUGS-36364)

