---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/baremetalhost-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-baremet.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:29

## Overview

The BareMetalHost (BMH) is a Custom Resource defined by the Metal3 project (`metal3.io/v1alpha1`) used in OpenShift Container Platform to represent and manage physical bare-metal servers. It provides a declarative API for controlling the full lifecycle of bare-metal hosts — including BMC connectivity, power management, hardware inspection, image provisioning, RAID/firmware configuration, and root device selection.

## Key Concepts

- **BareMetalHost** is the central CR for bare-metal provisioning; API group is `metal3.io/v1alpha1`
- **`.spec.online`** (boolean, required) — controls whether the server should be powered on
- **`.spec.bmc`** — BMC connection details; requires `address` (URL) and `credentialsName` (Secret with `username`/`password` keys)
  - `disableCertificateVerification` disables TLS cert verification for self-signed certs (insecure)
- **`.spec.bootMACAddress`** — MAC address for PXE boot; required for libvirt VMs driven by vbmc
- **`.spec.bootMode`** — boot initialization method; defaults to **UEFI**
- **`.spec.image`** — image to provision; requires `url`; supports `checksum`, `checksumType` (md5/sha256/sha512/auto), and `format` (raw/qcow2/live-iso)
  - `live-iso` format means the ISO is live-booted, not written to disk; checksum is ignored
- **`.spec.externallyProvisioned`** — when true, the operator only manages power and inspection, not the OS image (ignored if `image` is set)
- **`.spec.consumerRef`** — reference to the object using this host; when non-empty, host is considered "in use"
- **`.spec.architecture`** — CPU arch (e.g. `x86_64`, `aarch64`); auto-populated by inspection if unset
- **`.spec.automatedCleaningMode`** — set to `disabled` to skip automated cleaning during provisioning/deprovisioning
- **`.spec.hardwareProfile`** — **deprecated**; use `architecture` and `rootDeviceHints` instead; set to `"empty"` for forward compatibility
- **`.spec.firmware`** — BIOS settings: `simultaneousMultithreadingEnabled`, `sriovEnabled`, `virtualizationEnabled`
- **`.spec.raid`** — supports both hardware and software RAID configurations
  - Software RAID: max 2 devices; first must be RAID-1; second can be RAID-0, RAID-1, or RAID-1+0
  - Set `hardwareRAIDVolumes` to `[]` to clear all hardware RAID configs
- **`.spec.rootDeviceHints`** — guides root disk selection via `deviceName`, `serialNumber`, `wwn`, `model`, `vendor`, `minSizeGigabytes`, `rotational`, etc.
  - Some hints require exact match; `model` and `vendor` allow substring match
- **`.spec.userData`**, **`.spec.metaData`**, **`.spec.networkData`** — references to Secrets containing Config Drive data
- **`.spec.taints`** — authoritative taint list applied to the corresponding Machine; overwrites any external modifications

### Status Fields

- **`.status.operationalStatus`** — current operational status of the host
- **`.status.poweredOn`** — whether the host is currently powered on
- **`.status.provisioning.state`** — what the provisioner is currently doing
- **`.status.provisioning.ID`** — the machine UUID from the provisioning tool
- **`.status.hardware`** — discovered hardware: CPU (arch, count, clock, flags), NICs (MAC, IP, speed, VLANs, PXE capability), storage (type HDD/SSD/NVME, size, WWN, serial), systemVendor
- **`.status.errorMessage`** / **`.status.errorCount`** / **`.status.errorType`** — error tracking
- **`.status.goodCredentials`** / **`.status.triedCredentials`** — BMC credential validation tracking
- **`.status.operationHistory`** — timestamps for register, inspect, provision, deprovision operations

## Commands and Syntax

```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost
metadata:
  name: my-bare-metal-host
  namespace: openshift-machine-api
spec:
  online: true
  bootMACAddress: "00:1a:2b:3c:4d:5e"
  bootMode: UEFI
  bmc:
    address: "ipmi://192.168.1.100"
    credentialsName: my-bmc-secret
    disableCertificateVerification: false
  image:
    url: "http://example.com/rhcos-image.qcow2"
    checksum: "abc123..."
    checksumType: sha256
    format: qcow2
  rootDeviceHints:
    deviceName: "/dev/sda"
    minSizeGigabytes: 100
  firmware:
    virtualizationEnabled: true
    sriovEnabled: true
    simultaneousMultithreadingEnabled: true
  raid:
    hardwareRAIDVolumes: []
  userData:
    name: my-user-data-secret
    namespace: openshift-machine-api
```

```yaml
# BMC credentials Secret
apiVersion: v1
kind: Secret
metadata:
  name: my-bmc-secret
type: Opaque
data:
  username: <base64>
  password: <base64>
```

## Relationships

- **Metal3 / Ironic**: BareMetalHost is the Metal3 project's primary CR; OpenShift uses Ironic as the underlying provisioning backend
- **Machine API**: `consumerRef` typically points to a `Machine` object; taints flow from BMH to Machine to Node
- **Installer (IPI)**: Bare-metal IPI installations create BareMetalHost resources automatically for cluster nodes
- **Secrets**: BMC credentials, userData, metaData, and networkData are all stored as Kubernetes Secrets
- **Config Drive**: metaData and networkData Secrets are injected via Config Drive during provisioning
- **MachineSet/MachinePool**: In scaling scenarios, new BareMetalHost resources are consumed by MachineSets

## Exam-Relevant Points

- The **only required spec field** is `online` (boolean)
- BMC credentials Secret must contain keys named exactly **`username`** and **`password`**
- Default boot mode is **UEFI**
- `hardwareProfile` is **deprecated** — use `architecture` + `rootDeviceHints` instead
- For `live-iso` image format, checksum fields are **ignored**
- Default checksum algorithm is **MD5** if `checksumType` is not specified; use `"auto"` for detection
- Software RAID rules: max **2 devices**, first **must be RAID-1**, second can be RAID-0/1/1+0
- `rootDeviceHints` fields `model` and `vendor` support **substring matching**; all others require **exact match**
- `disableCertificateVerification` on BMC is for self-signed certificates — understand the security trade-off
- `externallyProvisioned: true` means operator manages **power and inspection only** (unless `image` is set, which overrides it)
- Storage device `type` field uses values: **HDD, SSD, NVME**
- The `automatedCleaningMode: disabled` skips disk wiping during provision/deprovision cycles

