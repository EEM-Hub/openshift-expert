---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/configuring-web-console
source: sources/en-documentation-openshift_container_platform-417-html-web_console-configuring-w.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:24

## Overview
This page covers how to configure the OpenShift Container Platform web console, specifically editing the `console.config.openshift.io` cluster resource to set logout redirect URLs and disabling quick start tutorials via the Administrator perspective.

## Key Concepts
- The web console is configured through the `console.config.openshift.io` cluster-scoped resource (named `cluster`)
- **Logout redirect URL** (`spec.authentication.logoutRedirect`): controls where users go after logging out; enables single logout (SLO) through the identity provider
- If no `logoutRedirect` is set, users return to the default web console login page
- **consoleURL** (`status.consoleURL`): reflects the web console's URL (can be customized separately)
- **Quick starts** can be individually enabled or disabled through the Administrator perspective UI

## Commands and Syntax

Edit the console configuration:
```bash
oc edit console.config.openshift.io cluster
```

Resource structure:
```yaml
apiVersion: config.openshift.io/v1
kind: Console
metadata:
  name: cluster
spec:
  authentication:
    logoutRedirect: ""   # URL after logout; enables SSO SLO
status:
  consoleURL: ""         # Web console URL (read-only here)
```

Disable quick starts via UI:
1. **Administrator** perspective → **Administration** → **Cluster Settings**
2. **Configuration** tab → select **Console** resource (the one described as `operator.openshift.io`)
3. **Action** → **Customize** → **General** tab → **Quick starts** section
4. Move items between Enabled/Disabled lists using arrow buttons

## Relationships
- **Identity providers / OAuth**: `logoutRedirect` ties into SSO/SLO configuration
- **Console Operator** (`operator.openshift.io`): the operator that manages the console; quick start disabling is done through its configuration resource (distinct from `config.openshift.io`)
- **Custom console URL**: `consoleURL` customization is covered in a separate topic
- **Quick starts**: part of the guided tutorial framework in the web console

## Exam-Relevant Points
- The resource to edit is `console.config.openshift.io cluster` — know the exact command
- There are **two** Console resources: one under `config.openshift.io` (edited via `oc edit`) and one under `operator.openshift.io` (used in the UI for quick start configuration)
- `logoutRedirect` enables **single logout (SLO)** through the identity provider — likely tested in authentication/SSO scenarios
- Disabling quick starts requires **cluster administrator** permissions
- The console resource name is always `cluster` (singleton pattern common across OCP global config resources)

