---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis/subscription-operators-coreos-com-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis-subscrip.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:19

## Overview

The Subscription resource (`operators.coreos.com/v1alpha1`) is an OLM (Operator Lifecycle Manager) API object that keeps operators up to date by tracking changes to CatalogSources. It defines which operator to install, from which catalog, on which channel, and how updates should be approved. The Subscription spec also supports deep configuration of the operator's runtime environment including resource limits, environment variables, scheduling constraints (affinity/anti-affinity, tolerations, node selectors), and volume mounts.

## Key Concepts

- **Subscription** is the primary mechanism for installing and updating operators via OLM
- API group: `operators.coreos.com/v1alpha1`, kind: `Subscription`
- Required top-level fields: `metadata` and `spec`
- **spec required fields**: `name`, `source`, `sourceNamespace`
- **spec.channel**: specifies the update channel to subscribe to (e.g., `stable`, `fast`)
- **spec.installPlanApproval**: must be either `"Automatic"` or `"Manual"` — controls whether operator updates are applied automatically or require manual approval
- **spec.startingCSV**: optionally pins the initial ClusterServiceVersion to install
- **spec.source**: name of the CatalogSource providing the operator
- **spec.sourceNamespace**: namespace where the CatalogSource resides
- **spec.config** (SubscriptionConfig): allows overriding operator pod scheduling and runtime settings:
  - `env` / `envFrom`: inject environment variables into operator containers
  - `resources`: set compute resource requests/limits (immutable after creation)
  - `nodeSelector`: constrain which nodes the operator pods run on
  - `tolerations`: allow pods to schedule on tainted nodes
  - `affinity`: full node/pod affinity and anti-affinity rules
  - `volumes` / `volumeMounts`: mount additional volumes into operator containers
  - `annotations`: add annotations to operator deployments, pods, and API services
  - `selector`: label selector for pods to be configured

## Commands and Syntax

**Minimal Subscription YAML:**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: my-operator
  namespace: openshift-operators
spec:
  name: my-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  channel: stable
  installPlanApproval: Automatic
```

**Subscription with config overrides:**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: my-operator
  namespace: openshift-operators
spec:
  name: my-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  channel: stable
  installPlanApproval: Manual
  config:
    resources:
      requests:
        memory: "256Mi"
        cpu: "100m"
    nodeSelector:
      node-role.kubernetes.io/infra: ""
    tolerations:
      - key: "node-role.kubernetes.io/infra"
        operator: "Exists"
        effect: "NoSchedule"
    env:
      - name: LOG_LEVEL
        value: "debug"
```

## Relationships

- **CatalogSource**: the `source` and `sourceNamespace` fields point to a CatalogSource that provides the operator package
- **InstallPlan**: a Subscription creates InstallPlan objects; `installPlanApproval` controls whether they execute automatically
- **ClusterServiceVersion (CSV)**: the Subscription ultimately resolves to a CSV that describes the operator deployment; `startingCSV` can pin the initial version
- **OperatorGroup**: determines which namespaces an operator installed via Subscription can watch
- **Kubernetes scheduling primitives**: the config section reuses standard Kubernetes affinity, toleration, nodeSelector, and resource APIs

## Exam-Relevant Points

- **Required spec fields** are `name`, `source`, and `sourceNamespace` — forgetting any will fail validation
- **installPlanApproval** has exactly two valid values: `Automatic` and `Manual` — this is a frequently tested distinction
- `Manual` approval means an admin must explicitly approve each InstallPlan before the operator updates
- The `config` block lets you customize operator pod placement (nodeSelector, tolerations, affinity) — important for placing operators on infrastructure nodes
- Environment variables set via `spec.config.env` cannot be updated after creation (immutable)
- Resources set via `spec.config.resources` are also immutable
- The `channel` field determines which update stream the operator follows — switching channels can trigger upgrades
- `startingCSV` is optional and pins to a specific version; without it, the latest in the channel is installed
- Subscriptions belong to the `operators.coreos.com/v1alpha1` API group — know this for `oc api-resources` questions
- Node affinity `requiredDuringSchedulingIgnoredDuringExecution` terms are ORed, while match expressions within a term are ANDed

