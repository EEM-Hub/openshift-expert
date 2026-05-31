---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/2.23
source: sources/en-documentation-red_hat_openshift_ai_self-managed-223.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:05

## Overview

Red Hat OpenShift AI Self-Managed 3.2 is a comprehensive AI/ML platform built on OpenShift that provides end-to-end capabilities for developing, training, evaluating, deploying, and monitoring AI/ML models. This page serves as the documentation hub, organizing guides across the full lifecycle: planning, installation, administration, development, training, evaluation, safety, monitoring, and deployment.

## Key Concepts

- **OpenShift AI Self-Managed** — a self-managed (on-prem or private cloud) distribution of Red Hat's AI platform, distinct from cloud-managed offerings
- **Version 3.2** — current release; notably there is **no upgrade path from 2.x to 3.2** (fresh install required)
- **Disconnected environment support** — dedicated install process for air-gapped/disconnected clusters
- **Model Registry** — central store for versioning, promoting, and sharing models with metadata and traceability across projects; secured with RBAC groups
- **Model Catalog** — discover, evaluate, register, and deploy models for rapid customization
- **KServe RawDeployment** — the serving platform for deploying large models (also supports Knative mode)
- **Feature Store** — define, store, and serve reusable ML features to models
- **Llama Stack** — operator-managed stack exposing OpenAI-compatible RAG APIs
- **Gen AI Playground** — interactive environment for experimenting with models
- **Distributed Workloads** — distribute data/ML jobs across GPUs with auto-scaling and monitoring
- **LM-Eval** — evaluation framework using `LMEvalJob` CRDs for benchmarking model performance
- **Guardrails** — AI safety layer for model input/output filtering
- **Validated Models** — curated third-party models validated for Red Hat AI products
- **API Support Tiers** — each OpenShift AI API endpoint is mapped to a stability/deprecation tier
- **Telemetry** — usage data collection that admins can understand, control, and audit

## Commands and Syntax

No CLI commands are shown on this landing page. Key operational areas referenced:

- **Install**: via Operator or CLI; enable required components, verify deployment
- **Workbenches**: provisioned via CRDs or dashboard with custom images
- **Pipelines**: KFP-based (Kubeflow Pipelines); version, schedule runs, track artifacts in S3
- **Model Serving**: KServe with RawDeployment or Knative; set resources, runtimes, expose authenticated endpoints
- **Object Storage**: S3-compatible; create connections, configure clients from notebooks

## Relationships

- **Depends on OpenShift Container Platform** — RHOAI runs as an operator on OCP
- **Integrates with**: S3-compatible storage, GPU/accelerator hardware, Kubeflow Pipelines, KServe, Knative, vLLM
- **Llama Stack** integrates with vLLM and vector stores for RAG
- **Model Registry** connects development (registration) to deployment (serving) with promotion workflow
- **Feature Store** feeds consistent features into both training and serving pipelines
- **Monitoring** (TrustyAI) connects to deployed model endpoints for bias/drift detection
- **Red Hat AI Foundations** is the broader umbrella; OpenShift AI is one product within it

## Exam-Relevant Points

- **No upgrade path from RHOAI 2.x to 3.2** — fresh installation required
- **Two install modes**: standard (connected) and disconnected environment
- **Model serving uses KServe** with two deployment modes: RawDeployment and Knative
- **Model Registry provides RBAC-based access control** with groups for multi-tenant governance
- **Pipelines are KFP-based** (Kubeflow Pipelines) with S3 artifact storage
- **LM-Eval** is the evaluation framework (via LMEvalJob CRD)
- **Guardrails** is the safety mechanism for deployed models
- **Distributed workloads** support GPU-aware auto-scaling
- **Workbenches** can use prebuilt Red Hat data science IDE images or custom environments
- **Telemetry** can be enabled or disabled by administrators
- **API stability tiers** define which APIs are production-ready vs. tech preview
- **Feature Store** enables reusable ML feature definitions across models

