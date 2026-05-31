---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/configuring-samples-operator
source: sources/en-documentation-openshift_container_platform-417-html-images-configuring-sample.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:36

## Overview
The Cluster Samples Operator manages sample image streams and templates in the `openshift` namespace of an OpenShift Container Platform cluster. It is **deprecated** as of OCP 4.17 — only existing S2I builder image streams and templates continue receiving updates. The Operator automatically installs, updates, and version-matches sample content, and can be configured to work with alternate registries for restricted/disconnected environments.

## Key Concepts
- **Management States**: Three modes control the Operator's behavior:
  - **Managed** (default): Actively manages samples, pulls from registry, installs templates
  - **Unmanaged**: Ignores updates to config and samples in `openshift` namespace
  - **Removed**: Deletes all managed image streams and templates, then behaves like Unmanaged
- **Deprecation**: No new non-S2I content will be added. S2I builders still updated: Ruby, Python, Node.js, Perl, PHP, HTTPD, Nginx, EAP, Java, Webserver, .NET, Go
- **Namespace**: Operator deployed in `openshift-cluster-samples-operator`; samples live in `openshift` namespace
- **Version annotation**: Each sample is annotated with the OCP release version; the Operator reverts unauthorized modifications
- **Finalizer**: On deletion of the samples resource, the Operator cleans up managed image streams, templates, config resources, and cluster status resources — then recreates with defaults
- **Auto-bootstrap as Removed** occurs when:
  - Registry unreachable after 3 minutes on fresh install
  - IPv6 network detected (registry doesn't support IPv6)
  - Image controller config prevents image stream creation
- **IPv6 + global proxy**: IPv6 check supersedes all others → always bootstraps as `Removed`
- **Import retry**: Failed image stream tag imports are retried every ~15 minutes until success or the stream is skipped/Removed
- **Failing-import alerts** start 2 hours after installation when state is `Managed`
- **`imagestreamtag-to-image` config map**: Created in `openshift-cluster-samples-operator` namespace during install; maps `<imagestream>_<tag>` → image reference (useful for mirroring)
- **Jenkins images** are part of the install payload and tagged into image streams directly (not pulled by the Operator)

## Commands and Syntax

**Edit Cluster Samples Operator configuration:**
```shell
oc edit configs.samples.operator.openshift.io/cluster
```

**Config object structure:**
```yaml
apiVersion: samples.operator.openshift.io/v1
kind: Config
metadata:
  name: cluster
spec:
  architectures:
  - x86_64
  managementState: Removed   # or Managed / Unmanaged
  samplesRegistry: <registry>  # defaults to registry.redhat.io
  skippedImagestreams: ["httpd","perl"]
  skippedTemplates: []
```

**Remove deprecated image stream tags:**
```shell
oc tag -d <image_stream_name:tag>
```

**Override during install (place in `openshift/` manifest directory):**
```yaml
apiVersion: samples.operator.openshift.io/v1
kind: Config
metadata:
  name: cluster
spec:
  architectures:
  - x86_64
  managementState: Removed
```

## Relationships
- **Image Streams & Templates**: The Operator is the lifecycle manager for sample image streams and templates in the `openshift` namespace
- **Image Pull Secrets**: Registry credentials (Docker `config.json` format) must exist in the `openshift` namespace for `registry.redhat.io` access
- **Image Controller Configuration**: Image controller parameters can block image stream creation, causing the Operator to bootstrap as `Removed`
- **Disconnected/Restricted Networks**: Works with `oc mirror` and alternate registries; the `imagestreamtag-to-image` config map guides mirroring decisions
- **Installation Process**: Operator config can be overridden during `openshift-install create manifest` by placing YAML in the `openshift/` directory
- **Global Proxy**: Proxy configuration interacts with bootstrap logic but does not override IPv6 detection

## Exam-Relevant Points
- Default management state is **Managed**; default registry is **registry.redhat.io**
- The Operator bootstraps as **Removed** on IPv6 networks, disconnected installs, or unreachable registry (3-minute timeout)
- To change architectures, you must set state to `Removed` first, then change architecture and set back to `Managed` — cannot change while `Managed`
- The Operator **reverts modifications** to managed samples if the version annotation is changed or deleted
- `skippedImagestreams` and `skippedTemplates` let admins exclude specific content without disabling the Operator
- The `imagestreamtag-to-image` config map in `openshift-cluster-samples-operator` namespace is the key resource for mirroring guidance
- Import failure alerts begin **2 hours** after install in `Managed` state; no alerts when `Removed`
- Failed imports retry every **~15 minutes**
- The Cluster Samples Operator is **deprecated** in OCP 4.17 — only S2I builders continue to be maintained
- Config resource API: `configs.samples.operator.openshift.io`, kind `Config`, name `cluster`

