---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/build-build-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-build-buil.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:28

## Overview

This page documents the **Build API resource** (`build.openshift.io/v1`), which is the Kubernetes custom resource that encapsulates everything needed to produce a new deployable container image in OpenShift. It covers the full API specification including build inputs (source, strategy, output), build status tracking, and the relationship between a Build object and the Pod that executes it. This is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- A **Build** object represents a single execution of a build process — it contains inputs, strategy, and status
- **Build strategies** supported: `dockerStrategy`, `sourceStrategy`, `customStrategy`, and `jenkinsPipelineStrategy` (deprecated — use OpenShift Pipelines instead)
- **Build sources** can be: Git repos, binary uploads, Dockerfiles (inline), images, or combinations thereof
- **Build output** specifies where the resulting image is pushed — must be `ImageStreamTag` or `DockerImage` kind
- **PostCommit hooks** run in a temporary container using the build output image *after* the last layer is committed but *before* the image is pushed to a registry; failure marks the build as failed
- **Five forms of postCommit hooks**: shell script, command as entrypoint, args to default entrypoint, shell script with args, command with args — cannot specify both `script` and `command` simultaneously
- **mountTrustedCA** binds the cluster's trusted CAs into the build, enabling builds to trust custom PKI (e.g., private registries, HTTPS proxies); changes to `/etc/pki/ca-trust` inside the build are NOT persisted in the output image
- **completionDeadlineSeconds** sets a timeout (from pod scheduling) after which the system terminates the build
- **serviceAccount** controls which ServiceAccount the build pod runs as, determining which secrets are available
- **nodeSelector** controls build pod scheduling; empty map overrides cluster defaults; nil inherits cluster defaults
- Build sources can include **secrets and configMaps** that are copied (not mounted) into the build context and are available only at build time; for Source strategy, injected secrets are truncated to zero length after the assemble script completes
- **Image sources** can extract content from other images into the build context or substitute image references in multi-stage builds via the `as` field
- **sourceSecret** provides authentication for cloning private Git repos (supports `ssh-privatekey`)
- **Binary build source** can be treated as a single file (`asFile`) or as an archive (zip/tar/tar.gz) that gets extracted

## Commands and Syntax

**Build output with push secret and image labels:**
```yaml
spec:
  output:
    to:
      kind: ImageStreamTag  # or DockerImage
      name: "myapp:latest"
    pushSecret:
      name: my-push-secret
    imageLabels:
      - name: vendor
        value: "MyCompany"
```

**PostCommit hook (shell script form):**
```json
"postCommit": {
  "script": "rake test --verbose"
}
```

**PostCommit hook (command with args):**
```json
"postCommit": {
  "command": ["rake", "test"],
  "args": ["--verbose"]
}
```

**Git source with proxy settings:**
```yaml
spec:
  source:
    type: Git
    git:
      uri: "https://github.com/example/app.git"
      ref: "main"
      httpProxy: "http://proxy:8080"
      httpsProxy: "https://proxy:8443"
      noProxy: "internal.example.com"
    contextDir: "subdir/"
    sourceSecret:
      name: my-git-secret
```

**Build source with secrets and configMaps:**
```yaml
spec:
  source:
    secrets:
      - secret:
          name: my-secret
        destinationDir: "secrets/"
    configMaps:
      - configMap:
          name: my-config
        destinationDir: "config/"
```

**Image source for multi-stage builds:**
```yaml
spec:
  source:
    images:
      - from:
          kind: ImageStreamTag
          name: "builder:latest"
        as:
          - "nginx:latest"
        paths:
          - sourcePath: "/opt/app/output/."
            destinationDir: "artifacts/"
```

## Relationships

- **Build ↔ BuildConfig**: A Build is typically created by a BuildConfig (not covered here but referenced via `triggeredBy`)
- **Build ↔ Pod**: Each Build creates a Pod to execute; the Build tracks the pod reference
- **Build ↔ ImageStream**: Output images are commonly pushed to ImageStreamTags
- **Build ↔ Secrets/ConfigMaps**: Used for source auth, push auth, and build-time injection
- **Build ↔ ServiceAccount**: Controls RBAC and secret access for the build pod
- **Build strategies → Pipelines**: JenkinsPipelineStrategy is deprecated in favor of OpenShift Pipelines (Tekton)
- **mountTrustedCA ↔ Cluster Proxy Config**: Trusts CAs defined in the cluster-wide proxy configuration

## Exam-Relevant Points

- **Strategy is the only required field** in `spec` — you must specify how to build
- `jenkinsPipelineStrategy` is **deprecated** — OpenShift Pipelines (Tekton) is the replacement
- Output `to` kind must be **ImageStreamTag** or **DockerImage** — no other kinds are valid
- PostCommit hooks: **cannot use `script` and `command` together** — this is invalid
- PostCommit uses `-ic` flags with `/bin/sh` — the `-i` flag is needed for RHEL/CentOS images using Software Collections (SCL)
- Build-injected **secrets are truncated to zero length** after the Source strategy assemble script runs (security measure)
- **mountTrustedCA changes to `/etc/pki/ca-trust` are not persisted** in the output image
- **nodeSelector**: nil = use cluster defaults; empty map `{}` = ignore cluster defaults; map with values = use those values and ignore defaults
- Binary source `asFile` places the file at the root path (e.g., `/webapp.war`); without it, the binary is extracted as an archive
- Image source `sourcePath` ending in `/.` copies directory contents without creating the directory at the destination
- Git source `uri` is **required** when using Git source type

