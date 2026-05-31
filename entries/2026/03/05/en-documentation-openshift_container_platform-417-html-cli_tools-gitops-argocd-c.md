---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/gitops-argocd-cli-tools
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-gitops-argocd-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:39

## Overview
This page introduces the GitOps `argocd` CLI, a command-line tool for configuring and managing Red Hat OpenShift GitOps and Argo CD resources. The page is brief, serving primarily as a pointer to installation instructions and additional GitOps resources.

## Key Concepts
- The **GitOps CLI** is the `argocd` command-line tool
- It manages **Red Hat OpenShift GitOps** and **Argo CD** resources from a terminal
- It can be installed on **multiple platforms**
- OpenShift GitOps is Red Hat's supported distribution of Argo CD

## Commands and Syntax
- No specific commands or syntax are provided on this page
- Installation instructions are delegated to the OpenShift GitOps documentation (separate from the OCP docs)

## Relationships
- **Argo CD**: The upstream project that OpenShift GitOps is based on; the CLI is the `argocd` binary
- **OpenShift GitOps Operator**: The operator that deploys and manages Argo CD instances on OpenShift; the CLI complements it
- **oc CLI**: The primary OpenShift CLI; `argocd` is an additional CLI for GitOps-specific workflows
- **GitOps methodology**: Declarative, Git-based infrastructure and application management

## Exam-Relevant Points
- The GitOps CLI tool is called `argocd` (not a separate Red Hat-specific binary)
- OpenShift GitOps is the Red Hat product name; Argo CD is the upstream technology
- The CLI is documented separately from core OCP — installation docs live under the OpenShift GitOps documentation, not the OCP docs
- This is a cross-platform CLI (available on multiple operating systems)

