---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operators/user-tasks
source: sources/en-documentation-openshift_container_platform-417-html-operators-user-tasks.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:23

## Overview
This page covers user-facing tasks for working with Operators in OpenShift Container Platform 4.17, including creating applications from installed Operators, installing Operators from OperatorHub (via web console and CLI), and installing Operators in custom namespaces using OLM (Operator Lifecycle Manager).

## Key Concepts
- **Cluster Service Versions (CSVs)** are used to launch and manage software provided by an Operator; listed via `oc get csv`
- **OperatorHub** is the UI for discovering Operators; works with OLM for installation and management
- **PackageManifests** represent available Operators in OperatorHub catalogs
- **Install Modes**: `OwnNamespace`, `SingleNamespace`, `MultiNamespace`, `AllNamespaces` — each Operator declares which modes it supports
- **OperatorGroup** defines target namespaces for RBAC generation; only **one OperatorGroup per namespace** is allowed
- **Subscription** object subscribes a namespace to an Operator, triggering OLM to install it
- **Update Channels** allow subscribing to different release streams (e.g., `stable-3.7`, `stable-3.8`)
- **Approval Strategy**: `Automatic` (auto-upgrades) vs `Manual` (requires admin approval for each update)
  - Manual approval is **required** for clusters using AWS STS, Microsoft Entra Workload ID, or GCP Workload Identity
  - Manual approval causes **all Operators in the same namespace** to use manual approval and update together
- Users with the `edit` role can create/manage/delete application instances from installed Operators in a self-service manner
- For `AllNamespaces` mode, the `openshift-operators` namespace has a default OperatorGroup called `global-operators`
- Catalog source namespace for default OperatorHub catalogs is `openshift-marketplace`

## Commands and Syntax

```bash
# List installed Operators (CSVs)
oc get csv

# List available Operators from OperatorHub
oc get packagemanifests -n openshift-marketplace

# Inspect an Operator's install modes, channels, versions
oc describe packagemanifests <operator_name> -n openshift-marketplace

# Get Operator info in YAML
oc get packagemanifests <operator_name> -n <catalog_namespace> -o yaml

# Filter by specific catalog source
oc get packagemanifest \
  --selector=catalog=<catalogsource_name> \
  --field-selector metadata.name=<operator_name> \
  -n <catalog_namespace> -o yaml

# Grant edit role for self-service Operator usage
oc policy add-role-to-user edit <user> -n <target_project>
```

**OperatorGroup for SingleNamespace mode:**
```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: <operatorgroup_name>
  namespace: <namespace>
spec:
  targetNamespaces:
  - <namespace>
```

**Subscription object:**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: <subscription_name>
  namespace: <namespace_per_install_mode>  # openshift-operators for AllNamespaces
spec:
  channel: <channel_name>
  name: <operator_name>
  source: <catalog_name>
  sourceNamespace: openshift-marketplace
  installPlanApproval: Manual  # or Automatic
  startingCSV: <operator.v1.2.3>  # optional, pin specific version
  config:
    env: [...]
    envFrom: [...]
    volumes: [...]
    volumeMounts: [...]
    tolerations: [...]
    resources: {requests: {...}, limits: {...}}
    nodeSelector: {key: value}
```

**Cloud token auth environment variables in Subscription config:**
- AWS STS: `ROLEARN`
- Azure Workload ID: `CLIENTID`, `TENANTID`, `SUBSCRIPTIONID`
- GCP Workload Identity: `AUDIENCE`, `SERVICE_ACCOUNT_EMAIL`

## Relationships
- **OLM** manages Operator installation, upgrades, and RBAC — central to this entire workflow
- **OperatorHub** → **PackageManifest** → **Subscription** → **InstallPlan** → **CSV** is the install chain
- **OperatorGroups** control namespace targeting and RBAC; required for `SingleNamespace` mode
- **CatalogSources** provide the packages listed in OperatorHub (default: `openshift-marketplace`)
- Connects to RBAC/authorization: cluster admins can delegate install permissions to non-admin users
- Cloud provider integration (STS, Workload ID) affects approval strategy requirements

## Exam-Relevant Points
- `oc get packagemanifests -n openshift-marketplace` lists available Operators from OperatorHub
- Only **one OperatorGroup per namespace** is permitted
- For `SingleNamespace` install mode, you must create an OperatorGroup; for `AllNamespaces`, the default `global-operators` group in `openshift-operators` suffices
- Setting `startingCSV` to pin a version **requires** `installPlanApproval: Manual`
- Manual approval strategy applies to **all Operators in the namespace**, not just the one being installed
- The `edit` role grants users self-service ability to create/manage Operator-provided resources
- Subscription `config` section supports: `env`, `envFrom`, `volumes`, `volumeMounts`, `tolerations`, `resources`, `nodeSelector`
- AWS STS / Workload ID clusters **must** use Manual approval strategy
- CSV status shows `Succeeded` in the installed namespace; for `AllNamespaces` mode it shows `Succeeded` in `openshift-operators` and `Copied` in other namespaces
- If a `volumeMount` references a non-existent `volume`, OLM fails to deploy the Operator

