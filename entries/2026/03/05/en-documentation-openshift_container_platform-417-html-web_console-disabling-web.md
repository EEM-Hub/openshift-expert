---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/disabling-web-console
source: sources/en-documentation-openshift_container_platform-417-html-web_console-disabling-web.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:25

## Overview
This page describes how to disable the OpenShift Container Platform web console by modifying the `consoles.operator.openshift.io` cluster resource. It is a short, focused procedure involving a single `oc edit` command and a change to the `managementState` field.

## Key Concepts
- The web console is managed by the **Console operator**, represented by the `consoles.operator.openshift.io` custom resource.
- The `managementState` field on the Console resource controls whether the web console is active. It accepts three values:
  - **`Managed`** – Console is enabled and managed by the cluster (default).
  - **`Unmanaged`** – Console is running but the operator does not reconcile it; the administrator takes responsibility.
  - **`Removed`** – Console is disabled entirely.
- The resource is cluster-scoped; there is a single instance named `cluster`.

## Commands and Syntax

**Edit the Console operator resource:**
```bash
oc edit consoles.operator.openshift.io cluster
```

**Resulting YAML to disable the console:**
```yaml
apiVersion: operator.openshift.io/v1
kind: Console
metadata:
  name: cluster
spec:
  managementState: Removed
```

## Relationships
- **Console Operator** – This is the operator that deploys and manages the web console; the `consoles.operator.openshift.io` resource is its primary configuration CR.
- **Operator management patterns** – The `managementState` field (`Managed`/`Unmanaged`/`Removed`) is a common pattern across many OpenShift operators (e.g., the same pattern applies to the DNS operator, image registry operator, etc.).
- **Cluster administration** – Disabling the web console is relevant to hardened or headless clusters where only CLI (`oc`) or API access is permitted.

## Exam-Relevant Points
- To disable the web console, set `spec.managementState: Removed` on the `consoles.operator.openshift.io/cluster` resource.
- The three valid values for `managementState` are **Managed**, **Unmanaged**, and **Removed** – know what each means.
- The command to edit this resource is `oc edit consoles.operator.openshift.io cluster`.
- The resource API group is `operator.openshift.io/v1`, kind `Console`, and the instance is always named `cluster`.

