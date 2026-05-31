---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/provisioning-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-provisi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:32



## Overview

The Provisioning custom resource (`metal3.io/v1alpha1`) configures the Provisioning service (Ironic) used to provision bare metal hosts in OpenShift. It is a singleton CR created by the OpenShift installer and consumed by the `cluster-baremetal-operator` to manage metal3 containers. It captures provisioning network settings, DHCP configuration, boot media options, and NIC details for PXE booting bare metal servers.

## Key Concepts

- **Singleton CR**: Only one Provisioning resource exists per cluster, created automatically by the installer.
- **Consumed by `cluster-baremetal-operator`**: Used to bring up and update containers in a metal3 cluster.
- **Provisioning Network modes** (`provisioningNetwork`):
  - **Managed** — Fully managed by the Baremetal IPI solution.
  - **Unmanaged** — Network exists but user manages DHCP; virtual media recommended, PXE available.
  - **Disabled** — No provisioning network; use virtual media or assisted installation. BMCs must be reachable from machine networks. User provides two external IPs for provisioning services.
- **Boot methods**: PXE boot and Virtual Media are both supported.
- **`bootIsoSource`**: Controls where the boot ISO is served from — locally cached (default) or from an external HTTP server.
- **`disableVirtualMediaTLS`**: Turns off TLS on the virtual media server for hardware that cannot handle HTTPS.
- **`provisioningDHCPExternal`** (deprecated in favor of `provisioningNetwork`): Indicates whether DHCP is internal or external to the metal3 cluster.
- **`provisioningDHCPRange`**: Two comma-separated IPs within `provisioningNetworkCIDR`; default is `.10` to `.100`. This is the **only** field that can be changed post-install.
- **`provisioningDNS`**: Off by default; can enable DNS via DHCP on the provisioning network (useful for ZTP).
- **`provisioningIP`**: Must be within the provisioning subnet but outside the DHCP range.
- **`provisioningInterface`** vs **`provisioningMacAddresses`**: Interface name (e.g., `eth1`) or list of MAC addresses; MACs allow heterogeneous interface names across hosts.
- **`provisioningNetworkCIDR`**: The provisioning subnet; IPv6 managed networks cannot exceed `/64`.
- **`virtualMediaViaExternalNetwork`**: When `true`, workers boot via virtual media over the external network.
- **`watchAllNamespaces`**: Defaults to `false` (only `openshift-machine-api`); set `true` to provision bare metal hosts across all namespaces.
- **`preProvisioningOSDownloadURLs`**: CoreOS Live URLs for PXE (`initramfsURL`, `kernelURL`, `rootfsURL`) and virtual media (`isoURL`).

## Commands and Syntax

**API endpoints:**
```
# Collection operations
GET    /apis/metal3.io/v1alpha1/provisionings          # List
POST   /apis/metal3.io/v1alpha1/provisionings          # Create
DELETE /apis/metal3.io/v1alpha1/provisionings          # Delete collection

# Individual resource
GET    /apis/metal3.io/v1alpha1/provisionings/{name}
PUT    /apis/metal3.io/v1alpha1/provisionings/{name}
PATCH  /apis/metal3.io/v1alpha1/provisionings/{name}
DELETE /apis/metal3.io/v1alpha1/provisionings/{name}

# Status subresource
GET    /apis/metal3.io/v1alpha1/provisionings/{name}/status
PUT    /apis/metal3.io/v1alpha1/provisionings/{name}/status
PATCH  /apis/metal3.io/v1alpha1/provisionings/{name}/status
```

**Query with oc:**
```bash
oc get provisioning -o yaml
```

## Relationships

- **cluster-baremetal-operator**: The primary consumer of this CR; manages metal3 pod lifecycle.
- **BareMetalHost (BMH)**: `provisioningMacAddresses` defaults to `BMH.Spec.BootMacAddress` of each master if not set.
- **Ironic**: The underlying provisioning service configured by this CR.
- **Metal3**: The bare metal management framework; this CR configures the metal3 cluster environment.
- **ZTP (Zero Touch Provisioning)**: Benefits from `provisioningDNS` being enabled.
- **Assisted Installation**: An alternative provisioning method when provisioning network is disabled.
- **Machine API / openshift-machine-api namespace**: Default scope unless `watchAllNamespaces` is true.

## Exam-Relevant Points

- The Provisioning CR is a **singleton** — only one per cluster, created by the installer.
- **`provisioningDHCPRange` is the only field modifiable after installation.**
- Three provisioning network modes: **Managed, Unmanaged, Disabled** — know what each means for DHCP and boot method.
- IPv6 provisioning networks in Managed mode are limited to **/64 maximum**.
- `provisioningDHCPExternal` is **deprecated** in favor of `provisioningNetwork`.
- Default DHCP range is `.10` to `.100` of the `provisioningNetworkCIDR`.
- `provisioningIP` must be **inside the subnet but outside the DHCP range**.
- When provisioning network is **Disabled**, BMCs must be accessible from machine networks, and two external IPs are needed for provisioning services.
- `watchAllNamespaces` defaults to `false` — bare metal hosts are only provisioned in `openshift-machine-api` by default.
- `disableVirtualMediaTLS` exists for hardware compatibility — some hardware cannot accept HTTPS links.

