---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/image-configuration
source: sources/en-documentation-openshift_container_platform-417-html-images-image-configuratio.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:37



## Overview
This page covers the `image.config.openshift.io/cluster` custom resource, which controls cluster-wide image registry configuration in OpenShift Container Platform 4.17. It explains how to allow, block, and configure insecure registries, add trusted CAs, configure image short names, and how the Machine Config Operator (MCO) applies these changes to cluster nodes.

## Key Concepts

- **`image.config.openshift.io/cluster`** is the single cluster-scoped CR (named `cluster`) that governs image registry behavior across all nodes
- **`registrySources`** contains four mutually-relevant sub-fields:
  - `allowedRegistries` — whitelist; all unlisted registries are **blocked**
  - `blockedRegistries` — blacklist; all unlisted registries are **allowed**
  - `insecureRegistries` — registries without valid TLS or using HTTP only
  - `containerRuntimeSearchRegistries` — registries for image short names (pod specs only, not builds/image streams)
- **You cannot set both `allowedRegistries` and `blockedRegistries`** — must choose one
- **`allowedRegistriesForImport`** — limits which registries normal users can import from (does not affect users with ImageStreamMappings permissions)
- **`additionalTrustedCA`** — references a ConfigMap in `openshift-config` namespace; keys are registry hostnames, values are PEM certs
- **`externalRegistryHostnames`** — first value populates `publicDockerImageRepository` in image streams
- Wildcard subdomain matching uses `*.example.com` syntax
- You can specify individual repositories within a registry (e.g., `reg1.io/myrepo/myapp:latest`)

## Commands and Syntax

**Edit the image config CR:**
```bash
oc edit image.config.openshift.io/cluster
```

**Example CR with allowed registries:**
```yaml
apiVersion: config.openshift.io/v1
kind: Image
metadata:
  name: cluster
spec:
  allowedRegistriesForImport:
    - domainName: quay.io
      insecure: false
  additionalTrustedCA:
    name: myconfigmap
  registrySources:
    allowedRegistries:
    - example.com
    - quay.io
    - registry.redhat.io
    - image-registry.openshift-image-registry.svc:5000
    insecureRegistries:
    - insecure.com
```

**Verify on a node:**
```bash
oc debug node/<node_name>
chroot /host
cat /etc/containers/policy.json | jq '.'       # for allowedRegistries
cat /etc/containers/registries.conf             # for blockedRegistries
```

**Block a payload registry with mirroring (ICSP):**
```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
  name: my-icsp
spec:
  repositoryDigestMirrors:
  - mirrors:
    - internal-mirror.io/openshift-payload
    source: quay.io/openshift-payload
```

## Relationships

- **Machine Config Operator (MCO)** watches this CR and rolls out changes to nodes by cordoning, restarting CRI-O, and uncordoning (no node reboot)
- Allowed registries update `/etc/containers/policy.json` (no drain required)
- `containerRuntimeSearchRegistries` creates files in `/etc/containers/registries.conf.d/` overriding default unqualified search registries
- **ImageContentSourcePolicy (ICSP)** works alongside `blockedRegistries` for disconnected/mirrored environments
- **Image Registry Operator** sets `status.internalRegistryHostname` (default: `image-registry.openshift-image-registry.svc:5000`)
- Builds, image streams, and pod image pulls all consult this configuration

## Exam-Relevant Points

- When using `allowedRegistries`, you **must** explicitly include `registry.redhat.io`, `quay.io`, and the internal registry — otherwise pods will fail
- `blockedRegistries` and `allowedRegistries` are **mutually exclusive** — setting both is invalid
- `containerRuntimeSearchRegistries` works **only with Podman and CRI-O**, and only in **pod specs** (not builds or image streams)
- The MCO does **not restart nodes** for registry changes — it restarts CRI-O only
- Changes to allowed/blocked registries are reflected in `/etc/containers/policy.json` (allowed) or `/etc/containers/registries.conf` (blocked)
- `additionalTrustedCA` ConfigMap must be in the **`openshift-config`** namespace
- The only valid name for the Image CR is **`cluster`**
- Insecure registries must also appear in `allowedRegistries` if that parameter is used
- For disconnected clusters, mirror registries must be added to `allowedRegistries`
- `allowedRegistriesForImport` does **not** affect cluster admins or users with ImageStreamMappings permissions

