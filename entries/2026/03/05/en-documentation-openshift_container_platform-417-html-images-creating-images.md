---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/creating-images
source: sources/en-documentation-openshift_container_platform-417-html-images-creating-images.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:36

## Overview
This page covers best practices and procedures for creating container images for use with OpenShift Container Platform 4.17. It addresses general container image guidelines, OpenShift-specific requirements (arbitrary user IDs, S2I support, logging), image metadata labels, Source-to-Image (S2I) build framework including writing S2I scripts, and testing images.

## Key Concepts

- **Image immutability**: Container images should be built to be used as-is; runtime behavior is configured via environment variables, not by modifying the image.
- **Arbitrary user IDs**: OpenShift runs containers with arbitrarily assigned UIDs for security. Directories/files written by processes must be owned by root group (GID 0) and group-writable (`chgrp -R 0 /dir && chmod -R g=u /dir`).
- **Single process per container**: Avoid running multiple services in one container; use pods to colocate related containers.
- **`exec` in wrapper scripts**: Use `exec` to replace the wrapper script process with the actual application so signals (e.g., SIGINT) are delivered correctly to PID 1.
- **Layer optimization**: Combine related commands in a single `RUN` statement to reduce layers and image size; clean temp files in the same layer they're created (`yum install && yum clean all` in one `RUN`).
- **Dockerfile instruction ordering**: Place rarely-changing instructions (e.g., `yum install`) before frequently-changing ones (e.g., `ADD myfile`) to maximize build cache reuse.
- **S2I (Source-to-Image)**: A framework that takes application source code + builder image and produces a runnable container image. Three elements: sources, S2I scripts, builder image.
- **S2I scripts**: `assemble` (build the app), `run` (execute the app), `save-artifacts` (incremental builds), `usage` (help), `test/run` (test the builder). Scripts are searched in order: build config → `.s2i/bin` in source → default image URL label.
- **Volumes for persistent data**: All persistent data must go in volumes; container filesystem is ephemeral.
- **Logging**: Send all logs to stdout; OpenShift collects stdout and routes it to centralized logging.
- **No privileged ports**: Container processes must not listen on ports below 1024 since they run as non-root.
- **No sshd**: Use `oc exec` or `oc rsh` instead of SSH to access containers.
- **No default passwords**: Use environment variables for credentials; avoid hardcoded secrets.
- **/etc/passwd must not exist in the image**: CRI-O injects random UIDs into `/etc/passwd`; if the file already exists, injection fails.

## Commands and Syntax

```dockerfile
# Proper layer optimization — clean in same RUN
RUN yum -y install mypackage && yum -y install myotherpackage && yum clean all -y

# Support arbitrary user IDs
RUN chgrp -R 0 /some/directory && \
    chmod -R g=u /some/directory

# Dockerfile instruction ordering (good)
FROM foo
RUN yum -y install mypackage && yum clean all -y
ADD myfile /test/myfile

# Image metadata labels
LABEL io.openshift.tags="mongodb,mongodb24,nosql"
LABEL io.openshift.wants="mongodb,redis"
LABEL io.k8s.description="The MySQL 5.5 Server with master-slave replication support"
LABEL io.openshift.non-scalable="true"
LABEL io.openshift.min-memory="16Gi"
LABEL io.openshift.min-cpu="4"
```

**S2I scripts** (placed in `.s2i/bin/` or referenced via `io.openshift.s2i.scripts-url` label):
- `assemble` — build/prepare the application
- `run` — execute the application
- `save-artifacts` — gather artifacts for incremental builds
- `usage` — print builder usage info
- `test/run` — test the builder image

**S2I script location resolution order:**
1. Script specified in build configuration
2. Script in application source `.s2i/bin` directory
3. Script at the default image URL from `io.openshift.s2i.scripts-url` label

**Label URL formats:** `image:///path_to_scripts_dir` or `file:///path`

## Relationships

- **Builds (S2I, Docker, Custom)**: This topic feeds directly into how OpenShift build strategies work — S2I builds rely on builder images following these guidelines.
- **Security Context Constraints (SCCs)**: Arbitrary UID requirement ties to the `restricted` SCC; builder service accounts may need `anyuid` SCC for S2I images without numeric `USER`.
- **Pods and Services**: Single-process-per-container guideline relies on pod colocation; inter-image communication uses OpenShift Services.
- **Persistent Volumes**: Volume guidelines connect to PV/PVC storage concepts.
- **Image Streams**: Tagging and compatibility guidelines relate to how image streams track image versions.
- **Centralized Logging**: stdout logging guideline connects to the OpenShift logging stack (e.g., cluster logging operator).
- **Probes**: Liveness/readiness probe documentation connects to pod health management.
- **Templates**: Providing templates with images connects to the OpenShift template system.
- **cgroups**: Resource tuning via cgroups connects to resource limits/requests on pods.

## Exam-Relevant Points

- OpenShift runs containers with **arbitrary user IDs** — images must set root group ownership and `g=u` permissions on writable directories.
- **Processes must not listen on privileged ports** (below 1024) because containers don't run as root.
- The `/etc/passwd` file **must not exist** in the container image; CRI-O injects random UIDs into it at runtime.
- Use `exec` in wrapper scripts so signals reach the main process (PID 1).
- Combine `yum install` and `yum clean all` in a **single RUN** statement to avoid bloated layers.
- Place **rarely-changing instructions first** in Dockerfiles for cache efficiency.
- S2I script search order: build config → `.s2i/bin` → `io.openshift.s2i.scripts-url` label.
- The two **required S2I scripts** are `assemble` and `run`.
- Key OpenShift image labels: `io.openshift.tags`, `io.openshift.wants`, `io.k8s.description`, `io.openshift.non-scalable`, `io.openshift.min-memory`, `io.openshift.min-cpu`.
- To allow S2I images without numeric `USER` to build, add the builder service account to the **`anyuid` SCC**: `system:serviceaccount:<project>:builder`.
- All logging should go to **stdout** for collection by OpenShift's centralized logging.
- Use **environment variables** (not embedded config) for runtime configuration and secrets.
- Use `oc exec` or `oc rsh` instead of SSH to access running containers.

