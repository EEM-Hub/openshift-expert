---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/kn-cli-tools
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-kn-cli-tools.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:40

## Overview
This page introduces the Knative (`kn`) CLI, which provides a streamlined command-line interface for interacting with Knative components on OpenShift Container Platform as part of OpenShift Serverless. It covers the CLI's key features and points to installation instructions.

## Key Concepts
- **Knative CLI (`kn`)** — a dedicated CLI tool for serverless computing tasks on OpenShift, separate from `oc` and `kubectl`
- Designed for **simplicity and conciseness** when working with serverless workloads
- Covers two major Knative subsystems:
  - **Knative Serving** — services, revisions, traffic-splitting
  - **Knative Eventing** — event sources, triggers
- Supports **sink bindings** to connect existing Kubernetes applications to Knative services
- Has a **flexible plugin architecture** modeled after `kubectl`
- Supports **autoscaling parameter configuration** for Knative services
- Supports **scripted usage** — waiting for operation results, custom rollout/rollback strategies

## Commands and Syntax
No specific commands are shown on this page. The page is a feature overview; actual command syntax is covered in subsequent sections and the Knative CLI installation docs.

- Installation reference: `https://docs.openshift.com/serverless/1.28/install/installing-kn.html`

## Relationships
- **OpenShift Serverless** — `kn` is the primary CLI for this operator-managed capability
- **Knative Serving** — `kn` manages services, revisions, and traffic splitting
- **Knative Eventing** — `kn` manages event sources, triggers, and sink bindings
- **`kubectl` / `oc`** — `kn` complements these CLIs; its plugin architecture mirrors `kubectl`'s
- **Autoscaling** — `kn` can configure autoscaling parameters (ties to Knative Pod Autoscaler / KPA and HPA)

## Exam-Relevant Points
- The `kn` CLI is the designated tool for managing OpenShift Serverless workloads
- `kn` manages both **Serving** (services, revisions, traffic-splitting) and **Eventing** (sources, triggers) components
- `kn` supports **sink bindings** as a mechanism to connect Kubernetes apps to Knative services
- `kn` is extensible via **plugins** (similar to `kubectl` plugin model)
- `kn` supports **autoscaling configuration** directly from the CLI
- `kn` is separate from `oc`; both may be needed on an OpenShift Serverless cluster

