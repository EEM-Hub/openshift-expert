---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.3
source: sources/en-documentation-red_hat_openshift_ai_self-managed-33.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:05

## Overview

Red Hat OpenShift AI Self-Managed 3.3 is a comprehensive AI/ML platform built on OpenShift that provides tools for the full machine learning lifecycle — from data preparation and model training through evaluation, deployment, and monitoring. It offers multi-tenant governance, hardware accelerator support, model registries, ML pipelines, and integration with LLM serving and RAG capabilities.

## Key Concepts

- **OpenShift AI Self-Managed** — a self-managed (on-premise/private cloud) variant of Red Hat's AI platform, deployed via Operator or CLI onto an OpenShift cluster
- **Workbenches** — provisioned development environments with IDE images (Jupyter, etc.) for data science work, configured via CRDs or dashboard
- **Model Registry** — central store for versioning, promoting, and sharing models with metadata and traceability across projects
- **Model Catalog** — discovery interface to evaluate, register, and deploy models for rapid customization
- **Model Serving Platforms** — KServe-based serving with RawDeployment or Knative options for deploying models at scale
- **Models-as-a-Service (MaaS)** — governed LLM access pattern for managing who can use which models
- **Feature Store** — defines, stores, and serves reusable ML features to models
- **LlamaStack Operator** — enables OpenAI-compatible RAG APIs on OpenShift AI
- **Distributed Workloads** — GPU-aware auto-scaling for distributing data processing and training jobs
- **AI Pipelines** — KFP (Kubeflow Pipelines)-based pipeline definition, scheduling, and artifact tracking with S3-compatible storage
- **Gen AI Playground** — interactive environment for experimenting with models and RAG
- **LM-Eval** — evaluation framework using LMEvalJobs to benchmark and compare model performance
- **No upgrade path from 2.x to 3.3** — this is a breaking change; fresh install required
- **Disconnected environment support** — installation path for air-gapped/restricted network clusters
- **Usage telemetry** — configurable data collection that admins can enable or disable

## Commands and Syntax

No specific CLI commands were provided on this landing page. Key operational paths referenced:

- **Install**: Deploy via Operator or CLI; disconnected install also supported
- **Model serving config**: Configure via `InferenceService` CRDs (KServe RawDeployment or Knative)
- **Pipelines**: Define KFP-based pipelines, schedule runs, track artifacts in S3
- **LMEvalJobs**: Configure evaluation tasks and retrieve metrics
- **S3 connections**: Create connections from workbenches to S3-compatible object storage

## Relationships

- **OpenShift Container Platform** — OpenShift AI runs on top of OCP and depends on it for cluster infrastructure, networking, RBAC, and Operator lifecycle
- **KServe / Knative** — model serving uses KServe with optional Knative for serverless inference
- **Kubeflow Pipelines (KFP)** — ML pipeline orchestration engine underlying AI Pipelines
- **vLLM** — referenced as the serving runtime for LLM workloads in the RAG stack
- **GPU/Accelerator support** — requires accelerator provisioning (NVIDIA GPUs, etc.) configured through OCP
- **S3-compatible storage** — used for pipeline artifacts, model storage, and data access
- **Red Hat AI (umbrella)** — OpenShift AI 3.x aligns with the broader "Red Hat AI 3" product family for validated models and supported configurations

## Exam-Relevant Points

- **No upgrade path from OpenShift AI 2.x to 3.3** — fresh installation is required
- **Two installation modes**: standard (connected) and disconnected environment
- **Two model serving modes**: KServe RawDeployment and Knative-based
- **Model Registry** provides cross-project model sharing with RBAC groups and version lifecycle management
- **Feature Store** is a distinct component for reusable ML feature management
- **LlamaStack** operator enables OpenAI-compatible RAG APIs
- **LM-Eval** is the framework for AI system evaluation (LMEvalJobs)
- **Distributed workloads** support GPU-aware auto-scaling
- **Telemetry** is controllable by administrators (can be enabled/disabled)
- **API support tiers** exist — different endpoints have different stability and deprecation timelines
- **Workbench provisioning** can be done via CRDs or the dashboard

