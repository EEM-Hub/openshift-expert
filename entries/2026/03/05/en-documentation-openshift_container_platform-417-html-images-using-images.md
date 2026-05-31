---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/using-images
source: sources/en-documentation-openshift_container_platform-417-html-images-using-images.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:40

## Overview
This page covers how to use container images in OpenShift Container Platform 4.17, focusing on Source-to-Image (S2I) builder images. S2I automates building containerized applications by injecting source code into pre-configured runtime base images, eliminating the need for manual Dockerfile configuration. The page also explains how to customize S2I behavior through wrapper scripts.

## Key Concepts
- **Source-to-Image (S2I)**: A build process that injects application source code into a builder image to produce a ready-to-run container image without manual configuration.
- **S2I Builder Images**: Runtime base images for languages like Node.js, Python, Perl, and Java that serve as foundations for application builds.
- **Red Hat Registry** (`registry.redhat.io`): Where official Red Hat container images are hosted.
- **Red Hat Quay Registry**: OCP's supported S2I, database, and Jenkins images live in the `openshift4` repository (e.g., `quay.io/openshift-release-dev/ocp-v4.0-<address>`).
- **xPaaS middleware images**: Found in product repos on the Red Hat Registry, suffixed with `-openshift` (e.g., `registry.redhat.io/jboss-eap-6/eap64-openshift`).
- **Cluster Samples Operator**: Makes S2I images available in the cluster.
- **Version compatibility**: Newer container images are **not** compatible with earlier OCP versions — must match image version to OCP version.
- **Buildah**: The tool that actually creates the final container image after S2I completes its steps.

## Commands and Syntax

**S2I Build Process Steps (in order):**
1. `FROM <builder image>`
2. Copy source code to a defined location in the builder image
3. Run the **assemble** script
4. Set the **run** script as the default command
5. Buildah creates the container image

**Inspect S2I script location in a builder image:**
```bash
podman inspect --format='{{ index .Config.Labels "io.openshift.s2i.scripts-url" }}' wildfly/wildfly-centos7
# Output: image:///usr/libexec/s2i
```

**Custom assemble wrapper script (`.s2i/bin/assemble`):**
```bash
#!/bin/bash
echo "Before assembling"
/usr/libexec/s2i/assemble
rc=$?
if [ $rc -eq 0 ]; then
    echo "After successful assembling"
else
    echo "After failed assembling"
fi
exit $rc
```

**Custom run wrapper script (`.s2i/bin/run`):**
```bash
#!/bin/bash
echo "Before running application"
exec /usr/libexec/s2i/run
```

**Critical rule**: When wrapping the **run** script, you **must** use `exec` to invoke the default run script to ensure proper signal handling. This means no commands can follow the `exec` call.

## Relationships
- **Cluster Samples Operator**: Manages availability of S2I builder images in the cluster.
- **Build Strategies**: S2I is one of the build strategies available in OCP (alongside Docker and Custom builds).
- **Developer Console**: S2I builder images are accessible via the **+Add** view → **Developer Catalog** → **Builder Images**.
- **Red Hat Software Collections**: Foundation images for runtime environments (Node.js, Perl, Python).
- **Red Hat Build of OpenJDK**: Used for Java-based S2I builds.
- **Image Registries**: Ties into `registry.redhat.io` and Quay for image sourcing.

## Exam-Relevant Points
- S2I build steps: FROM → copy source → assemble → set run script → Buildah creates image.
- S2I scripts location is stored in the `io.openshift.s2i.scripts-url` label on the builder image.
- Custom S2I scripts go in `.s2i/bin/` directory (e.g., `.s2i/bin/assemble`, `.s2i/bin/run`).
- **Must use `exec`** when wrapping the run script for proper signal handling.
- Official images come from `registry.redhat.io`; OCP-specific images from `quay.io/openshift-release-dev/`.
- xPaaS images are suffixed with `-openshift`.
- Container image versions must match the OCP version — they are **not** backward compatible.
- S2I builder images are accessible in the Developer Console under **Developer Catalog → Builder Images**.

