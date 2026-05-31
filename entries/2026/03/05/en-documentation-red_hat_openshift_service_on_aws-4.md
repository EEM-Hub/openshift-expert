---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4
source: sources/en-documentation-red_hat_openshift_service_on_aws-4.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:44

## Overview

This is the top-level documentation landing page for **Red Hat OpenShift Service on AWS (ROSA) 4**, the default (HCP) architecture. It serves as a navigation hub organizing all ROSA documentation into functional categories: getting started, cluster creation and management, monitoring, troubleshooting, security, application development, CI/CD, and networking. A separate documentation set exists for the "classic" ROSA architecture.

## Key Concepts

- **ROSA** = Red Hat OpenShift Service on AWS — a managed OpenShift platform running natively on AWS infrastructure
- ROSA has two architectures: **default (HCP/Hosted Control Planes)** and **classic** — this page covers the default architecture
- **Shared responsibility model** — responsibilities are split between Red Hat, AWS, and the customer
- **Service definition** defines ROSA capabilities and tested limits
- **Life cycle policy** governs software updates and support windows
- ROSA is available in **AWS GovCloud** for government workloads
- **OpenShift Cluster Manager (OCM)** is used for managing ROSA clusters via a web UI
- **OVN-Kubernetes** is the network plugin for ROSA
- Key integrations: OpenShift Virtualization, Service Mesh, Serverless
- CI/CD options include: Shipwright, BuildConfig, GitOps, Pipelines, Jenkins
- Logging and monitoring are separate subsystems with their own installation/configuration

## Commands and Syntax

No direct commands on this landing page — it is a navigation index. Key CLI tools referenced:
- **ROSA CLI** — for cluster installation and management
- **oc CLI** — standard OpenShift client
- Both documented under the **CLI tools** section

## Relationships

- **ROSA vs. OCP**: ROSA is a managed variant of OpenShift Container Platform; many concepts (Operators, builds, networking) are shared
- **ROSA vs. ROSA Classic**: Two distinct architectures with separate documentation sets
- **AWS integration**: ROSA runs on AWS and integrates with AWS services (IAM, VPC, GovCloud)
- **Operators**: OperatorHub and OLM are used for extending ROSA, same as OCP
- **Networking**: OVN-Kubernetes plugin, ingress/load balancing, network security policies — same networking model as OCP 4.x
- **Observability stack**: Cluster Monitoring Operator + logging subsystem (can forward to external aggregators)

## Exam-Relevant Points

- ROSA has a **shared responsibility matrix** between Red Hat, AWS, and the customer — know which party owns what
- Two ROSA architectures exist: **default (HCP)** and **classic** — they have separate docs and different operational models
- ROSA supports **AWS GovCloud** deployments
- **Private network** configuration is an explicit cluster administration task
- Cluster upgrades are managed through a defined **life cycle and upgrade policy**
- **OpenShift Cluster Manager** is the primary management interface alongside CLI tools
- CI/CD on ROSA includes **Shipwright** (newer) and **BuildConfig** (legacy), plus Tekton Pipelines and GitOps
- Monitoring: users can configure **custom monitoring** and **alert routing** for user workloads
- Logging can be **forwarded to external services** (log aggregation)
- Application developers can create apps **from installed Operators** and configure **custom domains**

