---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/architecture/admission-plug-ins
source: sources/en-documentation-openshift_container_platform-417-html-architecture-admission-pl.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:21

## Overview
Admission plugins in OpenShift Container Platform intercept API requests after authentication and authorization to enforce policies such as security, resource limits, and configuration requirements. They run sequentially in an admission chain, and the chain can be extended dynamically using webhook admission plugins that call external webhook servers.

## Key Concepts
- **Admission chain**: Plugins run in sequence; if any plugin rejects a request, the entire chain aborts and returns an error
- **Two types of webhook admission plugins**: mutating (runs first, can modify resources and validate) and validating (runs after mutating, validates only)
- **Default plugins**: OCP 4.17 ships with a large set of default validating and mutating plugins that are required for proper cluster functioning
- **Webhook parallelism**: When webhooks are called, they are called in parallel; all must approve or the request is denied (only the first denial reason is returned)
- **Failure policy**: Webhooks can be configured with `Fail` (deny on error) or `Ignore` (accept on error); `Ignore` can cause unpredictable behavior
- **TLS required**: Communication between webhook admission plugin and webhook server must use TLS
- **Maximum webhook timeout**: 13 seconds (cannot be changed)
- **Highly privileged projects** (`default`, `kube-public`, `kube-system`, `openshift`, `openshift-infra`, `openshift-node`, and projects with `openshift.io/run-level` label `0` or `1`) bypass admission plugins like pod security admission, SCCs, cluster resource quotas, and image reference resolution

## Commands and Syntax

**Webhook configuration resources:**
- `MutatingWebhookConfiguration` (kind) — `admissionregistration.k8s.io/v1beta1`
- `ValidatingWebhookConfiguration` (kind) — `admissionregistration.k8s.io/v1beta1`

**Key fields in webhook config:**
```yaml
webhooks:
- name: <webhook_name>
  clientConfig:
    service:
      namespace: default
      name: kubernetes
      path: <webhook_url>
    caBundle: <ca_signing_certificate>   # PEM-encoded, base64
  rules:
  - operations: [create, update, delete, connect]
    apiGroups: [""]
    apiVersions: ["*"]
    resources: [<resource>]
  failurePolicy: Fail | Ignore
  sideEffects: None
```

**Deploying a dynamic webhook (high-level procedure):**
1. Build and publish webhook server container image
2. Create CA key/cert, sign webhook server's CSR
3. `oc new-project my-webhook-namespace`
4. Define and apply RBAC rules: `oc auth reconcile -f rbac.yaml`
5. Deploy webhook as DaemonSet: `oc apply -f webhook-daemonset.yaml`
6. Create TLS secret: `oc apply -f webhook-secret.yaml`
7. Create ServiceAccount and Service: `oc apply -f webhook-service.yaml`
8. Register as aggregated API server via `APIService` resource
9. Create the `ValidatingWebhookConfiguration` or `MutatingWebhookConfiguration`

## Relationships
- **Security Context Constraints (SCCs)**: `security.openshift.io/SecurityContextConstraint` is a default admission plugin
- **Resource Quotas**: Both `ResourceQuota` and `quota.openshift.io/ClusterResourceQuota` are default validating plugins
- **RBAC**: Webhook servers use RBAC for access control; `system:auth-delegator` ClusterRole is used for authentication delegation
- **API Server**: Admission plugins are part of the API server request processing pipeline (after authn/authz, before persistence)
- **Pod Security**: Pod security admission does not work in highly privileged projects
- **Aggregated API Servers**: Webhook servers are typically configured as aggregated API servers for internal credential use and RBAC integration
- **SR-IOV, Scheduling, Networking**: Specific default plugins handle network policy, node selectors, tolerations, and ingress

## Exam-Relevant Points
- Mutating admission plugins run **before** validating admission plugins
- If **any** plugin in the admission chain rejects, the **entire chain** is aborted
- The maximum webhook timeout is **13 seconds** and **cannot be changed**
- `failurePolicy: Ignore` unconditionally accepts requests when the webhook is unavailable — this is risky
- Default projects (`default`, `kube-public`, `kube-system`, `openshift`, `openshift-infra`, `openshift-node`) are highly privileged and **bypass** admission plugin functionality like SCCs, pod security admission, and cluster resource quotas
- Webhook communication **must** use TLS
- When multiple webhooks deny a request, only the **first denial reason** is returned
- Common webhook use cases: namespace reservation, SR-IOV network resource limiting, toleration definitions, pod priority class validation
- The two webhook configuration resource kinds are `MutatingWebhookConfiguration` and `ValidatingWebhookConfiguration`
- Webhooks are called **in parallel**, not sequentially (the overall mutating/validating phases are sequential, but webhooks within each phase run in parallel)

