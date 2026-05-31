---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.15/html/cli_tools/openshift-cli-oc
source: sources/en-documentation-openshift_container_platform-415-html-cli_tools-openshift-cli-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:13

## Overview
This page covers the OpenShift CLI (`oc`), the primary command-line tool for managing OpenShift Container Platform clusters. It details installation methods across platforms (Linux, Windows, macOS), authentication procedures, and basic usage commands for project and application management.

## Key Concepts
- The `oc` CLI is the primary tool for managing OCP projects and applications from the terminal
- `oc` is ideal for: working with source code, scripting operations, and managing projects when the web console is unavailable
- The `oc` binary must match the cluster version — earlier versions cannot complete all commands for OCP 4.15
- When `oc` runs inside a pod without a namespace specified, it defaults to the pod's namespace
- Authentication headers are only sent over HTTPS transport
- HTTP proxy access is supported via `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variables
- The `--web` flag for `oc login` runs a localhost HTTP server (not HTTPS) — use with caution on multi-user workstations

## Commands and Syntax

**Installation:**
- Binary download: `tar xvf <file>`, then move `oc` to a directory on `PATH`
- RPM (RHEL 8 only, not RHEL 9): `yum install openshift-clients` (requires subscription and enabling `rhocp-4.15-for-rhel-8-x86_64-rpms` repo)
- Homebrew (macOS): `brew install openshift-cli`
- Web console: **?** → **Command Line Tools** → download appropriate binary

**Authentication:**
- `oc login -u user1` — interactive login with username/password
- `oc login <cluster_url> --web` — browser-based login (opens browser automatically)
- `oc login <cluster_url> --web --callback-port 8280` — specify callback port
- Copy login command from web console (top-right username dropdown → **Copy login command**) — includes token

**Common operations:**
- `oc new-project my-project` — create a project
- `oc new-app https://github.com/sclorg/cakephp-ex` — create an app from source
- `oc get pods -o wide` — list pods with extended info
- `oc logs <pod-name>` — view pod logs
- `oc project` — show current project
- `oc status` — show project status (services, deployments, build configs)
- `oc api-resources` — list supported API resources
- `oc help` — general help
- `oc <command> --help` — help for a specific command
- `oc explain <resource>` — describe fields of a resource

## Relationships
- **Web Console**: Alternative interface; also provides CLI download links and "Copy login command" feature
- **Projects/Namespaces**: `oc` operates within the context of a project; `oc new-project` creates them
- **Source-to-Image (S2I)**: `oc new-app` with a Git URL triggers S2I builds
- **RBAC/Authentication**: `oc login` authenticates via identity providers configured on the cluster
- **Subscription Manager**: RPM installation requires an active OCP subscription via RHSM
- **kubectl**: `oc` extends `kubectl` with OpenShift-specific commands (projects, new-app, etc.)

## Exam-Relevant Points
- **RPM install is NOT supported on RHEL 9** — must use binary download instead
- The `oc` version must match the cluster version (earlier versions are incompatible)
- `oc login --web` uses HTTP (not HTTPS) on localhost — security warning for shared workstations
- `oc status --suggest` provides additional recommendations beyond basic status
- Proxy environment variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`) are respected by `oc`
- `oc api-resources` shows short names (e.g., `cm` for ConfigMaps, `cs` for ComponentStatus) and whether resources are namespaced
- The web console login command (Copy login command) includes an authentication token — avoids interactive prompts
- macOS arm64 requires a specific binary variant (`OpenShift v4.15 macOS arm64 Client`)
- When running `oc` inside a pod, the pod's namespace is used by default if none is specified

