---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/working-with-containers
source: sources/en-documentation-openshift_container_platform-417-html-nodes-working-with-contai.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:58

## Overview

This page covers working with containers in OpenShift Container Platform 4.17, including understanding container fundamentals, kernel memory considerations, container engine/runtime architecture (CRI-O, runC, crun), init containers for pre-deployment tasks, using volumes to persist container data, and configuring container port forwarding.

## Key Concepts

- **Containers** are the basic units of OCP applications that isolate processes to provide portable micro-services
- **RHEL kernel memory (`kmem_cache`)**: On high-CPU nodes, containers may consume more memory than expected due to per-cgroup `kmem_cache` with `cpu_cache` and NUMA node caches. Memory overhead formula: `$(nproc) × 1/2 MiB`
- **Container engine**: CRI-O (Kubernetes-native, runs as systemd service on each node)
- **Container runtime**: runC (default, Go-based, by Docker/OCP) or crun (C-based, by Red Hat) — both OCI-compliant
- **crun advantages**: smaller binary, quicker processing, lower memory footprint
- **runC advantages**: most popular OCI runtime, longer production tenure, CRI-O default
- **Init containers**: specialized containers that run sequentially before app containers; must all complete successfully before app containers start
- **Volumes**: mounted filesystems for pods; containers are NOT persistent by default — data is lost on restart
- **`emptyDir`**: simplest volume type, temporary directory on a single machine; may be restricted by FSGroup quota
- OCP runs `fsck` before `mount` on volumes to check/repair filesystem errors
- Volume types supported: `emptyDir`, `hostPath`, `secret`, `configmap`, `persistentVolumeClaim`, `projected`
- **Port forwarding**: use `oc port-forward` to connect to a specific pod port from the local machine

## Commands and Syntax

```bash
# Init container pod creation
oc create -f myapp.yaml
oc get pods              # Status shows Init:0/2, Init:1/2, then Running

# Volume management with oc set volume
oc set volume <object_type>/<name> [options]              # List volumes
oc set volume <object_type>/<name> --add [options]        # Add volume
oc set volume <object_type>/<name> --remove [options]     # Remove volume

# Add emptyDir volume
oc set volume dc/registry --add

# Add secret volume with mount path
oc set volume rc/r1 --add --name=v1 --type=secret --secret-name='secret1' --mount-path=/data

# Add PVC volume to specific container
oc set volume -f dc.json --add --name=v1 --type=persistentVolumeClaim \
  --claim-name=pvc1 --mount-path=/data --containers=c1

# Update volume (--overwrite required)
oc set volume dc/registry --add --overwrite --name=v1 --type=secret --secret-name='secret2'

# Remove specific volume
oc set volume dc/registry --remove --name=v1

# Remove all volumes (requires --confirm)
oc set volume dc/registry --remove --confirm

# Port forwarding
oc port-forward pod/mypod 5000 8000        # Forward local 5000→pod 5000, 8000→pod 8000
oc port-forward pod/mypod 8888:5000        # Forward local 8888 → pod 5000
oc port-forward pod/mypod :5000            # Random local port → pod 5000
oc port-forward pod/mypod 0:5000           # Random local port → pod 5000
```

**Init container YAML structure:**
```yaml
spec:
  initContainers:
  - name: init-myservice
    image: registry.access.redhat.com/ubi9/ubi:latest
    command: ['sh', '-c', 'until getent hosts myservice; do echo waiting; sleep 2; done;']
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: [ALL]
```

## Relationships

- **Container runtimes** → configured via `ContainerRuntimeConfig` CR (Machine Configuration topic)
- **Volumes** → ties to Persistent Volumes, Persistent Volume Claims, Storage Classes
- **Init containers** → Kubernetes-native concept; relates to pod lifecycle and deployment strategies
- **Security contexts** in examples → connects to SCCs (Security Context Constraints)
- **`emptyDir` + FSGroup** → relates to cluster-level storage quota configuration
- **Port forwarding** → relates to Services, Routes, and network debugging

## Exam-Relevant Points

- **Default container runtime** is **runC**; **crun** is the alternative (as of OCP 4.17)
- **CRI-O** is the container engine (not Docker) — runs as a **systemd service** on each node
- Kernel memory overhead formula: **`$(nproc) × 1/2 MiB`** — set container memory requests accordingly
- Init containers run **sequentially** and each must **complete successfully** before the next starts
- Pod status shows **`Init:X/Y`** while init containers are running
- **`oc set volume`** is the CLI tool for managing volumes; `--add`, `--remove` are the operations
- **`--overwrite`** flag is required when updating an existing volume
- **`--confirm`** flag is required when removing all volumes from an object
- Default volume type when using `--add` is **`emptyDir`**
- **Do NOT mount volumes to `/`** or paths identical in host and container — risk of host corruption
- `oc port-forward` supports formats: `local:remote`, `:remote` (random local), `0:remote` (random local)
- Containers are **ephemeral by default** — volumes are needed for persistence
- OCP automatically runs **`fsck`** on volumes before mounting

