---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/jenkins/images-other-jenkins-agent
source: sources/en-documentation-openshift_container_platform-417-html-jenkins-images-other-jenk.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:56

## Overview
This page covers the Jenkins agent functionality in OpenShift Container Platform 4.17. It describes the base agent image, its contents, how to configure agent containers via environment variables, memory management considerations, Gradle build tuning, and pod retention policies for Jenkins agent pods.

## Key Concepts
- **Base agent image** includes headless Java, Jenkins JNLP client, `git`, `tar`, `zip`, `nss`, and the `oc` CLI tool
- The JNLP agent is the container entry point — it handles the start/stop contract with Jenkins
- The **java-builder** pod template is a sample using two containers: `jnlp` (base agent) and `java` (Maven/Java binaries)
- Agent image version must match the OCP release version to avoid unexpected behavior from `oc` client incompatibility
- By default, the JNLP agent JVM uses **50%** of container memory for heap; other processes share the remaining 50%
- Each additional JVM in the agent container defaults to **25%** of container memory for heap
- Agent pods are **deleted by default** after build completion

## Commands and Syntax

**Pulling agent images:**
```bash
docker pull registry.redhat.io/ocp-tools-4/jenkins-rhel8:<image_tag>
docker pull registry.redhat.io/ocp-tools-4/jenkins-agent-base-rhel8:<image_tag>
```

**Key environment variables:**
| Variable | Purpose | Default |
|----------|---------|---------|
| `JAVA_MAX_HEAP_PARAM` | Override max heap (e.g., `-Xmx512m`) | — |
| `CONTAINER_HEAP_PERCENT` | Max heap as % of container memory | `0.5` (50%) |
| `JENKINS_MAX_HEAP_UPPER_BOUND_MB` | Cap on dynamic max heap (MiB) | No cap |
| `JAVA_INITIAL_HEAP_PARAM` | Override initial heap (e.g., `-Xms32m`) | — |
| `CONTAINER_INITIAL_PERCENT` | Initial heap as % of max heap | JVM default |
| `CONTAINER_CORE_LIMIT` | Integer cores for JVM thread sizing | — |
| `JENKINS_JAVA_OVERRIDES` | Additional JVM options (appended last) | — |
| `USE_JAVA_VERSION` | Java version to use (`java-11` or `java-1.8.0`) | `java-11` |

**Pod retention in Jenkinsfile:**
```groovy
podTemplate(label: "mypod",
  cloud: "openshift",
  inheritFrom: "maven",
  podRetention: onFailure(),
  containers: [ ... ]) {
  node("mypod") { ... }
}
```
Allowed values: `never()`, `onFailure()`, `always()`, `default()`.

**Gradle build tuning for memory-constrained agents:**
- `gradle.properties`: `org.gradle.daemon=false`, do NOT set `org.gradle.parallel=true`
- `build.gradle`: `java { options.fork = false }`, `test { maxParallelForks = 1 }`
- Use `GRADLE_OPTS`, `JAVA_OPTS`, or `JAVA_TOOL_OPTIONS` to override Gradle JVM memory

## Relationships
- **Jenkins (Chapter 1)** — the agent connects to and is managed by the Jenkins server on OCP
- **Kubernetes plugin** — manages pod templates and pod retention for agent pods
- **ImageStreams** — the `java` container in the sample pod template uses an OCP Sample ImageStream
- **Resource quotas** — retained pods continue consuming resources and count against quotas
- **Container memory limits** — JVM heap sizing is dynamically calculated from the container's memory limit, linking to OCP resource management

## Exam-Relevant Points
- The agent base image includes the `oc` client — version must match the OCP release
- Default JNLP agent heap is **50% of container memory limit** (`CONTAINER_HEAP_PERCENT=0.5`)
- `JAVA_MAX_HEAP_PARAM` takes precedence over dynamic calculation when set
- Default Java version in the agent is `java-11` (configurable via `USE_JAVA_VERSION`)
- Agent pods are **deleted by default** after build completes; pod retention options are `Always`, `Default`, `Never`, `On Failure`
- Kept pods **continue to run and count against resource quotas** (warning)
- The `java-builder` pod template uses **two containers**: `jnlp` and `java`
- Gradle builds spawn a **third JVM** for tests, requiring careful memory tuning
- Agent images are available from `registry.redhat.io/ocp-tools-4/jenkins-agent-base-rhel8`

