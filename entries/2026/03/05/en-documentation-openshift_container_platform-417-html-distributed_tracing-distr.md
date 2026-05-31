---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/distributed_tracing/distr-tracing-tempo-removing
source: sources/en-documentation-openshift_container_platform-417-html-distributed_tracing-distr.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:59



## Overview
This page describes how to remove the Red Hat OpenShift Distributed Tracing Platform (Tempo-based) from an OpenShift Container Platform 4.17 cluster, covering both web console and CLI methods.

## Key Concepts
- Removal follows a specific order: shut down pods → remove TempoStack instances → remove the Tempo Operator
- **TempoStack** is the custom resource instance that must be deleted before removing the Operator
- Removing the Tempo Operator itself is listed as optional in both methods (handled via standard OLM Operator deletion)
- Requires `cluster-admin` role (or `dedicated-admin` on Red Hat OpenShift Dedicated)

## Commands and Syntax

**List TempoStack deployments:**
```bash
oc get deployments -n <project_of_tempostack_instance>
```

**Delete a TempoStack instance:**
```bash
oc delete tempo <tempostack_instance_name> -n <project_of_tempostack_instance>
```

**Verify removal:**
```bash
oc get deployments -n <project_of_tempostack_instance>
```

**Web console path:** Operators → Installed Operators → Tempo Operator → TempoStack → kebab menu → Delete TempoStack

## Relationships
- **OLM (Operator Lifecycle Manager):** Removing the Tempo Operator follows standard OLM operator deletion procedures
- **Distributed Tracing Platform:** This is the teardown counterpart to the installation/configuration chapters
- **OpenShift CLI (`oc`):** CLI method requires an active authenticated session with matching version

## Exam-Relevant Points
- The removal order matters: instances first, then the Operator — not the reverse
- The `oc delete tempo` command uses the `tempo` resource kind (not `tempostack`) in the CLI
- On OpenShift Dedicated, `dedicated-admin` role is sufficient (instead of `cluster-admin`)
- Verification is done by confirming the TempoStack deployments no longer appear in `oc get deployments` output

