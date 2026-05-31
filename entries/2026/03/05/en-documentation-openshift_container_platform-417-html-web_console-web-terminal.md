---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/web-terminal
source: sources/en-documentation-openshift_container_platform-417-html-web_console-web-terminal.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:27

## Overview
The Web Terminal in OpenShift Container Platform 4.17 provides an embedded command-line terminal in the web console, installed via the Web Terminal Operator from OperatorHub. It includes pre-installed CLI tools and automatically authenticates users with their cluster credentials. The terminal is backed by the DevWorkspace Operator (installed as a dependency) and can be configured for timeout, custom images, and network access.

## Key Concepts
- **Web Terminal Operator** — installed from OperatorHub; automatically installs required CRDs including `DevWorkspace` CRD
- **DevWorkspace Operator** — installed automatically as a dependency of the Web Terminal Operator; is a standalone Operator that may be used by other Operators
- **DevWorkspace CR** — one per user; defines the user's web terminal status and container image components; created in the selected project (or `openshift-terminal` for cluster admins)
- **Pre-installed CLI tools**: `oc`, `kubectl`, `odo`, `kn`, `tkn`, `helm`, `subctl`
- The terminal automatically logs you in with your credentials and has the context of your current project
- Command history persists across multiple terminal sessions
- The terminal remains open until closed or the browser window/tab is closed
- Cluster admins are always assigned to the `openshift-terminal` project and cannot choose another

## Commands and Syntax

**Uninstalling DevWorkspace resources:**
```bash
oc delete devworkspaces.workspace.devfile.io --all-namespaces --all --wait
oc delete devworkspaceroutings.controller.devfile.io --all-namespaces --all --wait
```

**Removing DevWorkspace CRDs:**
```bash
oc delete customresourcedefinitions.apiextensions.k8s.io devworkspaceroutings.controller.devfile.io
oc delete customresourcedefinitions.apiextensions.k8s.io devworkspaces.workspace.devfile.io
oc delete customresourcedefinitions.apiextensions.k8s.io devworkspacetemplates.workspace.devfile.io
oc delete customresourcedefinitions.apiextensions.k8s.io devworkspaceoperatorconfigs.controller.devfile.io
```

**Removing webhooks and deployment:**
```bash
oc delete deployment/devworkspace-webhook-server -n openshift-operators
oc delete mutatingwebhookconfigurations controller.devfile.io
oc delete validatingwebhookconfigurations controller.devfile.io
```

**NetworkPolicy for web terminal (required when network policies exist):**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-openshift-console
spec:
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: openshift-console
  podSelector: {}
  policyTypes:
  - Ingress
```
A similar policy is needed for `openshift-operators` namespace.

## Relationships
- **OperatorHub / OLM** — Web Terminal Operator is installed via OperatorHub; Automatic approval strategy delegates upgrades to OLM
- **DevWorkspace Operator** — a dependency; also used by other tools (e.g., OpenShift Dev Spaces / Eclipse Che)
- **NetworkPolicy** — clusters with restrictive network policies must allow ingress from `openshift-console` and `openshift-operators` namespaces for terminals to function
- **Console operator (`operator.openshift.io`)** — cluster-wide timeout and image defaults are configured through the Console configuration resource under Cluster Settings
- **Namespaces** — Operator installed in `openshift-operators`; admin terminals run in `openshift-terminal`

## Exam-Relevant Points
- Web Terminal Operator requires **cluster administrator permissions** to install
- The Operator is installed in the **`openshift-operators`** namespace with **All namespaces** scope
- The **DevWorkspace Operator is automatically installed as a dependency** — do not install it separately
- Uninstalling the Web Terminal Operator does **NOT** remove CRDs or managed resources automatically — manual cleanup is required
- If you remove `devworkspace-webhook-server` deployment **without** removing the mutating/validating webhooks, `oc exec` commands will fail cluster-wide
- Network policies must allow ingress from both `openshift-console` and `openshift-operators` namespaces or the terminal will hang with a "context deadline exceeded" error
- Cluster admins' DevWorkspace CRs are always created in the **`openshift-terminal`** project (no choice)
- The uninstall is a **two-step process**: remove Web Terminal Operator first, then DevWorkspace Operator (only if no other Operators depend on it)
- DevWorkspace CRDs use **conversion webhooks** — failing to remove them can cause cluster issues

