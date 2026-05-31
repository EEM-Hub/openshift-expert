---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/web-console-overview
source: sources/en-documentation-openshift_container_platform-417-html-web_console-web-console-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:26

## Overview
The OpenShift Container Platform web console is a graphical user interface for visualizing project data and performing administrative, management, and troubleshooting tasks. It runs as pods on control plane nodes in the `openshift-console` project, managed by a `console-operator` pod, and offers two perspectives: **Administrator** and **Developer**.

## Key Concepts
- **Two perspectives**: Administrator and Developer, each tailored to different use cases
- **Default perspective** is automatically determined by the user's role/permissions — admins see Administrator perspective, developers see Developer perspective
- **Perspective switcher** is available only to `cluster-admin` users
- **Web terminal**: embedded command-line terminal available via the Web Terminal Operator (OCP 4.7+)
- **Quick starts**: guided tutorials with user tasks, creatable from both perspectives
- **Topology view**: visual display of applications, components, and workloads in the Developer perspective; shows links to create/import if no workloads exist

## Commands and Syntax
No CLI commands on this page — this covers the web console GUI. Key operational paths:
- Use the **perspective switcher** (top-left dropdown) to toggle between Administrator and Developer
- Use the **Project dropdown** to select or create projects
- Use **Quick Search** in Developer perspective to import components directly

## Relationships
- **console-operator**: manages the web console pods (ties to Operators topic)
- **Operator Hub**: accessible from Administrator perspective (ties to Operator lifecycle management)
- **Identity providers / RBAC**: Administrator perspective manages roles, role bindings, identity providers
- **Monitoring (Prometheus/PromQL)**: both perspectives surface metrics, alerts, dashboards
- **Eclipse Che**: Developer perspective integrates workspaces for code editing
- **Serverless**: Developer perspective can integrate serverless capabilities (Tech Preview)
- **Topology view**: ties to application composition and deployment visualization

## Exam-Relevant Points
- Web console runs as pods on **control plane nodes** in the `openshift-console` project
- Managed by the **`console-operator`** pod
- Default perspective is **role-based**: admin users → Administrator; limited-access users → Developer
- **Perspective switcher requires `cluster-admin`** role
- Web terminal requires the **Web Terminal Operator** and is available from **OCP 4.7+**
- Administrator perspective capabilities: manage workloads, storage, networking, Operators, identity providers, CRDs, resource quotas, cluster updates, monitoring
- Developer perspective capabilities: deploy apps from code/images/Dockerfiles, view Topology, use PromQL for troubleshooting, group and connect components, serverless integration

