---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/architecture/architecture-rhcos
source: sources/en-documentation-openshift_container_platform-417-html-architecture-architecture.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:22

## Overview

Red Hat Enterprise Linux CoreOS (RHCOS) is the immutable, container-optimized operating system that underpins OpenShift Container Platform 4.x. It is the **only supported OS for control plane nodes** and the default for worker nodes (though RHEL can be used for workers). RHCOS is configured at provisioning time via Ignition config files, and all subsequent changes are managed remotely through the Machine Config Operator (MCO), enforcing a "controlled immutability" model.

## Key Concepts

- **RHCOS is based on RHEL** — same kernel, RPM packages, systemd init system, and security standards.
- **Controlled immutability** — the OS is mostly read-only; configuration is managed by the cluster, not by admins logging into nodes.
- **CRI-O is the only container engine** in OpenShift clusters (not Docker). It can use `runC` or `crun` as the container runtime.
- **Container tools**: `podman` (run/manage containers), `skopeo` (copy/sign images), `crictl` (CRI-O debugging) replace the Docker CLI. Direct use on RHCOS is discouraged except for debugging.
- **rpm-ostree** delivers transactional, atomic OS upgrades via container images. Rollback is a single reboot.
- **bootupd** handles firmware and bootloader updates (UEFI and legacy BIOS) on x86_64, ppc64le, aarch64.
- **Filesystem layout**:
  - `/usr` — read-only (OS binaries/libraries)
  - `/etc`, `/boot`, `/var` — writable, but only intended to be changed by the MCO
  - `/var/lib/containers` — container image graph storage
- **Ignition** is the first-boot provisioning utility; it runs from initramfs, configures disks/files/users, and the machine is ready without a reboot.
- **Ignition is declarative** — partial configurations are not possible; if setup fails, the machine is not added to the cluster.
- **Ignition supports RAID but not LVM**.
- Ignition config files contain certificates that **expire after 24 hours**; use them within **12 hours** of generation.
- **Default user**: `core` (SSH key injected via Ignition).

## Commands and Syntax

```bash
# Generate Ignition config files
openshift-install create ignition-configs --dir $HOME/testconfig
# Produces: bootstrap.ign, master.ign, worker.ign

# View Ignition config contents
cat $HOME/testconfig/bootstrap.ign | jq

# Decode base64-encoded file content from Ignition
echo <base64-string> | base64 --decode

# List machine config pools
oc get machineconfigpools

# List all machine configs
oc get machineconfig

# See files managed by a specific machine config
oc describe machineconfigs 01-worker-container-runtime | grep Path:
```

## Relationships

- **Machine Config Operator (MCO)** — manages all post-installation OS configuration and upgrades for RHCOS nodes; applies MachineConfig objects.
- **MachineConfigPool** — groups nodes (master/worker) and their rendered machine configs.
- **Ignition** — handles first-boot configuration; MCO takes over afterward using the same Ignition config spec format.
- **install-config.yaml** — feeds into `openshift-install` which generates Ignition configs.
- **Day-1 vs Day-2 customizations** — Day-1 via Ignition/manifests during install; Day-2 via MachineConfig CRs or Operator custom resources after cluster is running.
- **Bootstrap machine** — serves Ignition configs to control plane nodes; workers get configs from control plane nodes (via API endpoint on port 22623).
- **ContainerRuntimeConfig CR** — used to switch between `runC` and `crun`.

## Exam-Relevant Points

- RHCOS is **mandatory for control plane nodes**; workers can optionally run RHEL.
- The container engine is **CRI-O** (not Docker) — this is frequently tested.
- Ignition runs **only on first boot** from initramfs; subsequent changes go through the MCO.
- Ignition is **declarative, not procedural** — machines cannot be partially configured.
- Ignition config certificates expire after **24 hours**; best practice is to use within **12 hours**.
- Machine configs are applied in **lexicographic order** (00* through 99*); last file wins for conflicts.
- The rendered MachineConfig is a **union** of all input MachineConfig objects for a pool.
- `/usr` is **read-only**; `/etc`, `/boot`, `/var` are writable but MCO-managed.
- Worker Ignition configs reference the bootstrap/control plane via `https://api.<cluster>:22623/config/worker`.
- Prefer **Kubernetes workload objects** (DaemonSet, Deployment) over node-level customization to reduce upgrade risk.
- Day-1 customization examples: kernel arguments, disk encryption (FIPS), kernel modules, chronyd settings.
- `rpm-ostree` upgrades are **atomic** with single-reboot rollback capability.

