---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:59

## Overview
The Console APIs page is a reference guide for OpenShift Container Platform 4.17 that documents the console API objects and their detailed specifications. This is a top-level index page for the Console APIs section, providing access to the individual API resource documentation.

## Key Concepts
- **Console APIs** are a category of API objects specific to OpenShift (not upstream Kubernetes) that control and extend the OpenShift web console
- These APIs manage console-related custom resources such as console plugins, notifications, links, and other UI customizations
- Console APIs are part of the `console.openshift.io` API group

## Commands and Syntax
No specific commands or syntax are provided on this index page. Individual Console API resources (e.g., `ConsoleCLIDownload`, `ConsoleLink`, `ConsoleNotification`, `ConsolePlugin`, `ConsoleQuickStart`, `ConsoleYAMLSample`, `ConsoleExternalLogLink`) would be documented in sub-pages.

## Relationships
- **Web Console**: Console APIs directly configure and extend the OpenShift web console experience
- **Operator APIs**: Console plugins are often installed and managed by Operators
- **Cluster Administration**: Console customizations (links, notifications, downloads) are cluster-admin concerns
- **OLM (Operator Lifecycle Manager)**: Operators can register console plugins through OLM integration

## Exam-Relevant Points
- Console APIs are **OpenShift-specific** — they do not exist in upstream Kubernetes
- They belong to the `console.openshift.io` API group
- Key console API resources to know: `ConsolePlugin` (extends console with dynamic plugins), `ConsoleLink` (adds custom links), `ConsoleNotification` (banner notifications), `ConsoleCLIDownload` (CLI tool download links), `ConsoleQuickStart` (guided tutorials)
- Understanding that the OpenShift web console is extensible via these API objects is a differentiator from vanilla Kubernetes

