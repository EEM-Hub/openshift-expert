---
source_url: https://docs.redhat.com/en/documentation/monitoring_stack_for_red_hat_openshift/4.21
source: sources/en-documentation-monitoring_stack_for_red_hat_openshift-421.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:12

## Overview
The Monitoring stack for Red Hat OpenShift 4.21 is a dedicated documentation suite covering the built-in monitoring capabilities of OpenShift Container Platform. It spans core platform monitoring (cluster components) and user workload monitoring (application-level), built on Prometheus and Alertmanager, with guidance on configuration, metrics access, alerting, and troubleshooting.

## Key Concepts
- **Monitoring stack** is a separate product documentation set ("Monitoring stack for Red Hat OpenShift"), distinct from the main OCP docs but tightly integrated.
- **Core platform monitoring** — monitors cluster infrastructure components; configured by cluster admins.
- **User workload monitoring** — optional feature enabling non-admin users to monitor their own projects/namespaces.
- **Cluster Monitoring Operator (CMO)** — the operator that manages the monitoring stack; has its own ConfigMap reference and alert reference.
- **Prometheus** and **Alertmanager** are the underlying components of the monitoring stack.
- **RHOSO integration** — special configuration exists for clusters running on Red Hat OpenStack Services on OpenShift (metric correlation).
- **Observability** is a broader umbrella (Red Hat OpenShift Observability) that includes monitoring plus additional tooling for application and infrastructure performance analysis.

## Commands and Syntax
No specific CLI commands are provided on this landing page. The page serves as a table of contents pointing to sub-guides. Key configuration areas referenced:
- Core platform monitoring configuration (ConfigMap-based via CMO)
- User workload monitoring enablement and configuration
- Alert and silence management
- Metrics access configuration

## Relationships
- **Cluster Monitoring Operator** → manages Prometheus, Alertmanager, and related components
- **User workload monitoring** → extends core platform monitoring to user namespaces; must be explicitly enabled
- **Red Hat OpenShift Observability** → superset that includes monitoring plus logging, tracing, and other observability tools
- **RHOSO** → specialized monitoring configuration for OpenStack-based OCP deployments
- **Monitoring APIs** → documented under the main OCP 4.21 API reference, not the monitoring stack docs

## Exam-Relevant Points
- Monitoring is split into **core platform** (always on) and **user workload** (opt-in) — know the distinction.
- The **Cluster Monitoring Operator** is the central operator; configuration is done via **ConfigMaps**, not CRDs.
- User workload monitoring must be **explicitly enabled** for non-admin users to monitor their projects.
- Prometheus and Alertmanager are the key components managed by the stack.
- There is a **supported configuration** boundary — only documented configuration methods are supported (see "Support for monitoring").
- Alerting rules are **built-in** and managed by the CMO; custom alerting rules can also be created.
- OpenShift Observability is broader than just monitoring — distinguishing monitoring from the full observability suite is important.

