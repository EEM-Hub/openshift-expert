---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/deploymentrequest-apps-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-deployment.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:30

## Overview
The DeploymentRequest resource (`apps.openshift.io/v1`) is used to programmatically trigger a new deployment from a DeploymentConfig in OpenShift. It is a stable (Compatibility Level 1) API object that allows clients to request, force, or control deployment rollouts.

## Key Concepts
- **DeploymentRequest** is not a standalone resource — it is a request object sent to a DeploymentConfig's `instantiate` subresource to trigger a new deployment
- Compatibility Level 1: stable within a major release for at least 12 months or 3 minor releases
- Required fields: `name`, `latest`, `force`
- The `force` field attempts to force a new deployment; returns an **Invalid error** if the DeploymentConfig is paused
- The `latest` field updates the DeploymentConfig with the latest state from all triggers before deploying
- `excludeTriggers` lets clients skip specific triggers during instantiation, overriding the triggers that `latest` would otherwise process

## Commands and Syntax
**API Endpoint:**
```
POST /apis/apps.openshift.io/v1/namespaces/{namespace}/deploymentconfigs/{name}/instantiate
```

**Request body (DeploymentRequest object):**
```yaml
apiVersion: apps.openshift.io/v1
kind: DeploymentRequest
name: <deploymentconfig-name>
latest: true
force: false
excludeTriggers: []
```

**Query parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`)

**Response codes:** 200 (OK), 201 (Created), 202 (Accepted), 401 (Unauthorized)

## Relationships
- **DeploymentConfig** — DeploymentRequest is a subresource of DeploymentConfig; it triggers the instantiation of a new deployment from that config
- **Triggers** — DeploymentConfigs have triggers (e.g., image change, config change); DeploymentRequest interacts with these via `latest` and `excludeTriggers`
- This is an **OpenShift-specific** API (`apps.openshift.io`), not part of upstream Kubernetes; the Kubernetes equivalent workflow uses Deployments with rolling updates

## Exam-Relevant Points
- DeploymentRequest is OpenShift-specific (`apps.openshift.io/v1`), distinct from Kubernetes Deployments
- You **cannot force a deployment on a paused DeploymentConfig** — it returns an Invalid error
- The three required fields are `name`, `latest`, and `force`
- The `instantiate` subresource endpoint is the mechanism to programmatically trigger deployments
- `excludeTriggers` provides fine-grained control over which triggers fire during instantiation

