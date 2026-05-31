---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/api_overview/understanding-api-support-tiers
source: sources/en-documentation-openshift_container_platform-417-html-api_overview-understandin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:20

## Overview
This page defines the API compatibility tier system used by Red Hat OpenShift Container Platform. It classifies all commercially supported APIs, components, and features into four tiers (1–4) with decreasing stability guarantees, maps specific API groups to those tiers, and describes the deprecation policy governing how and when APIs can be removed.

## Key Concepts
- **API Tier 1**: Stable within a major release. Cannot be removed until a subsequent major release. Highest compatibility guarantee.
- **API Tier 2**: Stable for at least 9 months or 3 minor releases from deprecation announcement, whichever is longer.
- **API Tier 3**: Component-specific lifetime; minor-to-minor compatibility is not guaranteed. Default tier for API groups without explicit assignment. Operators from OperatorHub fall here.
- **API Tier 4**: No compatibility guaranteed. Can change at any time. `v1alpha1` APIs default to this tier. Internal CRDs used by Operators should be annotated as tier 4 via `operators.operatorframework.io/internal-objects`.
- **AOE (Application Operating Environment)**: The runtime environment compatibility level, governed by the same tier system.
- Cloud-specific and hardware-specific integrations have no compatibility beyond what the vendor provides.
- Developers should only depend on formally documented API behavior, not implementation-specific behavior or bugs.
- Deprecation policy covers: REST resources (API objects), fields, annotations (excluding version-specific qualifiers), and enumerated/constant values.
- Tier 1 rules: elements removed only by incrementing group version; round-trip between versions without info loss; cannot deprecate until an equally stable version exists.

## Commands and Syntax
No CLI commands on this page, but relevant annotations and conventions:
- `operators.operatorframework.io/internal-objects` — CSV annotation marking CRDs as internal/tier 4
- API group suffixes determine governance:
  - `*.k8s.io` or `version.<name>` — Kubernetes deprecation policy
  - `*.openshift.io` — OpenShift deprecation policy
  - `monitoring.coreos.com` — All versions (including alpha/beta) are Tier 1
  - `operators.coreos.com` — All versions (including alpha) are Tier 1

## Relationships
- **Kubernetes deprecation policy**: OCP inherits and normalizes upstream Kubernetes API versioning conventions (v1→Tier 1, v1beta1→Tier 2, v1alpha1→Tier 4).
- **Operator Lifecycle Manager (OLM)**: APIs under `operators.coreos.com` are all Tier 1 regardless of version suffix.
- **OperatorHub / Operators**: Components delivered via OperatorHub are Tier 3 by default — developers must consult per-component compatibility docs.
- **CLI deprecation**: CLI elements inherit API tier of their underlying API, defaulting to Tier 1 for GA, Tier 3 for Tech Preview, Tier 4 for Developer Preview.
- **Component removal**: Governed by the highest-tier API the component exposes.

## Exam-Relevant Points
- **Tier 1 = stable within major release; Tier 2 = 9 months or 3 releases; Tier 3 = component-specific; Tier 4 = no guarantee.**
- `v1alpha1` APIs default to **Tier 4** (no compatibility), except for `monitoring.coreos.com` and `operators.coreos.com` where alpha is **Tier 1**.
- Any API group without an explicit tier assignment defaults to **Tier 3**.
- `route.openshift.io/v1`, `config.openshift.io/v1`, `oauth.openshift.io/v1` are all **Tier 1**.
- `console.openshift.io/v1` is notably **Tier 2**, not Tier 1.
- `security.openshift.io/v1` is Tier 1 **except** `RangeAllocation` (Tier 4) and `*Reviews` (Tier 2).
- GA CLI flags/commands are **Tier 1**; Tech Preview CLI elements are **Tier 3**; Developer Preview are **Tier 4**.
- Tier 1 APIs must round-trip between versions without information loss.
- Component deprecation timeline is dictated by its **highest-tier** API.
- This guidance does **not** cover layered OCP offerings.

