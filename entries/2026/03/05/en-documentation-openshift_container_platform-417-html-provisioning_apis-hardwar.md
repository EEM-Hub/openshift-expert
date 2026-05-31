---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/hardwaredata-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-hardwar.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:30



## Overview

The HardwareData resource (`metal3.io/v1alpha1`) is a Metal3 API object in OpenShift that stores hardware inventory information discovered during bare-metal host inspection. It captures detailed specifications about a host's CPU, firmware, NICs, storage devices, and system vendor, serving as the schema for hardware discovery data in bare-metal provisioning workflows.

## Key Concepts

- **HardwareData** is a namespaced custom resource under the `metal3.io/v1alpha1` API group
- It records hardware discovered during **host inspection** — the process where bare-metal hosts are introspected before provisioning
- The `.spec.hardware` object contains all discovered hardware details organized into sub-objects:
  - **cpu**: architecture, clock speed (MHz), core count, CPU flags, model
  - **firmware**: BIOS vendor, version, and release date
  - **nics[]**: network interfaces with IP, MAC, model, name, PXE capability, speed (Gbps), and VLAN info
  - **storage[]**: disks/SSDs/NVMe with size, type, serial number, WWN, SCSI location, vendor, and model
  - **systemVendor**: manufacturer, product name, serial number
  - **hostname** and **ramMebibytes** (RAM in MiB)
- NIC entries in dual-stack environments produce **two entries** (one per IP family)
- Storage device names use stable paths (e.g., `/dev/disk/by-path/...`) when available; `alternateNames` provides non-stable names like `/dev/sda`
- Storage `type` field (HDD, SSD, NVME) is preferred over the deprecated `rotational` boolean
- VLAN IDs are 12-bit 802.1Q identifiers

## Commands and Syntax

```bash
# List all HardwareData objects cluster-wide
GET /apis/metal3.io/v1alpha1/hardwaredata

# List HardwareData in a namespace
GET /apis/metal3.io/v1alpha1/namespaces/{namespace}/hardwaredata

# Create a HardwareData
POST /apis/metal3.io/v1alpha1/namespaces/{namespace}/hardwaredata

# Read a specific HardwareData
GET /apis/metal3.io/v1alpha1/namespaces/{namespace}/hardwaredata/{name}

# Update (full replace or partial patch)
PUT  /apis/metal3.io/v1alpha1/namespaces/{namespace}/hardwaredata/{name}
PATCH /apis/metal3.io/v1alpha1/namespaces/{namespace}/hardwaredata/{name}

# Delete
DELETE /apis/metal3.io/v1alpha1/namespaces/{namespace}/hardwaredata/{name}
DELETE /apis/metal3.io/v1alpha1/namespaces/{namespace}/hardwaredata  # collection
```

- `dryRun=All` parameter available on mutating operations
- `fieldValidation` supports `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), and `Strict`

## Relationships

- **BareMetalHost (metal3.io)**: HardwareData is populated as a result of inspecting a BareMetalHost; it stores the inspection results separately from the host object
- **Metal3 / Ironic**: Part of the Metal3 bare-metal provisioning stack that uses Ironic for hardware introspection
- **Provisioning workflow**: Inspection → HardwareData created → data used for host selection/matching → provisioning
- **HostFirmwareSettings**: Related Metal3 resource for firmware configuration (HardwareData reads firmware state; HostFirmwareSettings manages it)

## Exam-Relevant Points

- HardwareData belongs to API group **`metal3.io/v1alpha1`** — not a core Kubernetes resource
- It is a **namespaced** resource (not cluster-scoped)
- RAM is measured in **mebibytes** (MiB), CPU clock in **megahertz**, NIC speed in **gigabits per second**
- Storage `type` values: **HDD, SSD, NVME** — know that `rotational` is deprecated in favor of `type`
- Dual-stack NICs produce **separate entries per IP address**
- HardwareData is created as a result of bare-metal **host inspection**, not manually by users in typical workflows
- The `pxe` boolean on NICs indicates PXE boot capability — relevant for bare-metal provisioning boot configuration

