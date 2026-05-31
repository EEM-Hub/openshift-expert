---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-pre-staging-tool
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-pre-st.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:08

Here's the structured summary:

---

## Overview

In bandwidth-constrained environments using GitOps Zero Touch Provisioning (ZTP) to deploy large numbers of clusters, the `factory-precaching-cli` tool allows pre-staging container images on servers before shipping them to remote single-node OpenShift (SNO) sites. This avoids lengthy downloads during bootstrapping and installation by pre-caching OCP images, ZTP-required images, and optionally Day-2 Operator images onto a dedicated disk partition.

## Key Concepts

- **factory-precaching-cli** is a Technology Preview Go binary available in `quay.io/openshift-kni/telco-ran-tools:latest`. **Not production-supported.**
- The tool: downloads RHCOS rootfs, creates a GPT `data` partition at the end of the disk, formats it as XFS, and copies container images for OCP install, ZTP, and optional Day-2 Operators.
- Disk **must not be in use** when RHCOS is written — requires booting from a live ISO.
- Partition **must be at the end of the device** and **labelled `data`** — otherwise `coreos-installer` overwrites it.
- Partition mounted at `/mnt` (symlink to `/var/mnt` in RHCOS).
- Parallel download workers default to **80% of available CPUs**; configurable via `--parallel` / `-p`.
- CPU affinity workaround: prefix commands with `taskset 0xffffffff`.
- Requires RHACM version and multicluster engine (MCE) version from the hub cluster.
- `--du-profile` flag adds Day-2 Operator images for 5G RAN distributed unit profile.
- Supports disconnected/private registries via `--img` and `--generate-imageset`.
- `--exclude-patterns` filters out unnecessary images.

## Commands and Syntax

### Get the tool
```bash
podman pull quay.io/openshift-kni/telco-ran-tools:latest
podman run quay.io/openshift-kni/telco-ran-tools:latest -- factory-precaching-cli -v
```

### Boot from live ISO via Redfish BMC API
```bash
# Check virtual media status
curl --globoff -H "Content-Type: application/json" -k -X GET \
  --user ${username_password} \
  https://$BMC_ADDRESS/redfish/v1/Managers/Self/VirtualMedia/1

# Mount ISO
curl --globoff -L -ku ${username_password} -H "Content-Type: application/json" \
  -d '{"Image": "http://[$HTTPd_IP]/RHCOS-live.iso"}' \
  -X POST https://$BMC_ADDRESS/redfish/v1/Managers/Self/VirtualMedia/1/Actions/VirtualMedia.InsertMedia

# Set one-time boot from virtual CD
curl --globoff -L -ku ${username_password} -H "Content-Type: application/json" \
  -d '{"Boot":{"BootSourceOverrideEnabled":"Once","BootSourceOverrideTarget":"Cd","BootSourceOverrideMode":"UEFI"}}' \
  -X PATCH https://$BMC_ADDRESS/redfish/v1/Systems/Self
```

### Partition the disk
```bash
wipefs -a /dev/nvme0n1                          # Clear disk signatures (required)

podman run -v /dev:/dev --privileged --rm \
  quay.io/openshift-kni/telco-ran-tools:latest -- \
  factory-precaching-cli partition \
  -d /dev/nvme0n1 \                              # Root device
  -s 250                                         # Size in GB

gdisk -l /dev/nvme0n1                            # Verify GPT and partition placement
mount /dev/nvme0n1p1 /mnt/                       # Mount for pre-caching
```

### Download OCP images
```bash
podman run -v /mnt:/mnt -v /root/.docker:/root/.docker --privileged --rm \
  quay.io/openshift-kni/telco-ran-tools -- \
  factory-precaching-cli download \
  -r 4.17.0 \
  --acm-version 2.6.3 \
  --mce-version 2.1.4 \
  -f /mnt \
  --img quay.io/custom/repository                # Optional custom images
```

### Download with DU profile (Day-2 Operators for telco RAN)
```bash
factory-precaching-cli download \
  -r 4.17.0 --acm-version 2.6.3 --mce-version 2.1.4 \
  -f /mnt --du-profile
```

### Key flags
| Flag | Purpose |
|------|---------|
| `-r` | OCP release version |
| `--acm-version` | RHACM version |
| `--mce-version` | Multicluster engine version |
| `-f` | Target folder on disk |
| `--img` | Custom image repository |
| `--du-profile` | Include DU profile Day-2 Operators |
| `--generate-imageset` | Generate imageset for disconnected registries |
| `--parallel` / `-p` | Number of parallel download workers |
| `--exclude-patterns` | File with image patterns to skip |

## Relationships

- **GitOps ZTP** — pre-caching is a preparatory step before ZTP provisioning at remote sites
- **RHACM / MCE** — hub cluster versions determine which images to pre-cache
- **Single-Node OpenShift (SNO)** — primary target deployment topology for edge/telco
- **coreos-installer** — writes RHCOS to disk; partition must be at end and labelled `data` to survive
- **Redfish BMC API / Dell RACADM / HP HPONCFG** — methods to remotely mount live ISO
- **DU Profile** — telco 5G RAN distributed unit profile defines Day-2 Operators
- **Disconnected environments** — supports private registries with TLS certificates

## Exam-Relevant Points

- `factory-precaching-cli` is **Technology Preview** — not supported under production SLAs
- The `data` partition **must be at the end of the disk** and **labelled `data`** so `coreos-installer` preserves it
- Partition formatted as **XFS** with **GPT partition table**
- Mount at `/mnt` (→ `/var/mnt` in RHCOS) for ZTP compatibility
- Disk **must be wiped** before partitioning (`wipefs -a`); tool fails on non-empty disks
- Pull secret goes to `/root/.docker/config.json`
- Default parallel workers = **80% of available CPUs**
- `--du-profile` adds Day-2 Operator images for telco 5G RAN DU workloads
- Need both **RHACM version** and **MCE version** from hub cluster before downloading
- Live ISO boot methods: Dell RACADM, HP HPONCFG, Redfish BMC API
- Container runs `--privileged` with `/dev` mounted for disk operations

