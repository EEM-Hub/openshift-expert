---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws_classic_architecture/4
source: sources/en-documentation-red_hat_openshift_service_on_aws_classic_architecture-4.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:44

## Overview
This is the top-level documentation landing page for **Red Hat OpenShift Service on AWS (ROSA) Classic Architecture** version 4. It serves as a table of contents organizing all ROSA Classic documentation into categories: getting started, cluster creation, management, upgrading, networking, security, CI/CD, monitoring, application development, and integrations. Notably, it distinguishes ROSA Classic architecture from the newer hosted control planes (HCP) architecture.

## Key Concepts
- **ROSA Classic vs. HCP**: ROSA has two deployment architectures — "classic" (control plane runs on customer-owned infrastructure within AWS) and "hosted control planes" (HCP), documented separately.
- **Shared Responsibility Model**: Responsibilities are split between Red Hat, AWS, and the customer — documented in a responsibility matrix.
- **STS (Secure Token Service)**: ROSA Classic uses AWS STS for the deployment workflow.
- **Protected/Managed Resources**: Certain cluster resources are managed exclusively by Red Hat SRE and cannot be modified by customers.
- **Life Cycle Policy**: ROSA follows a defined software update and support life cycle for version support and EOL.
- **AWS GovCloud**: ROSA Classic supports deployment into AWS GovCloud regions with a separate getting-started guide.
- **OVN-Kubernetes**: The network plugin used by ROSA Classic clusters.

## Commands and Syntax
No specific commands on this page — it is a navigation/index page. Key tooling referenced:
- **ROSA CLI** — dedicated CLI for ROSA cluster management
- **OpenShift Cluster Manager (OCM)** — web UI for cluster configuration
- **oc CLI** — standard OpenShift CLI tools

## Relationships
- **AWS Integration**: ROSA is deeply integrated with AWS services (IAM/STS, VPC, ELB, EBS, CloudWatch).
- **OpenShift Platform**: ROSA is a managed OpenShift offering; all core OCP concepts (Operators, BuildConfigs, Routes, SCCs) apply.
- **Observability Stack**: Monitoring via Cluster Monitoring Operator; logging via logging subsystem (installable); metrics via Prometheus/Thanos.
- **CI/CD**: Supports Jenkins, Tekton Pipelines, GitOps (Argo CD), Shipwright builds, and BuildConfig-based builds.
- **Add-on Services**: Extensible via add-ons — OpenShift Virtualization, Service Mesh, Serverless (Knative).
- **Networking**: OVN-Kubernetes plugin, network policies, ingress/load balancing, cluster-wide proxy, private network configurations.

## Exam-Relevant Points
- ROSA Classic and ROSA HCP are **distinct architectures** with separate documentation — know which is which.
- Understand the **shared responsibility matrix** (Red Hat vs. AWS vs. customer).
- ROSA uses **AWS STS** for secure, short-lived credential-based deployment.
- **Protected/managed resources** exist that customers cannot modify — managed by Red Hat SRE.
- ROSA supports **private clusters** (private network configuration) and **cluster-wide proxy** settings.
- The **OVN-Kubernetes** network plugin is the networking layer for ROSA Classic.
- **Logging subsystem** is not installed by default — it must be added and can forward logs to external services.
- ROSA has a defined **life cycle policy** governing version support timelines.
- Cluster upgrades have specific workflows — documented under Upgrading.
- **Security Context Constraints (SCCs)** are configurable for security and compliance.

