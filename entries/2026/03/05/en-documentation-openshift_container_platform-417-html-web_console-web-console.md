---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/web-console
source: sources/en-documentation-openshift_container_platform-417-html-web_console-web-console.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:26

## Overview
This page covers how to access the OpenShift Container Platform web console — a browser-based UI that allows developers to visualize, browse, and manage project contents. It describes prerequisites, where the console runs, and how to obtain login credentials.

## Key Concepts
- The web console is a **browser-based UI** for managing OpenShift clusters
- The web console runs as a **pod on the control plane node** (not a standalone service)
- Static assets for the console are served by that pod
- The default administrative user is **kubeadmin** with a generated password
- JavaScript and WebSocket support are required in the browser

## Commands and Syntax
- **Get web console URL for an existing cluster:**
  ```
  oc whoami --show-console
  ```
- **Set kubeconfig after install:**
  ```
  export KUBECONFIG=<install_directory>/auth/kubeconfig
  ```
- The `auth` directory (under the install assets dir) contains:
  - `kubeadmin-password` — the generated admin password
  - `kubeconfig` — cluster access config file

## Relationships
- **Installation**: Console URL and credentials are output by `openshift-install create cluster`
- **Authentication**: Ties into kubeadmin identity provider; kubeconfig file is specific to the generated ISO image
- **CLI**: `oc` CLI and web console are complementary access methods to the same cluster
- **Feature Gates**: Feature sets can be enabled via the web console

## Exam-Relevant Points
- The web console runs **as a pod on control plane nodes** — not as a separate service
- Default console URL pattern: `https://console-openshift-console.apps.<cluster>.<domain>`
- Use `oc whoami --show-console` to discover the console URL on an existing cluster
- The `auth/` directory contains both `kubeconfig` and `kubeadmin-password`
- The `kubeconfig` is tied to the specific generated ISO image
- During bootstrap, you can log in to the console as the `core` user using the kubeadmin password

