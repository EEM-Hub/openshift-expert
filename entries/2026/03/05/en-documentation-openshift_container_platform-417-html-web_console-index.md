---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/index
source: sources/en-documentation-openshift_container_platform-417-html-web_console-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:26

## Overview
The OpenShift Container Platform web console is the browser-based graphical interface for managing and interacting with OpenShift clusters. This landing page introduces the web console documentation section for OCP 4.17, covering how to access and customize the console.

## Key Concepts
- The **web console** is the primary GUI for OpenShift Container Platform, providing access to cluster management, workload deployment, monitoring, and administration tasks
- The console is available out-of-the-box with every OCP installation
- Key areas of the console include the **Administrator** perspective and the **Developer** perspective, each tailored to different user roles
- The console supports **customization** — cluster admins can modify branding, add custom links, notification banners, and console plugins

## Commands and Syntax
- Access the web console URL via:
  ```bash
  oc whoami --show-console
  ```
- Log in using `kubeadmin` credentials (initial install) or configured identity providers
- Console route is typically: `https://console-openshift-console.apps.<cluster_domain>`

## Relationships
- **Authentication & Authorization**: Console access is governed by OAuth and RBAC — users see only what their roles permit
- **oc CLI**: The console and `oc` CLI are complementary interfaces to the same API server
- **Console Plugins**: Operators can extend the console via the `ConsolePlugin` custom resource (dynamic plugins)
- **Monitoring**: The console integrates Prometheus/Alertmanager dashboards for observability
- **Developer Perspective**: Connects to Topology, Pipelines (Tekton), and Serverless workflows

## Exam-Relevant Points
- The web console has two main perspectives: **Administrator** and **Developer**
- The console URL can be retrieved with `oc whoami --show-console`
- Default login after installation uses the `kubeadmin` user
- The console is served by the `console-openshift-console` deployment in the `openshift-console` namespace
- Console customization is done via the `Console` operator config (`operator.openshift.io/v1`) and resources like `ConsoleLink`, `ConsoleNotification`, and `ConsoleCLIDownload`
- The console route is automatically created during cluster installation under the `apps` subdomain

