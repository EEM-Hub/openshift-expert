---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_nutanix/nutanix-failure-domains
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_nutanix-nut.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:51

## Overview

This page covers how to improve the fault tolerance of OpenShift Container Platform clusters deployed on Nutanix by distributing control plane and compute machines across multiple Nutanix Prism Element instances using failure domains. It details requirements, configuration of the Infrastructure CR, and procedures for distributing both control plane and compute machines across these failure domains.

## Key Concepts

- **Failure domain**: Represents an additional Nutanix Prism Element instance available to OpenShift machine pools for distributing workloads
- By default, the installer places all control plane and compute machines into a **single Prism Element cluster**
- **Three failure domains** are recommended for high availability
- All Prism Element instances must be managed by the **same Prism Central** instance (multi-Prism-Central is not supported)
- Machines across Prism Element clusters must reside on the **same Ethernet network**
- Each Prism Element used as a failure domain requires a **subnet** with the same IP address prefix (CIDR) containing the cluster's virtual IP addresses
- Only **one subnet per failure domain** per OpenShift cluster is supported
- Failure domain names are limited to **64 characters** (lower-case letters, digits, dashes; no leading/trailing dash)

## Commands and Syntax

**Edit Infrastructure CR to add failure domains:**
```shell
oc edit infrastructures.config.openshift.io cluster
```

**Infrastructure CR failure domain configuration:**
```yaml
spec:
  platformSpec:
    nutanix:
      failureDomains:
      - cluster:
          type: UUID
          uuid: <prism_element_uuid>
        name: <failure_domain_name>
        subnets:
        - type: UUID
          uuid: <network_uuid>
```

**Distribute control planes across failure domains:**
```shell
oc edit controlplanemachineset.machine.openshift.io cluster -n openshift-machine-api
```

**Control plane machine set failure domain stanza:**
```yaml
spec:
  template:
    machines_v1beta1_machine_openshift_io:
      failureDomains:
        platform: Nutanix
        nutanix:
        - name: <failure_domain_name_1>
        - name: <failure_domain_name_2>
        - name: <failure_domain_name_3>
```

**Rolling replacement of compute machines (edit method):**
```shell
# Annotate old machines for deletion
oc annotate machine/<machine_name> -n openshift-machine-api machine.openshift.io/delete-machine="true"
# Scale up to 2x replicas, wait for Running, then scale back down
oc scale --replicas=<2x> machineset <name> -n openshift-machine-api
oc scale --replicas=<original> machineset <name> -n openshift-machine-api
```

**Replace method — create new machine set, delete old:**
```shell
oc get machineset <original> -n openshift-machine-api -o yaml > <new>.yaml
# Edit YAML to add failure domain config
oc create -f <new>.yaml
# Wait for Running phase, then delete old
oc delete machineset <original> -n openshift-machine-api
```

## Relationships

- **Infrastructure CR** (`infrastructures.config.openshift.io`): Central configuration point for failure domains; must be configured before control plane or compute machine sets reference them
- **Control Plane Machine Sets** (`controlplanemachineset.machine.openshift.io`): Reference failure domains by name; support `Recreate` or `OnDelete` update strategies
- **Compute Machine Sets** (`machineset.machine.openshift.io`): Reference failure domain config in `providerSpec.value`; the `cluster` and `subnets` UUIDs must match the Infrastructure CR
- **Nutanix Prism Central / Prism Element**: Prism Central manages multiple Prism Elements; each Prism Element = one failure domain
- **IPI vs UPI**: IPI can configure failure domains at install time; UPI requires post-install manual distribution

## Exam-Relevant Points

- Three failure domains are recommended for HA on Nutanix
- All Prism Elements must be under a **single Prism Central** — multi-Prism-Central is unsupported
- Failure domains require the **same Ethernet network** and subnets with the **same CIDR** containing cluster VIPs
- Only **one subnet per failure domain** is supported
- The Infrastructure CR must be configured **before** updating control plane or compute machine sets
- Two methods exist for distributing compute machines: **editing** existing machine sets (scale up/down) or **replacing** them (create new, delete old)
- Control plane machine set changes propagate automatically unless `OnDelete` update strategy is used
- The `machine.openshift.io/delete-machine="true"` annotation marks machines for deletion during scale-down

