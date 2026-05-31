---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/openshift-cli-oc
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-openshift-cli-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:41

## Overview
This page covers the OpenShift CLI (`oc`), the primary command-line tool for managing OpenShift Container Platform clusters. It details installation methods across Linux, Windows, and macOS, authentication/login procedures, basic usage commands, and the complete developer and administrator command references.

## Key Concepts
- The `oc` CLI is built on top of `kubectl` but adds OpenShift-specific commands (e.g., `oc new-app`, `oc new-project`, `oc login`)
- `oc` must match the cluster version — earlier versions of `oc` cannot complete all commands for OCP 4.17
- When `oc` runs inside a pod without specifying a namespace, the pod's namespace is used by default
- Proxy support via `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variables; authentication headers only sent over HTTPS
- Web-based login (`--web` flag) runs a localhost HTTP server — use with caution on multi-user workstations
- You can generate an `oc login` command (with token) from the web console via **Copy login command** in the username dropdown
- `oc explain` provides documentation for any resource attribute directly from the cluster's API schema

## Commands and Syntax

### Installation
```bash
# Linux/macOS - download and extract
tar xvf <file>
# Move oc to PATH

# RPM install (RHEL 8 only, not RHEL 9)
subscription-manager register
subscription-manager repos --enable="rhocp-4.17-for-rhel-8-x86_64-rpms"
yum install openshift-clients

# macOS Homebrew
brew install openshift-cli
```

### Authentication
```bash
oc login -u user1                          # Interactive login
oc login <cluster_url> --web               # Browser-based login
oc login <cluster_url> --web --callback-port 8280  # Custom callback port
```

### Core Developer Commands
```bash
oc new-project my-project                  # Create project
oc new-app https://github.com/sclorg/cakephp-ex  # Create app from source
oc get pods -o wide                        # List pods with details
oc logs <pod-name>                         # View pod logs
oc project                                 # View current project
oc status                                  # Project status (services, deployments, builds)
oc api-resources                           # List supported API resources
```

### Help System
```bash
oc help                                    # General help
oc <command> --help                        # Command-specific help
oc explain <resource>                      # Resource documentation from API
```

## Relationships
- **kubectl compatibility**: `oc` extends `kubectl` — all `kubectl` commands work with `oc`, but `oc` adds OpenShift-specific functionality (projects, builds, routes, image streams)
- **Web console**: The CLI and web console are complementary; login tokens can be generated from the web console for CLI use
- **Projects/Namespaces**: `oc new-project` creates an OpenShift project (a Kubernetes namespace with additional annotations)
- **Build and deployment**: `oc new-app` ties together BuildConfigs, DeploymentConfigs, Services, and ImageStreams
- **RBAC**: CLI operations are governed by the same RBAC rules as web console actions
- **RPM repos**: Installing via RPM requires an active OpenShift subscription and RHEL 8 (not RHEL 9)

## Exam-Relevant Points
- `oc` must be version-matched to the cluster — always download the version matching your OCP release
- RPM installation of `oc` is **not supported on RHEL 9** — must use binary download instead
- `oc login --web` uses HTTP (not HTTPS) on localhost — security concern on shared workstations
- `oc explain <resource>` retrieves documentation directly from the cluster's API, useful for exploring resource fields
- Proxy environment variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`) are respected by `oc`; auth headers only sent over HTTPS
- `oc new-project` both creates and switches to the new project
- `oc status --suggest` provides additional diagnostic details
- The web console's **? → Command Line Tools** menu provides download links for `oc` matching the cluster version
- macOS arm64 requires a specific binary variant (not x86_64)
- Homebrew formula name is `openshift-cli` (not `oc`)

