---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/openshift-cli-manager
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-openshift-cli-m.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:40

## Overview
The CLI Manager Operator is a Technology Preview feature in OpenShift Container Platform that streamlines the installation and management of CLI plugins for the `oc` CLI, particularly useful in disconnected (air-gapped) environments. It integrates with Krew (the Kubernetes plugin manager) and allows cluster administrators to add custom plugin resources that users can then install and update.

## Key Concepts
- **Technology Preview only** — not supported under production SLAs, not recommended for production use
- Enables CLI plugin management in both **connected and disconnected** environments
- Cluster administrators add plugins; users install/update them via Krew
- Makes **Krew compatible with `oc`** (Krew also works with `oc` without the operator)
- Plugins are defined as `Plugin` custom resources (API: `config.openshift.io/v1alpha1`, kind: `Plugin`)
- Requires its own namespace: `openshift-cli-manager-operator`
- Creates a `CliManager` resource after operator installation
- Exposes a route (`openshift-cli-manager`) used as a custom Krew index
- If using self-signed certificates, the cert must be marked as trusted on the local OS for Krew to work
- Plugin version must follow `v0.0.0` semver format
- Plugins are container-image-based with platform-specific binaries (e.g., `linux/amd64`, `darwin/arm64`)
- `readOnlyRootFilesystem: true` set for pod hardening (as of v0.2.0)

## Commands and Syntax

**Get the route for the custom index:**
```bash
ROUTE=$(oc get route/openshift-cli-manager -n openshift-cli-manager-operator -o=jsonpath='{.spec.host}')
```

**Add custom index to Krew:**
```bash
oc krew index add <custom_index_name> https://$ROUTE/cli-manager
```

**Krew plugin management commands:**
```bash
oc krew update                        # Update Krew indexes
oc krew search                        # List available plugins
oc krew info <plugin_name>            # Get plugin info
oc krew install <plugin_name>         # Install a plugin
oc krew list                          # List installed plugins
oc krew upgrade <plugin_name>         # Update a single plugin
oc krew upgrade                       # Update all plugins
oc krew uninstall <plugin_name>       # Remove a plugin
```

**Plugin resource YAML:**
```yaml
apiVersion: config.openshift.io/v1alpha1
kind: Plugin
metadata:
  name: <plugin_name>
spec:
  description: <description>
  homepage: <url>
  platforms:
  - bin: <path_to_executable>
    files:
    - from: <plugin_file_path>
      to: .
    image: <plugin_image>
    imagePullSecret: <optional_secret>
    platform: linux/amd64   # or darwin/arm64, windows/amd64
  shortDescription: <short_desc>
  version: v1.0.0           # must be v0.0.0 format
```

**Upgrade a plugin resource (admin):**
```bash
oc edit plugin/<plugin_name>
```

**Verify plugin added:**
```bash
oc get plugin/<plugin_name> -o yaml
```

## Relationships
- **Krew** — the underlying plugin manager; CLI Manager Operator adds a custom Krew index for disconnected support
- **OperatorHub** — CLI Manager Operator is installed via OperatorHub with the `tech preview` update channel
- **Disconnected environments** — primary use case; admins pre-load plugins so users can install without internet
- **OpenShift CLI (`oc`)** — the CLI being extended with plugins
- **Routes** — the operator exposes a route serving the plugin index
- **`imagePullSecret`** — connects to registry authentication for private plugin images

## Exam-Relevant Points
- CLI Manager Operator is **Technology Preview** — not for production
- Namespace must be `openshift-cli-manager-operator`
- Requires `cluster-admin` role to install the operator and add plugins
- Krew works with `oc` even without the CLI Manager Operator installed
- The custom index URL pattern: `https://$ROUTE/cli-manager`
- Plugin API group: `config.openshift.io/v1alpha1`, kind: `Plugin`
- Version releases: 0.1.0 (Nov 2024), 0.1.1 (Mar 2025), 0.2.0 (Dec 2025)
- Uninstalling requires both removing the operator AND optionally deleting the namespace
- Self-signed certs must be trusted at the OS level for Krew to work

