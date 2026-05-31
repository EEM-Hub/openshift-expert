---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/index
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:39

## Overview
This is the landing page for the CLI tools section of OpenShift Container Platform 4.17 documentation. It serves as an index for content about installing, configuring, and using command-line tools, including a CLI command reference with examples.

## Key Concepts
- OpenShift Container Platform provides dedicated **command-line tools** (CLI) for cluster interaction
- The CLI tools documentation covers **installation**, **configuration**, and **usage**
- A **command reference** with examples is included in the full documentation set
- This applies to OCP 4.17 (with versions available back to 3.0)

## Commands and Syntax
No specific commands are provided on this index page. The full documentation set covers:
- CLI tool installation procedures
- CLI configuration
- Command reference and usage examples

## Relationships
- **oc (OpenShift CLI)**: The primary CLI tool for interacting with OCP clusters
- **odo**: Developer-focused CLI for application development on OpenShift
- **kn (Knative CLI)**: CLI for Serverless workloads
- **tkn (Tekton CLI)**: CLI for OpenShift Pipelines
- **helm**: Chart-based application management
- **oc-mirror**: For mirroring container images for disconnected installs
- Connects to broader OCP administration, developer workflows, and cluster management topics

## Exam-Relevant Points
- OpenShift provides **its own CLI tools** beyond just `kubectl` — the `oc` command is the primary interface
- Know that CLI tools must be **installed and configured** separately from the cluster itself
- The CLI tools documentation is a distinct section in the OCP docs, reflecting their importance as a core operational interface
- Multiple specialized CLI tools exist for different workload types (Serverless, Pipelines, etc.)

