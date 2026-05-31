---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/gathering-cluster-data
source: sources/en-documentation-openshift_container_platform-417-html-support-gathering-cluster.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:04

The summary has been prepared. Here it is:

---

## Overview

The `oc adm must-gather` command is the primary tool for collecting debugging information from an OpenShift cluster when opening a support case with Red Hat. It collects resource definitions and service logs by creating a temporary pod on a control plane node, gathering data, and writing it to a local `must-gather.local` directory. It supports default collection, feature-specific collection via plugin images, and targeted collection such as audit logs or network logs.

## Key Concepts

- `oc adm must-gather` collects resource definitions and service logs by default
- A new pod is created in a new project (namespace) on the cluster to perform collection
- Default output directory starts with `must-gather.local` in the current working directory
- Audit logs are **not** collected by default (to reduce file size) — must be explicitly requested
- The tool picks a **random control plane node** by default; this may land on a `NotReady`/`SchedulingDisabled` node
- If `must-gather` fails (e.g., can't schedule a pod), use `oc adm inspect` as a fallback
- Multiple `--image` arguments can be specified in a single command to gather data for multiple features
- In disconnected environments, you must import the default must-gather image as an image stream first
- When submitting to Red Hat Support, include the **cluster ID** and date in the compressed filename
- The `--volume-percentage` flag (default 30%) limits how much of the pod's volume can be used

## Commands and Syntax

**Basic must-gather:**
```bash
oc adm must-gather
```

**Gather audit logs:**
```bash
oc adm must-gather -- /usr/bin/gather_audit_logs
```

**Gather network logs:**
```bash
oc adm must-gather -- gather_network_logs
```

**Feature-specific collection (e.g., OpenShift Virtualization):**
```bash
oc adm must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.17.33
```

**Combine default + feature-specific:**
```bash
oc adm must-gather \
  --image-stream=openshift/must-gather \
  --image=registry.redhat.io/container-native-virtualization/cnv-must-gather-rhel9:v4.17.33
```

**Run in a specific namespace:**
```bash
oc adm must-gather --run-namespace <namespace> --image=<image>
```

**Disconnected environment — import image stream first:**
```bash
oc import-image is/must-gather -n openshift
```

**Compress the archive:**
```bash
tar cvaf must-gather-$(date +"%m-%d-%Y-%H-%M-%S")-<cluster_id>.tar.gz <must_gather_local_dir>
```

**Key flags:**

| Flag | Description |
|------|-------------|
| `--image` | Specify a must-gather plugin image |
| `--image-stream` | Specify an image stream for the plugin |
| `--dest-dir` | Set local output directory |
| `--node-name` | Target a specific node |
| `--run-namespace` | Use an existing namespace instead of a temporary one |
| `--since` / `--since-time` | Filter logs by duration or RFC3339 timestamp |
| `--timeout` | Gathering timeout (default: 10 minutes) |
| `--volume-percentage` | Max volume usage (default: 30%) |
| `--host-network` | Run pods with hostNetwork: true |
| `--all-images` | Collect from all Operator-annotated images |

**Feature-specific images** exist for: OpenShift Virtualization, Serverless, Service Mesh, Hosted Control Planes, Migration Toolkit, ODF, Logging, Network Observability, Local Storage, Compliance, GitOps, LVM, PTP, Sandboxed Containers, NUMA Resources, Secrets Store CSI, and Workload Availability operators.

## Relationships

- **`oc adm inspect`** — fallback when must-gather can't schedule pods; collects data for specific resources
- **Support Cases** — must-gather archives are the primary artifact attached to Red Hat support cases
- **Cluster ID** — required for naming archives; obtained via cluster metadata
- **Disconnected Environments** — requires mirroring and importing the must-gather image stream
- **Operator Annotations** — operators with `operators.openshift.io/must-gather-image` are discovered by `--all-images`
- **Hosted Control Planes** — have separate troubleshooting/gathering procedures

## Exam-Relevant Points

- The command is `oc adm must-gather` — requires **cluster-admin** role
- Audit logs require explicit `-- /usr/bin/gather_audit_logs`; they are NOT collected by default
- Network logs require `-- gather_network_logs`; by default only OVN nbdb/sbdb databases are collected
- Default timeout is **10 minutes**; default volume limit is **30%**
- Pod runs on a **random control plane node** by default — use `--node-name` to pin
- In disconnected environments: `oc import-image is/must-gather -n openshift`
- `oc adm inspect` is the fallback when must-gather pod can't be scheduled
- Multiple `--image` flags can be combined in one command
- To get default data AND feature data together, add `--image-stream=openshift/must-gather`

