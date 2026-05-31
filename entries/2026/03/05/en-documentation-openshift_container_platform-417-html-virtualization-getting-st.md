---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/getting-started
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-getting-st.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:16

## Overview

This page covers getting started with OpenShift Virtualization on OpenShift Container Platform 4.17, including planning and installation, creating and managing virtual machines (VMs), using the `virtctl` CLI tool, migrating VMs from external providers, and using `libguestfs` tools for disk image manipulation.

## Key Concepts

- **OpenShift Virtualization** enables running virtual machines alongside containers on OpenShift Container Platform
- **`virtctl`** is the dedicated CLI tool for managing OpenShift Virtualization resources (VMs, VMIs, instance types, preferences)
- **Virtual Machine Instance (VMI)** is the running representation of a VM; most `virtctl` VM commands also apply to VMIs
- VMs are **connected to the pod network by default**; secondary networks (Linux bridge, OVN-Kubernetes, SR-IOV) can be attached
- VMs can be created from **Red Hat images** (templates or instance types) or **custom images** (container registry, web page, local upload, PVC clone)
- **Migration Toolkit for Virtualization (MTV)** is a separate product (not part of OpenShift Virtualization) used to migrate VMs from VMware vSphere, RHOSP, Red Hat Virtualization, OVA files, or other OCP clusters
- **`libguestfs`** tools allow viewing, editing, and modifying VM disk images; deployed via `virtctl guestfs`
- **Hot plug/unplug** allows adding or removing volumes from running VMs; requires the `HotplugVolumes` feature gate
- **Memory dump** outputs VM memory to a PVC; PVC must use `FileSystem` volume mode and be sized as `(VMMemorySize + 100Mi) * FileSystemOverhead`
- Cluster configuration requires **`cluster-admin` privileges**

## Commands and Syntax

### Installing virtctl

```bash
# RHEL 9+ / Linux
tar -xvf <virtctl-version-distribution.arch>.tar.gz
chmod +x <path/virtctl-file-name>
export KUBECONFIG=/home/<user>/clusters/current/auth/kubeconfig

# RHEL 8 via RPM
subscription-manager repos --enable cnv-4.17-for-rhel-8-x86_64-rpms
yum install kubevirt-virtctl
```

### VM Lifecycle Management

```bash
virtctl start <vm_name>              # Start a VM
virtctl start --paused <vm_name>     # Start paused (interrupt boot via VNC)
virtctl stop <vm_name>               # Stop a VM
virtctl stop <vm_name> --grace-period 0 --force  # Force stop (risk of data loss)
virtctl pause vm <vm_name>           # Pause (state kept in memory)
virtctl unpause vm <vm_name>         # Unpause
virtctl restart <vm_name>            # Restart
virtctl migrate <vm_name>            # Live migrate
virtctl migrate-cancel <vm_name>     # Cancel migration
```

### VM Connection

```bash
virtctl console <vm_name>            # Serial console
virtctl vnc <vm_name>                # VNC console (requires virt-viewer)
virtctl ssh -i <ssh_key> <user>@<vm_name>   # SSH
virtctl scp -i <ssh_key> <file> <user>@<vm_name>  # Copy file to VM
virtctl expose vm <vm_name> --name <svc> --type NodePort --port 22  # Expose port
```

### VM Creation (Manifests)

```bash
virtctl create vm --name <vm_name>
virtctl create vm --instancetype <instancetype_name>
virtctl create instancetype --cpu <cpu> --memory <mem> --name <name>
virtctl create preference --name <pref_name>
```

### VM Export and Image Upload

```bash
virtctl vmexport create <name> --vm=<vm_name>
virtctl vmexport download <name> --output=disk.img.gz --volume=<vol>
virtctl image-upload dv <dv_name> --size=<size> --image-path=</path/to/image>
```

### Memory Dump

```bash
virtctl memory-dump get <vm_name> --claim-name=<pvc_name>
virtctl memory-dump get <vm_name> --claim-name=<pvc> --create-claim --storage-class=<sc>
virtctl memory-dump remove <vm_name>
```

### Hot Plug Volumes

```bash
virtctl addvolume <vm_name> --volume-name=<dv_or_pvc> [--persist]
virtctl removevolume <vm_name> --volume-name=<virtual_disk>

# Enable feature gate
oc patch hyperconverged kubevirt-hyperconverged -n openshift-cnv \
  --type json -p '[{"op": "add", "path": "/spec/featureGates", "value": "HotplugVolumes"}]'
```

### Libguestfs (via `virtctl guestfs`)

```bash
virtctl guestfs -n <namespace> <pvc_name>     # Deploy libguestfs container
virt-edit -a /dev/vda /etc/motd                # Edit file in guest
virt-customize -a /dev/vda --ssh-inject root:string:<pubkey>  # Inject SSH key
virt-df -a /dev/vda -h                         # Check disk usage
virt-sysprep -a /dev/vda                       # Seal disk as template
```

## Relationships

- **Storage**: VMs require storage volumes (CSI providers, local storage via HPP, PVCs); relates to DataVolumes and boot source configuration
- **Networking**: Connects to OVN-Kubernetes, Linux bridge, and SR-IOV networking topics; default is pod network
- **Live Migration**: VM migration depends on shared storage and network configuration
- **OADP**: Backup and restore of VMs uses OpenShift API for Data Protection
- **Kubernetes NMState Operator**: Recommended for network configuration during planning
- **HyperConverged CR**: Central configuration resource in `openshift-cnv` namespace; controls feature gates
- **Migration Toolkit for Virtualization (MTV)**: Separate operator for migrating from external platforms (VMware, RHOSP, RHV)
- **Instance Types and Preferences**: Abstraction layer for standardizing VM resource profiles

## Exam-Relevant Points

- **`virtctl` is installed separately** — downloaded from the web console or via RPM (`kubevirt-virtctl` package on RHEL 8)
- VMs connect to the **pod network by default**; secondary networks require explicit configuration
- **MTV is not part of OpenShift Virtualization** — it requires separate installation
- `virtctl stop --grace-period 0 --force` **can cause data loss**
- `virtctl start --paused` allows **interrupting boot from VNC console**
- Hot plug requires enabling `HotplugVolumes` feature gate on the **HyperConverged CR in `openshift-cnv` namespace**
- Memory dump PVC size formula: **(VMMemorySize + 100Mi) × FileSystemOverhead**, volume mode must be **FileSystem**
- `--persist` flag on `virtctl addvolume` **permanently mounts** the disk (does not apply to VMIs, only VMs)
- `virtctl guestfs` uses **kvm by default** for performance; must set `--kvm=false` on clusters without kvm-capable nodes
- The **`<pvc_name>` argument is required** for `virtctl guestfs`
- `virt-sysprep` is used to **seal a VM disk image as a template**
- Three secondary network types: **Linux bridge, OVN-Kubernetes, SR-IOV**

