---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:33

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Provisioning APIs reference guide. It serves as an index to the API objects used for provisioning (bare-metal and infrastructure provisioning) in OpenShift. The page itself contains minimal content beyond framing the section.

## Key Concepts
- **Provisioning APIs** are a distinct category of OpenShift API objects focused on infrastructure provisioning — primarily bare-metal host lifecycle management.
- Key API resources in this group typically include:
  - **BareMetalHost** — represents a physical machine managed via BMC (Baseboard Management Controller)
  - **Provisioning** — cluster-scoped resource configuring the Metal³ provisioning service
  - **HardwareData** — stores hardware inventory discovered during inspection
  - **PreprovisioningImage** — manages boot images for host discovery
  - **HostFirmwareSettings** / **FirmwareSchema** — BIOS/firmware configuration for bare-metal hosts
- These APIs are part of the `metal3.io` API group (Metal³ project integration).

## Commands and Syntax
```bash
# List provisioning-related API resources
oc api-resources | grep metal3

# Get the cluster provisioning configuration
oc get provisioning cluster -o yaml

# List bare-metal hosts
oc get baremetalhosts -n openshift-machine-api

# Inspect a specific bare-metal host
oc describe baremetalhost <host-name> -n openshift-machine-api
```

## Relationships
- **Machine API** — BareMetalHost resources are consumed by the Machine API to provision physical machines as cluster nodes.
- **Installer-Provisioned Infrastructure (IPI)** — these APIs are central to bare-metal IPI deployments.
- **Metal³ (metal3-io)** — the upstream project that defines these CRDs; OpenShift integrates Metal³ for bare-metal management.
- **Ironic** — the underlying OpenStack Ironic service that performs actual BMC operations (PXE boot, firmware config).
- **Infrastructure CRDs** — relates to the broader set of OpenShift infrastructure management APIs.

## Exam-Relevant Points
- Provisioning APIs are primarily relevant to **bare-metal IPI deployments**.
- The **Provisioning** resource is cluster-scoped and named `cluster` — there is exactly one per cluster.
- BareMetalHost resources live in the `openshift-machine-api` namespace.
- Understanding the difference between provisioning APIs (infrastructure lifecycle) and Machine/MachineSet APIs (node scaling) is important.
- The provisioning subsystem uses **Ironic** under the covers for BMC communication (IPMI, Redfish, iDRAC).

