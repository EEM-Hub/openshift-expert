---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.15/html/operators/user-tasks
source: sources/en-documentation-openshift_container_platform-415-html-operators-user-tasks.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:14

## Overview
This page covers user-facing tasks for working with Operators in OpenShift Container Platform 4.15, including creating applications from installed Operators, installing Operators from OperatorHub (via web console and CLI), and managing Operator updates (approval, upgrading, and deletion). It focuses on the self-service capabilities available to developers and non-admin users through Operator Lifecycle Manager (OLM).

## Key Concepts

- **Cluster Service Version (CSV)**: The resource that represents a particular version of an installed Operator; used to launch and manage the Operator's software. Check with `oc get csv`.
- **PackageManifest**: Represents an Operator available in a catalog; describes install modes, channels, and versions. Lives in `openshift-marketplace`.
- **OperatorGroup**: Defines target namespaces for RBAC generation; only **one OperatorGroup per namespace** is allowed. Required for `SingleNamespace` install mode; `openshift-operators` already has `global-operators` for `AllNamespaces` mode.
- **Subscription**: The object that subscribes a namespace to an Operator from a catalog source, specifying channel, source, and approval strategy.
- **Install Modes**: `OwnNamespace`, `SingleNamespace`, `MultiNamespace`, `AllNamespaces` — each Operator declares which modes it supports.
- **Approval Strategy**: **Automatic** (OLM upgrades automatically) vs **Manual** (admin must approve each update via InstallPlan). Manual is recommended for cloud token auth clusters (AWS STS, Entra Workload ID).
- **Catalog Sources**: Default catalogs — Red Hat Operators, Certified Operators, Community Operators — served from `openshift-marketplace`.
- Users with the `edit` role can create/manage/delete application instances from installed Operators in a self-service manner.
- Community Operators are **not certified by Red Hat**; a warning must be acknowledged.
- Installing an Operator with Manual approval in a namespace causes **all Operators in that namespace** to use Manual approval and update together. Install into separate namespaces for independent updates.

## Commands and Syntax

**List installed Operators:**
```bash
oc get csv
```

**List available Operators from OperatorHub:**
```bash
oc get packagemanifests -n openshift-marketplace
```

**Inspect an Operator's install modes, channels, versions:**
```bash
oc describe packagemanifests <operator_name> -n openshift-marketplace
```

**Filter by specific catalog:**
```bash
oc get packagemanifest \
  --selector=catalog=<catalogsource_name> \
  --field-selector metadata.name=<operator_name> \
  -n <catalog_namespace> -o yaml
```

**Grant edit role for self-service Operator usage:**
```bash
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
  config:
    env: [...]
    envFrom: [...]
    volumes: [...]
    volumeMounts: [...]
    tolerations: [...]
    resources: {requests: {...}, limits: {...}}
    nodeSelector: {key: value}
```

**Pin to a specific version (requires Manual approval):**
```yaml
spec:
  channel: stable-3.7
  installPlanApproval: Manual
  startingCSV: example-operator.v3.7.10
```

**AWS STS config in Subscription:**
```yaml
spec:
  config:
    env:
    - name: ROLEARN
      value: "<role_arn>"
```

**Entra Workload ID config in Subscription:**
```yaml
spec:
  config:
    env:
    - name: CLIENTID
      value: "<client_id>"
    - name: TENANTID
      value: "<tenant_id>"
    - name: SUBSCRIPTIONID
      value: "<subscription_id>"
```

**Verify installation:**
```bash
oc describe subscription <subscription_name> -n <namespace>
oc describe operatorgroup <operatorgroup_name> -n <namespace>
```

## Relationships

- **OLM (Operator Lifecycle Manager)**: The backend that manages Operator installation, upgrades, and lifecycle — Subscriptions, CSVs, and InstallPlans are all OLM resources.
- **OperatorHub**: The discovery UI frontend that works with OLM; sources from CatalogSources.
- **RBAC / Permissions**: Cluster admins must delegate Operator installation permissions; the `edit` role grants self-service instance management.
- **Cloud Provider Auth**: AWS STS and Microsoft Entra Workload ID clusters require special Subscription config and Manual approval strategy.
- **CatalogSource / openshift-marketplace**: The namespace housing default catalog sources that PackageManifests are read from.
- **InstallPlan**: Created by OLM when Manual approval is set; must be approved to complete installation or upgrade.

## Exam-Relevant Points

- `oc get packagemanifests -n openshift-marketplace` lists all available Operators — know this command.
- **Only one OperatorGroup per namespace** — this is a hard constraint.
- For `SingleNamespace` mode, you must create an OperatorGroup manually (CLI); the web console handles this automatically.
- For `AllNamespaces` mode, `openshift-operators` namespace already has `global-operators` group — skip OperatorGroup creation.
- The `Subscription` object requires: `channel`, `name`, `source`, `sourceNamespace`.
- To install a **specific version**: set `startingCSV` and `installPlanApproval: Manual`.
- **Manual approval in a namespace affects all Operators in that namespace** — they all update together. Use separate namespaces for independent updates.
- AWS STS / Entra Workload ID clusters **must use Manual approval** for Operator subscriptions.
- The `config` section of a Subscription can set `env`, `envFrom`, `volumes`, `volumeMounts`, `tolerations`, `resources`, and `nodeSelector` on the Operator pod.
- After installation, CSV status should show **Succeeded** in the target namespace (or **Copied** in other namespaces for AllNamespaces mode).
- The `edit` role is what grants users self-service ability to create Operator-managed application instances.

