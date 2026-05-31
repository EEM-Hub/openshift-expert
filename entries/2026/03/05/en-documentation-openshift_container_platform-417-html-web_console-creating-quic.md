---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/creating-quick-start-tutorials
source: sources/en-documentation-openshift_container_platform-417-html-web_console-creating-quic.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:24

## Overview
This page covers how to create and contribute quick start tutorials for the OpenShift Container Platform web console. Quick starts are guided, task-based tutorials accessible from the Help menu that walk users through tasks like deploying applications or installing Operators. They are defined as `ConsoleQuickStart` custom resources and can be contributed by Operators and cluster administrators.

## Key Concepts
- **Quick start** — A guided tutorial consisting of multiple tasks, each with multiple steps, rendered in a side panel of the web console
- **ConsoleQuickStart** — The custom resource (CR) kind used to define quick starts; API group is `console.openshift.io/v1`
- **Quick start components**: Card (catalog tile), Introduction, Task headings, Check your work module, Hints (animations), Navigation buttons
- **Check your work module** — A yes/no confirmation after each task; "No" prompts the user to retry
- **Hints/Highlighting** — Markdown syntax `[link text]{{highlight element-id}}` that animates a UI element to guide the user
- **accessReviewResources** — YAML section that restricts quick start visibility based on RBAC (user must have specified verb on specified resources)
- **nextQuickStart** — Links one quick start to another by referencing the CR `name` (not `displayName`)
- **Icons** — Custom icons provided as base64-encoded SVG in the `icon` field
- **Markdown support** — Quick start content is written in markdown, converted to HTML; supports a defined set of HTML tags

## Commands and Syntax

**Export an existing quick start as a template:**
```bash
oc get -o yaml consolequickstart spring-with-s2i > my-quick-start.yaml
```

**Create a quick start from YAML:**
```bash
oc create -f my-quick-start.yaml
```

**View the quick start API documentation:**
```bash
oc explain consolequickstarts
```

**ConsoleQuickStart CR structure (key fields):**
```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleQuickStart
metadata:
  name: spring-with-s2i
spec:
  displayName: Get started with Spring
  description: 'Import a Spring Application from git, build, and deploy it onto OpenShift.'
  durationMinutes: 10
  icon: >-
    data:image/svg+xml;base64,<base64-encoded-svg>
  introduction: >-
    **Spring** is a Java framework...
  tasks:
    - title: Run the Spring application
      summary:
        success: Your Spring application is running.
        failed: Try the steps again.
  conclusion: >-
    Your Spring application is deployed and ready.
  nextQuickStart:
    - add-healthchecks
  accessReviewResources:
    - group: helm.openshift.io
      resource: helmchartrepositories
      verb: create
```

**Highlighting/hint markdown syntax:**
```
[Perspective switcher]{{highlight qs-perspective-switcher}}
[Home]{{highlight qs-nav-home}}
[Operators]{{highlight qs-nav-operators}}
[Workloads]{{highlight qs-nav-workloads}}
[Networking]{{highlight qs-nav-networking}}
[Storage]{{highlight qs-nav-storage}}
```

**RBAC example — restrict to users who can install Operators:**
```yaml
accessReviewResources:
  - group: operators.coreos.com
    resource: operatorgroups
    verb: list
  - group: packages.operators.coreos.com
    resource: packagemanifests
    verb: list
```

## Relationships
- **Web Console** — Quick starts are a feature of the OCP web console, accessible from both Administrator and Developer perspectives
- **Custom Resources / CRDs** — Quick starts are defined as CRs (`ConsoleQuickStart`), following the same patterns as other console customization CRs
- **RBAC** — Access control for quick starts leverages the standard Kubernetes RBAC model via `accessReviewResources`
- **Operators** — Operators can bundle quick starts to onboard users to their functionality; access can be gated on Operator-related permissions (OperatorGroups, PackageManifests)
- **Helm** — Example shows gating access based on `HelmChartRepository` create permissions

## Exam-Relevant Points
- Quick starts are defined by the `ConsoleQuickStart` custom resource in API group `console.openshift.io/v1`
- Cluster administrator privileges are required to contribute quick starts
- Use `oc explain consolequickstarts` to view the quick start API schema
- The `accessReviewResources` field controls which users can see a quick start based on RBAC permissions
- The `nextQuickStart` field references quick starts by their CR `name`, not `displayName`
- Quick start content supports markdown with a specific set of allowed HTML tags
- The highlighting feature uses `{{highlight <element-id>}}` syntax to animate UI components
- Icons are embedded as base64-encoded SVG data URIs in the `icon` field

