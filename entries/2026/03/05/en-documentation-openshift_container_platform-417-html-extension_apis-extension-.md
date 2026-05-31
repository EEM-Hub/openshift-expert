---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extension_apis/extension-apis
source: sources/en-documentation-openshift_container_platform-417-html-extension_apis-extension-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:12

## Overview
This page documents the Extension APIs available in OpenShift Container Platform 4.17. These are Kubernetes API resources that allow extending the API server's functionality through custom resource definitions, API aggregation, and admission webhooks.

## Key Concepts
- **APIService** (`apiregistration.k8s.io/v1`) — Represents a server for a particular GroupVersion; used for API aggregation. Name must follow the format `version.group`.
- **CustomResourceDefinition (CRD)** (`apiextensions.k8s.io/v1`) — Defines a custom resource to be exposed on the API server. Name must follow the format `<.spec.name>.<.spec.group>`.
- **MutatingWebhookConfiguration** (`admissionregistration.k8s.io/v1`) — Configures an admission webhook that can **accept, reject, or modify** objects during admission.
- **ValidatingWebhookConfiguration** (`admissionregistration.k8s.io/v1`) — Configures an admission webhook that can **accept or reject** objects without changing them.
- **ValidatingAdmissionPolicy** (`admissionregistration.k8s.io/v1`) — Defines an admission validation policy using **CEL expressions** that accepts or rejects objects without changing them (in-process, no webhook needed).
- **ValidatingAdmissionPolicyBinding** (`admissionregistration.k8s.io/v1`) — Binds a ValidatingAdmissionPolicy to parameterized resources; together with parameter CRDs, defines how cluster admins configure policies.
- All Extension API resources are of type `object`.

## Commands and Syntax
No specific commands are provided on this reference page. These are API resource type definitions accessed via the standard Kubernetes API patterns (`kubectl get`, `kubectl apply`, etc.).

## Relationships
- **Mutating vs. Validating Webhooks**: Mutating webhooks can modify objects; validating webhooks can only accept/reject. Mutating webhooks run before validating webhooks in the admission chain.
- **ValidatingAdmissionPolicy vs. ValidatingWebhookConfiguration**: ValidatingAdmissionPolicy uses CEL expressions evaluated in-process (no external webhook call), while ValidatingWebhookConfiguration calls an external webhook service. ValidatingAdmissionPolicy is the newer, lighter-weight approach.
- **ValidatingAdmissionPolicy + ValidatingAdmissionPolicyBinding**: The policy defines the rules (CEL expressions); the binding attaches the policy to specific resources/params. Each binding causes N evaluations where N equals the number of selected parameters.
- **CRDs** relate to Operators — Operators typically define CRDs to extend the API.
- **APIService** relates to API aggregation, allowing external API servers to serve custom API groups.

## Exam-Relevant Points
- Know the difference between **mutating** and **validating** admission webhooks (mutating can change objects, validating cannot).
- CRD naming convention: `<plural-name>.<group>` (e.g., `crontabs.stable.example.com`).
- APIService naming convention: `<version>.<group>`.
- **ValidatingAdmissionPolicy** uses **CEL (Common Expression Language)** for in-process validation — each evaluation has an independent CEL cost budget.
- All six Extension API types belong to either `apiregistration.k8s.io/v1`, `apiextensions.k8s.io/v1`, or `admissionregistration.k8s.io/v1` API groups.
- ValidatingAdmissionPolicy is a newer alternative to validating webhooks, reducing operational overhead (no webhook service to deploy/manage).

