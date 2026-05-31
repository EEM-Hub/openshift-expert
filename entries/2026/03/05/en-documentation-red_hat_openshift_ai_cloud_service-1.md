---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_cloud_service/1
source: sources/en-documentation-red_hat_openshift_ai_cloud_service-1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:04

## Overview

Red Hat OpenShift AI Cloud Service is a managed platform for data scientists and developers building AI/ML applications. It runs on OpenShift Dedicated or Red Hat OpenShift Service on AWS (ROSA) and provides tools for notebook-based development, model training, model serving, data science pipelines, distributed workloads, and model monitoring. Updates for the Cloud Service variant end in October 2025.

## Key Concepts

- **OpenShift AI Cloud Service vs Self-Managed**: Two deployment models — cloud service (managed) and self-managed. This page covers the cloud service variant.
- **Three user roles with distinct documentation**:
  - **OpenShift cluster administrators** — install, upgrade, and manage OpenShift AI on the cluster
  - **OpenShift AI administrators** — manage resources, configure model serving, accelerators, and model registries
  - **OpenShift AI users** (ML Ops Engineers / Data Scientists) — work with notebooks, projects, pipelines, models
- **Data Science Projects**: Organizational unit for workbenches, notebooks, models, model servers, and pipelines
- **Model Serving Platform**: Configurable platform for deploying and serving trained models
- **Model Registries**: Central catalog for managing ML model versions and metadata
- **Model Catalog**: Browse and select pre-built models
- **Llama Stack**: Integration for RAG (Retrieval-Augmented Generation) workflows
- **Distributed Workloads**: Capability for parallelized data processing and model training
- **Data Science Pipelines**: Automated ML workflows for model training and refinement
- **Accelerators**: GPU/hardware accelerator support for ML workloads
- **Feature Store**: Machine learning feature management (Technology Preview)
- **S3-compatible object store**: Primary data storage integration pattern

## Commands and Syntax

No CLI commands on this index page — it is a documentation hub. Key operational areas referenced:

- **Install/Uninstall** OpenShift AI on OpenShift Dedicated or ROSA
- **Upgrade** OpenShift AI Cloud Service
- **Configure** model-serving platform
- **Deploy** models
- **Manage** model registries, resources, accelerators

## Relationships

- **Runs on**: OpenShift Dedicated or Red Hat OpenShift Service on AWS (ROSA) — not standalone OCP
- **Related products**: Red Hat OpenShift AI Self-Managed, Red Hat AI Inference Server, Red Hat Enterprise Linux AI (RHEL AI)
- **Data storage**: Integrates with S3-compatible object stores
- **Connected applications**: Can connect to external applications/services
- **Model monitoring**: Includes fairness monitoring for deployed models
- **Pipelines**: Used for automated model training and refinement (fraud detection tutorial demonstrates this end-to-end)

## Exam-Relevant Points

- OpenShift AI Cloud Service installs on **OpenShift Dedicated** or **ROSA** — not on self-managed OCP (that's the Self-Managed variant)
- Cloud Service updates end **October 2025** — indicates product lifecycle awareness is testable
- **Feature Store is Technology Preview**, not GA
- Three distinct admin/user roles with different responsibilities and documentation paths
- The platform supports the full ML lifecycle: data access (S3) → development (workbenches/notebooks) → training (pipelines, distributed workloads) → deployment (model serving) → monitoring (fairness)
- Model registries exist at both admin level (managing) and user level (working with)
- Accelerator support is a distinct configuration concern managed by OpenShift AI administrators

