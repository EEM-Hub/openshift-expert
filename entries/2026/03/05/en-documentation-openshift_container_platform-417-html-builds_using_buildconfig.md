---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/builds_using_buildconfig
source: sources/en-documentation-openshift_container_platform-417-html-builds_using_buildconfig.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:37

## Overview
The "Builds using BuildConfig" section covers OpenShift Container Platform's build system, which uses BuildConfig objects to define the build process for transforming source code or Dockerfiles into runnable container images. This is the legacy (non-Shipwright) build subsystem available in OCP 4.17.

## Key Concepts
- **Build**: A process that transforms source inputs into a resulting object (typically a container image)
- **BuildConfig**: An OpenShift API object (`build.openshift.io/v1`) that defines the entire build process — source, strategy, output, triggers
- **Build Strategies**:
  - **Source-to-Image (S2I)**: Injects application source into a builder image to produce a runnable image
  - **Docker**: Uses a Dockerfile in the source repo to build an image
  - **Custom**: Runs a user-defined builder image that controls the entire build process
  - **Pipeline** (deprecated): Defined Jenkins pipeline builds (replaced by OpenShift Pipelines/Tekton)
- **Build Inputs**: Git source, Dockerfile, binary, image source, input secrets, and config maps
- **Build Triggers**: Webhook (GitHub, GitLab, Bitbucket, generic), image change, configuration change
- **Build Output**: Typically pushed to an ImageStreamTag or external Docker registry
- **BuildConfig is namespace-scoped** and creates Build objects for each invocation

## Commands and Syntax
```bash
# Start a build from a BuildConfig
oc start-build <buildconfig-name>

# Start a build with binary input
oc start-build <buildconfig-name> --from-dir=.

# View build logs
oc logs build/<build-name>
oc logs -f bc/<buildconfig-name>

# List builds and buildconfigs
oc get builds
oc get bc

# Create a new app with S2I build
oc new-app <builder-image>~<git-repo-url>

# Cancel a running build
oc cancel-build <build-name>
```

```yaml
apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  name: example-build
spec:
  source:
    type: Git
    git:
      uri: "https://github.com/example/repo.git"
  strategy:
    type: Source
    sourceStrategy:
      from:
        kind: ImageStreamTag
        name: "python:3.9-ubi8"
  output:
    to:
      kind: ImageStreamTag
      name: "my-app:latest"
  triggers:
    - type: ConfigChange
    - type: ImageChange
```

## Relationships
- **ImageStreams**: BuildConfig output typically targets an ImageStreamTag; image change triggers watch ImageStreamTags
- **Deployments/DeploymentConfigs**: Builds feed images that trigger deployments
- **OpenShift Pipelines (Tekton)**: The modern alternative to Pipeline-strategy builds
- **Secrets**: Used for source clone secrets (Git auth) and push/pull secrets for registries
- **ServiceAccounts**: The `builder` service account runs builds and needs appropriate permissions
- **SecurityContextConstraints**: Builds may require privileged SCCs (especially Docker strategy)

## Exam-Relevant Points
- Know the **four build strategies** (S2I, Docker, Custom, Pipeline) and when to use each
- S2I is the **recommended default** strategy — it produces consistent images without requiring a Dockerfile
- **Docker strategy builds require elevated privileges** and may be restricted in multi-tenant clusters
- BuildConfig triggers: **ConfigChange** (rebuild on BC edit), **ImageChange** (rebuild when base image updates), **Webhook** (rebuild on git push)
- `oc new-app` with `~` syntax creates an S2I BuildConfig automatically (e.g., `python:3.9~https://github.com/...`)
- Build output defaults to the **internal registry**; can push to external registries with a push secret
- The `oc start-build --from-dir` command uploads local content as **binary input**
- Builds run as pods in the namespace — they consume cluster resources and are subject to quotas

