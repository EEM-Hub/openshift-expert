---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/samples-operator-alt-registry
source: sources/en-documentation-openshift_container_platform-417-html-images-samples-operator-a.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:39

## Overview
This page covers how to use the Cluster Samples Operator with an alternate or mirror registry in OpenShift Container Platform 4.17. It details setting up a mirror registry, configuring credentials, mirroring OCP images, and configuring image streams to use the mirrored content — essential for disconnected/restricted network installations.

## Key Concepts
- **Mirror registry**: A container registry placed on a host with access to both your network and the internet, used to serve OCP images in disconnected environments
- **Connected mirroring**: Mirroring directly from a host that can access both the internet and the mirror registry
- **Disconnected mirroring**: Mirroring images to a filesystem/removable media, then transferring to the restricted environment
- **Supported mirror registries**: Red Hat Quay, JFrog Artifactory, Sonatype Nexus Repository, Harbor, or the *mirror registry for Red Hat OpenShift* (small-scale, included with subscriptions)
- **Registry requirement**: Must support Docker v2-2 manifest format
- **OpenShift image registry cannot be used as the mirror target** — it does not support pushing without a tag
- **Mirror registries must be highly available** and match the production availability of OCP clusters
- **`imagestreamtag-to-image` config map**: Created during installation in `openshift-cluster-samples-operator` namespace; maps each image stream tag to its source image — assists with mirroring
- **Cluster Samples Operator** in disconnected installs defaults to `Removed` status; must be set to `Managed` to install image streams
- **Image stream imports do not use the mirror/search mechanism** — you must explicitly set `samplesRegistry` to the mirror hostname
- The `cli`, `installer`, `must-gather`, and `tests` image streams are **not managed** by the Cluster Samples Operator

## Commands and Syntax

**Configuring pull secret credentials:**
```bash
# Copy and format pull secret
cat ./pull-secret | jq . > <path>/<pull_secret_file_in_json>

# Generate base64 credentials for mirror registry
echo -n '<user_name>:<password>' | base64 -w0
```

**Setting environment variables for mirroring:**
```bash
OCP_RELEASE=<release_version>          # e.g., 4.20.1
LOCAL_REGISTRY='<host>:<port>'
LOCAL_REPOSITORY='<repo_name>'         # e.g., ocp4/openshift4
PRODUCT_REPO='openshift-release-dev'
LOCAL_SECRET_JSON='<path_to_pull_secret>'
RELEASE_NAME="ocp-release"
ARCHITECTURE=<arch>                    # x86_64, aarch64, s390x, ppc64le
```

**Mirroring images (connected):**
```bash
oc adm release mirror -a ${LOCAL_SECRET_JSON} \
  --from=quay.io/${PRODUCT_REPO}/${RELEASE_NAME}:${OCP_RELEASE}-${ARCHITECTURE} \
  --to=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY} \
  --to-release-image=${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}:${OCP_RELEASE}-${ARCHITECTURE}
```

**Mirroring images (disconnected — to removable media):**
```bash
# Mirror to directory
oc adm release mirror -a ${LOCAL_SECRET_JSON} \
  --to-dir=${REMOVABLE_MEDIA_PATH}/mirror \
  quay.io/${PRODUCT_REPO}/${RELEASE_NAME}:${OCP_RELEASE}-${ARCHITECTURE}

# Upload from directory to local registry
oc image mirror -a ${LOCAL_SECRET_JSON} \
  --from-dir=${REMOVABLE_MEDIA_PATH}/mirror \
  "file://openshift/release:${OCP_RELEASE}*" ${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}
```

**Extracting installer from mirrored content:**
```bash
oc adm release extract -a ${LOCAL_SECRET_JSON} \
  --command=openshift-install \
  "${LOCAL_REGISTRY}/${LOCAL_REPOSITORY}:${OCP_RELEASE}-${ARCHITECTURE}"
```

**Configuring image streams with mirror registry:**
```bash
# List images in an image stream
oc get is <imagestream> -n openshift -o json | jq .spec.tags[].from.name | grep registry.redhat.io

# Mirror a specific image
oc image mirror registry.redhat.io/rhscl/ruby-25-rhel7:latest ${MIRROR_ADDR}/rhscl/ruby-25-rhel7:latest

# Create CA trust configmap
oc create configmap registry-config --from-file=${MIRROR_ADDR_HOSTNAME}..5000=$path/ca.crt -n openshift-config

# Patch image config with trusted CA
oc patch image.config.openshift.io/cluster \
  --patch '{"spec":{"additionalTrustedCA":{"name":"registry-config"}}}' --type=merge

# Edit Cluster Samples Operator config (set samplesRegistry)
oc edit configs.samples.operator.openshift.io -n openshift-cluster-samples-operator
```

## Relationships
- **Disconnected/restricted network installations** — this is the primary use case for mirror registries
- **Cluster Samples Operator** — manages most image streams in the `openshift` namespace; must be configured to point to the mirror
- **`install-config.yaml`** — the `imageContentSources` section from mirror output must be added to it
- **`image.config.openshift.io/cluster`** — cluster-wide image configuration resource for trusted CAs
- **CRI-O** — to verify mirrored image sources, check `Trying to access` log entries (not `crictl images`)
- **Pull secrets** — stored in JSON format with auth entries per registry; must include both Red Hat and mirror registry credentials

## Exam-Relevant Points
- The **OpenShift image registry cannot be used as a mirror target** (no tagless push support)
- Mirror registries must support **Docker v2-2** manifest format
- `PRODUCT_REPO` must be `openshift-release-dev` and `RELEASE_NAME` must be `ocp-release` for production
- The `imageContentSources` output from `oc adm release mirror` must be recorded and added to `install-config.yaml`
- The installer **must be extracted from mirrored content** using `oc adm release extract` to ensure version correctness
- In disconnected installs, Cluster Samples Operator defaults to **`Removed`**; change to **`Managed`** to install samples
- `samplesRegistry` must be explicitly set — image stream imports **do not use mirror/search mechanisms**
- Use `skippedImagestreams` for image streams you haven't mirrored, or set operator to `Removed` to purge all samples
- The `imagestreamtag-to-image` config map in `openshift-cluster-samples-operator` namespace assists with identifying which images to mirror
- Use `--skip-missing` flag to work around `error: unable to retrieve source image` errors during mirroring

