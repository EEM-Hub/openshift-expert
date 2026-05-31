---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/buildrequest-build-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-buildreque.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:29



## Overview

The BuildRequest resource (`build.openshift.io/v1`) is used to pass parameters to the OpenShift build generator. It serves as the input object when cloning an existing Build or instantiating a new Build from a BuildConfig. It carries source revision information, environment variables, strategy options, and trigger metadata.

## Key Concepts

- **BuildRequest** is not a persistent resource — it is a transient request object used to trigger builds
- Compatibility level 1: stable within a major release for at least 12 months or 3 minor releases
- The `binary` field describes a binary file input for Docker and Source build strategies; if `asFile` is set, the binary is treated as a single file rather than an archive
- `dockerStrategyOptions` allows passing build args and overriding the `noCache` setting at request time
- `sourceStrategyOptions` allows overriding the `incremental` build option at request time
- `lastVersion` provides optimistic concurrency — if the BuildConfig's version doesn't match, the build won't be generated
- `triggeredBy` records which triggers (webhooks, image changes, manual) initiated the build
- Supported webhook trigger types: GitHub, GitLab, Bitbucket, and Generic
- `revision` captures source commit information (hash, message, author, committer) — `type` is required and can be `Source`, `Dockerfile`, `Binary`, or `Images`

## Commands and Syntax

**API Endpoints:**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/apis/build.openshift.io/v1/namespaces/{namespace}/builds/{name}/clone` | POST | Clone an existing Build |
| `/apis/build.openshift.io/v1/namespaces/{namespace}/buildconfigs/{name}/instantiate` | POST | Instantiate a new Build from a BuildConfig |

- Clone endpoint returns a `BuildRequest`; instantiate endpoint returns a `Build`
- Both support `dryRun=All` and `fieldValidation` (Ignore/Warn/Strict) query parameters

**CLI equivalent:**
```bash
oc start-build <buildconfig-name>          # instantiate
oc start-build --from-build=<build-name>   # clone
```

## Relationships

- **BuildConfig**: BuildRequest instantiates builds from BuildConfigs; `lastVersion` ties the request to a specific BuildConfig version
- **Build**: The clone endpoint creates a new Build from an existing one
- **ImageStreamTag**: The `from` field references the ImageStreamTag that triggered the build
- **Webhooks**: The `triggeredBy` array links to external SCM webhook events (GitHub, GitLab, Bitbucket, Generic)
- **Build Strategies**: `dockerStrategyOptions` and `sourceStrategyOptions` override strategy-level settings defined in the BuildConfig

## Exam-Relevant Points

- BuildRequest is the mechanism behind `oc start-build` — it passes parameters to the build generator
- The `lastVersion` field prevents builds from being generated against a stale BuildConfig (optimistic locking)
- Binary builds use the `binary.asFile` field to specify whether the input is a single file or an archive to extract
- Four webhook types are supported: GitHub, GitLab, Bitbucket, and Generic — each carries a `secret` and optional `revision`
- The clone endpoint (`builds/{name}/clone`) creates a copy of an existing build; the instantiate endpoint (`buildconfigs/{name}/instantiate`) creates a new build from config
- `dockerStrategyOptions.buildArgs` passes Docker `ARG` values at build request time
- `sourceStrategyOptions.incremental` overrides the incremental build setting per-request
- The `env` field injects additional environment variables into the builder container at request time

