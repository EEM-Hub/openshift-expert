---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/buildlog-build-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-buildlog-b.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:29

## Overview
The BuildLog resource (`build.openshift.io/v1`) is the API object associated with the build log redirector in OpenShift. Despite being described as "unused" in the API specification, it provides the REST endpoint for retrieving build logs. It is a Compatibility Level 1 resource, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **BuildLog** is a Kubernetes-style API resource of type `object` in the `build.openshift.io/v1` API group
- Described as the "(unused) resource associated with the build log redirector" — the resource definition exists primarily to support the log retrieval endpoint rather than as a standalone stored object
- **Compatibility Level 1**: guaranteed stable within a major release (minimum 12 months or 3 minor releases)
- The resource has only standard Kubernetes fields (`apiVersion`, `kind`) — no custom spec fields

## Commands and Syntax
**API Endpoint:**
```
GET /apis/build.openshift.io/v1/namespaces/{namespace}/builds/{name}/log
```

**Parameters:**
- `name` (string): name of the BuildLog (corresponds to the Build name)
- `namespace` (path): the namespace of the Build

**Responses:**
- `200 OK` — returns a `BuildLog` object (the log content)
- `401 Unauthorized` — empty response

**CLI equivalent:**
```bash
oc logs build/<build-name> -n <namespace>
```

## Relationships
- **Build** (`build.openshift.io/v1`): BuildLog is a sub-resource of Build — the log endpoint is nested under a specific Build's path
- **BuildConfig**: Builds are created from BuildConfigs; logs are accessed per-Build instance
- **Pods**: Build logs ultimately come from the Pod running the build; the BuildLog endpoint acts as a redirector to the underlying pod logs

## Exam-Relevant Points
- The API path for retrieving build logs is `/apis/build.openshift.io/v1/namespaces/{namespace}/builds/{name}/log`
- BuildLog is a **sub-resource** of Build, not an independently created resource
- Use `oc logs build/<name>` to retrieve build logs from the CLI
- Compatibility Level 1 guarantees stability within a major release

