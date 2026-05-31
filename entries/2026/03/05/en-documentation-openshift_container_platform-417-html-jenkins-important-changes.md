---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/jenkins/important-changes-to-openshift-jenkins-images
source: sources/en-documentation-openshift_container_platform-417-html-jenkins-important-changes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:56

## Overview
This page documents important changes to OpenShift Jenkins images starting with OpenShift Container Platform 4.11, including the relocation of Jenkins images from the OCP install payload to the `ocp-tools-4` repository, the removal of Maven and NodeJS agent images, new image stream tags for controlling upgrade behavior, and changes to the bundled `oc` CLI versions.

## Key Concepts
- **Jenkins is in maintenance mode** — Red Hat will not introduce major enhancements; only periodic LTS updates and plugin patches
- **Three Red Hat Jenkins plugins are maintenance-only**: Jenkins Client Plugin, Jenkins Login Plugin, Jenkins Sync Plugin
- **Image relocation (4.11)**: Jenkins and Agent Base images moved from OCP install payload to `ocp-tools-4` repository at `registry.redhat.io`, decoupling their lifecycle from OCP releases
- **Maven/NodeJS agent images deprecated (4.10), removed from payload (4.11)** — use the sidecar pattern with Jenkins Kubernetes Plugin instead
- **Cluster Samples Operator** still manages `ImageStream` and `Template` objects for Jenkins
- **Multi-version support**: Each image in `ocp-tools-4` supports multiple OCP versions simultaneously; updates (especially security) are available for all versions at once
- **Jenkins updates are quarterly**, aligned with upstream Jenkins LTS; only the latest LTS version is supported
- **Supported architectures**: `amd64`, `arm64`, `ppc64le`, `s390x` — but EUS releases support only `amd64`
- **Running Jenkins outside of OpenShift is not supported**
- **Starting with 4.12**, Jenkins images ship the latest available `oc` CLI, not the version matching the cluster release

## Commands and Syntax

**Image stream tags for controlling Jenkins upgrade behavior:**

| Tag | Behavior |
|-----|----------|
| `ocp-upgrade-redeploy` | (Default) Auto-redeploys Jenkins on OCP upgrade |
| `user-maintained-upgrade-redeploy` | Manual redeploy required after OCP upgrade |
| `scheduled-upgrade-redeploy` | Periodically checks for image changes and auto-redeploys |

**Patch Jenkins DC to change image stream tag:**
```bash
oc patch dc jenkins -p '{"spec":{"triggers":[{"type":"ImageChange","imageChangeParams":{"automatic":true,"containerNames":["jenkins"],"from":{"kind":"ImageStreamTag","namespace":"<namespace>","name":"jenkins:<image_stream_tag>"}}}]}}'
```

**Manually import deprecated agent images:**
```bash
oc import-image jenkins-agent-nodejs -n openshift
oc import-image jenkins-agent-maven -n openshift
```

**Manually trigger redeploy with user-maintained tag:**
```bash
oc import-image jenkins:user-maintained-upgrade-redeploy -n openshift
```

**Specify `oc` version in Jenkins pipeline DSL:**
```groovy
pipeline {
    agent any
    tools {
        oc 'oc-4.17'
    }
    stages {
        stage('Version') {
            steps {
                sh 'oc version'
            }
        }
    }
}
```

## Relationships
- **Cluster Samples Operator** — manages Jenkins ImageStreams and Templates
- **Jenkins Kubernetes Plugin** — recommended replacement for deprecated Maven/NodeJS agent images (sidecar pattern)
- **Image Streams & Image Stream Tags** — core mechanism for controlling Jenkins image updates
- **DeploymentConfig** — Jenkins deployment is triggered by image change triggers on ImageStreamTags
- **OCP lifecycle policy** — Jenkins images for 4.10 and earlier Maven/NodeJS agents maintained per this policy
- **`ocp-tools-4` repository** — new home for Jenkins images, decoupled from OCP payload

## Exam-Relevant Points
- Jenkins and Agent Base images moved to `ocp-tools-4` at `registry.redhat.io` starting in **OCP 4.11**
- Maven and NodeJS agent images were **deprecated in 4.10** and **removed from payload in 4.11**
- The recommended replacement for Maven/NodeJS agents is the **sidecar pattern** with the Jenkins Kubernetes Plugin
- Three image stream tags control upgrade behavior: `ocp-upgrade-redeploy` (default/automatic), `user-maintained-upgrade-redeploy` (manual), `scheduled-upgrade-redeploy` (periodic)
- The `JENKINS_IMAGE_STREAM_TAG` parameter in `jenkins-ephemeral.json` or `jenkins-persistent.json` controls which tag is used
- Starting with **4.12**, the bundled `oc` CLI may not match the cluster version — pipelines needing a specific version must declare it explicitly in the pipeline DSL
- Red Hat supports **only the latest Jenkins LTS version** — older versions and running Jenkins outside OCP are unsupported
- EUS releases support Jenkins images only on **`amd64`**
- Jenkins images are updated **quarterly** unless a critical fix requires an out-of-cycle release

