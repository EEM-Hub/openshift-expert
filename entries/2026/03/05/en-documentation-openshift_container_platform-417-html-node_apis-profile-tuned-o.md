---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis/profile-tuned-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-node_apis-profile-tuned-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:52



## Overview

The Profile resource (`tuned.openshift.io/v1`) is a Node API in OpenShift Container Platform that represents a TuneD performance tuning profile applied to individual nodes. It serves as the per-node specification consumed by the TuneD daemon to configure system-level performance parameters such as sysctl settings. Profiles are namespaced resources managed by the Node Tuning Operator.

## Key Concepts

- **Profile** is a custom resource at API group `tuned.openshift.io/v1` — it is the per-node representation of which TuneD profile is active
- **`.spec.config.tunedProfile`** (required string) specifies which TuneD profile to apply on the node
- **`.spec.config.debug`** enables debug mode for the TuneD daemon
- **`.spec.config.providerName`** identifies the cloud provider, extracted from the Node's `providerID`
- **`.spec.config.tunedConfig.reapply_sysctl`** controls whether the TuneD daemon reapplies sysctl settings (maps to `tuned-main.conf`)
- **`.spec.profile[]`** is an array of tuned profile definitions, each with a required `name` and `data` field — `data` contains the actual TuneD profile specification text
- **`.status.tunedProfile`** (required) reflects the profile currently in use by the TuneD daemon on that node
- **`.status.conditions[]`** tracks the state of per-node profile application, with standard condition fields (`type`, `status`, `lastTransitionTime`, `reason`, `message`)
- The status subresource is explicitly noted as **internal use only** — fields may change or be removed

## Commands and Syntax

API endpoints for Profile resources:

```
# List all Profiles across namespaces
GET /apis/tuned.openshift.io/v1/profiles

# List Profiles in a namespace
GET /apis/tuned.openshift.io/v1/namespaces/{namespace}/profiles

# Create a Profile
POST /apis/tuned.openshift.io/v1/namespaces/{namespace}/profiles

# Get/Update/Delete a specific Profile
GET/PUT/PATCH/DELETE /apis/tuned.openshift.io/v1/namespaces/{namespace}/profiles/{name}

# Status subresource
GET/PUT/PATCH /apis/tuned.openshift.io/v1/namespaces/{namespace}/profiles/{name}/status
```

Supports `dryRun` and `fieldValidation` parameters on mutating operations. `fieldValidation` values: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict`.

## Relationships

- **Node Tuning Operator (NTO)**: Creates and manages Profile resources; the operator watches Tuned CRs and translates them into per-node Profile objects
- **Tuned CR** (`tuned.openshift.io/v1`): The cluster-scoped configuration that defines profiles and matching rules; Profiles are the per-node outcome
- **TuneD daemon**: The system-level daemon on each node that consumes the profile data from the Profile resource
- **Nodes**: Each node gets its own Profile resource reflecting which tuning profile is applied
- **MachineConfigPool / MachineConfig**: Complementary node tuning mechanism; TuneD profiles handle runtime tunables while MachineConfig handles OS-level configuration

## Exam-Relevant Points

- The API group is `tuned.openshift.io/v1` — Profile is a **namespaced** resource
- `spec.config.tunedProfile` and `spec.profile[].name` / `spec.profile[].data` are the key required fields
- `reapply_sysctl` in `.spec.config.tunedConfig` controls whether sysctl values are reapplied by TuneD
- Profile status is for **internal use only** and should not be relied upon for external automation
- The status subresource is separately accessible via its own API endpoint
- Profile resources are distinct from the Tuned CR — Profile is the **per-node realization**, Tuned is the **cluster-level definition**

