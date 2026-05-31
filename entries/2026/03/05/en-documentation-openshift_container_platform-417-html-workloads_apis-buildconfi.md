---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/buildconfig-build-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-buildconfi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:28

## Overview

The BuildConfig resource (`build.openshift.io/v1`) defines how new container images are built in OpenShift. It supports three build strategies—Docker (Dockerfile-based), Source-to-Image (S2I), and Custom—and can be triggered automatically via webhooks, base image changes, or manually. Each build is numbered and linked back to its parent BuildConfig. The API is Compatibility Level 1 (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **Three build strategies**: Docker (Dockerfile), Source-to-Image (S2I with prepared base image), Custom (arbitrary container image as base)
- **JenkinsPipeline strategy is deprecated** — use OpenShift Pipelines instead
- **Build output** pushes to a container image registry; output target kind must be `ImageStreamTag` or `DockerImage`
- **BuildConfigs without output** can be used for testing/verification builds
- **Multiple builds can trigger simultaneously** from a single BuildConfig
- **`spec.strategy`** is the only required field in `.spec`
- **RunPolicy** controls build scheduling: defaults to `Serial` if not specified
- **Build history limits**: `failedBuildsHistoryLimit` and `successfulBuildsHistoryLimit` default to retaining the 5 most recent; removing the field retains all
- **`mountTrustedCA`**: binds cluster proxy CA trust into the build; changes to `/etc/pki/ca-trust` inside the build are NOT persisted in the output image
- **`completionDeadlineSeconds`**: optional timeout counted from when the build pod is scheduled
- **`serviceAccount`**: specifies which SA runs the build pod; the pod can use secrets referenced by that SA
- **Source types**: Git, Binary, Dockerfile, Images (for multi-stage or content extraction)
- **Build secrets and configMaps** are copied (not mounted) into the build context and are available only at build time; for S2I, injected secrets are truncated to zero length after the assemble script finishes
- **`sourceSecret`**: used for authenticating to private git repos (supports `ssh-privatekey`)
- **Image sources** (`spec.source.images[]`): extract content from images into the build context or replace image references in multi-stage Dockerfile builds via the `as` field
- **`contextDir`**: allows building from a subdirectory of the source repo
- **Post-commit hooks** run in a temporary container using the build output image, after the last image layer is committed but before pushing to the registry; a non-zero exit code fails the build

## Commands and Syntax

**Post-commit hook — 5 configuration forms** (all equivalent to `rake test --verbose`):

```json
// 1. Shell script
"postCommit": { "script": "rake test --verbose" }

// 2. Command as entrypoint (overrides image entrypoint)
"postCommit": { "command": ["rake", "test", "--verbose"] }

// 3. Arguments to default entrypoint
"postCommit": { "args": ["rake", "test", "--verbose"] }

// 4. Shell script with positional arguments
"postCommit": { "script": "rake test $1", "args": ["--verbose"] }

// 5. Command with appended arguments
"postCommit": { "command": ["rake", "test"], "args": ["--verbose"] }
```

- **Cannot specify both `script` and `command` simultaneously**
- The `-ic` flag on `/bin/sh` is used to support SCL-enabled RHEL/CentOS images

**Git source with proxy:**
```yaml
spec:
  source:
    git:
      uri: "https://github.com/example/repo.git"
      ref: "main"
      httpProxy: "http://proxy:8080"
      httpsProxy: "https://proxy:8443"
      noProxy: "internal.example.com"
```

**Binary build source:**
```yaml
spec:
  source:
    binary:
      asFile: "webapp.war"  # treated as single file; empty = extract as archive
```

## Relationships

- **ImageStreams / ImageStreamTags**: Build output is typically pushed to an ImageStreamTag; image change triggers watch ImageStreamTags
- **Secrets**: Referenced for push authentication (`pushSecret`), source cloning (`sourceSecret`), and build-time injection (`secrets[]`)
- **ConfigMaps**: Injected into the build context at build time
- **ServiceAccounts**: Control build pod permissions and secret access
- **Builds**: Each Build object is created by and references a parent BuildConfig
- **Triggers (webhooks, image change, config change)**: Drive automatic build creation
- **OpenShift Pipelines (Tekton)**: Replaces deprecated JenkinsPipeline strategy
- **Cluster proxy configuration**: Trusted CAs are mounted when `mountTrustedCA: true`
- **NodeSelector**: Can target builds to specific nodes; overrides cluster-level defaults

## Exam-Relevant Points

- **Three build strategies**: Docker, S2I, Custom — know when to use each
- **JenkinsPipeline is deprecated**; the replacement is OpenShift Pipelines (Tekton)
- **Default RunPolicy is `Serial`** — builds execute one at a time unless changed
- **Default history limits**: 5 most recent for both successful and failed builds
- **Post-commit hook failure fails the entire build** — it runs after image commit but before push
- **`script` and `command` cannot be used together** in post-commit hooks
- **Build secrets are copied, not mounted**, and are truncated to zero length after S2I assemble
- **`mountTrustedCA`** does not persist CA changes in the output image
- **`contextDir`** allows building from a repo subdirectory
- **`sourceSecret`** supports `ssh-privatekey` for private repo access
- **Output `to` kind** must be either `ImageStreamTag` or `DockerImage`
- **`forcePull`** on strategies controls whether images are always pulled or used from local cache
- **`completionDeadlineSeconds`** is counted from pod scheduling, not creation

