---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.19
source: sources/en-documentation-red_hat_openshift_gitops-119.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:07



## Overview

Red Hat OpenShift GitOps 1.19 is the GitOps solution for OpenShift built on Argo CD. It provides declarative, Git-driven cluster configuration and application delivery, including progressive delivery via Argo Rollouts and a newer Argo CD Agent architecture for multi-cluster synchronization.

## Key Concepts

- **OpenShift GitOps** is an Operator that installs and manages Argo CD instances on OpenShift clusters
- **Argo CD** is the core engine providing declarative, Git-based application deployment and cluster configuration
- **Argo CD Agent** — a newer architecture enabling agent-based GitOps communication between a control plane and workload clusters
- **ApplicationSets** — resource for managing sets of Argo CD applications, including in non-control-plane namespaces
- **Multitenancy** — GitOps supports multi-tenant configurations with namespace-scoped access control
- **Argo Rollouts** — progressive delivery (canary, blue-green) integrated into the GitOps workflow
- **Declarative cluster configuration** — managing OpenShift cluster state entirely through Git repositories
- **GitOps CLI (`argocd`)** — command-line tool for interacting with Argo CD server
- **Infrastructure node support** — GitOps control plane workloads can run on infrastructure nodes (not consuming worker entitlements)

## Commands and Syntax

- Install via the **OpenShift GitOps Operator** (OperatorHub)
- CLI tool: `argocd` (GitOps CLI) — used for login, app management, sync operations
- Applications can be created via: Argo CD dashboard, `oc` CLI, or `argocd` CLI
- Declarative config supports **default mode** and **code mode** via the GitOps CLI
- Argo CD Agent installed via **Helm chart** with configurable modes

## Relationships

- **OpenShift Operators** — GitOps is installed as an Operator via OLM
- **RBAC / Authentication** — integrates with OpenShift access control and user management
- **Resource management** — Argo CD workload resource requests/limits are configurable (ties to cluster capacity planning)
- **Observability** — Argo CD logs and metrics for monitoring application and cluster health
- **Security** — secure communication and data-in-transit protection for GitOps workflows
- **Multi-cluster** — Argo CD Agent architecture connects control plane to remote workload clusters

## Exam-Relevant Points

- OpenShift GitOps is based on **Argo CD** and installed as an **Operator**
- Three ways to create Argo CD applications: **dashboard, `oc` tool, GitOps CLI**
- **ApplicationSets** can be managed in non-control-plane namespaces
- GitOps workloads can be scheduled on **infrastructure nodes**
- **Argo CD Agent** is the architecture for multi-cluster GitOps (control plane ↔ workload clusters)
- **Argo Rollouts** provides progressive delivery (canary/blue-green deployments)
- **NotificationsConfiguration CR** is used to configure Argo CD notifications
- Removal of GitOps is a documented procedure (uninstall the Operator)

