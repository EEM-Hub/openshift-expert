---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/jenkins/migrating-from-jenkins-to-openshift-pipelines_images-other-jenkins-agent
source: sources/en-documentation-openshift_container_platform-417-html-jenkins-migrating-from-je.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:57



## Overview
This page covers migrating CI/CD workflows from Jenkins to OpenShift Pipelines (Tekton). It provides a terminology mapping between Jenkins and OpenShift Pipelines concepts, side-by-side pipeline examples, guidance on replacing Jenkins plugins with Tekton Hub tasks, and comparisons of execution models and common use cases like Maven builds.

## Key Concepts
- **OpenShift Pipelines** is a cloud-native CI/CD experience based on the **Tekton** project, replacing Jenkins
- Jenkins uses **Groovy** syntax; OpenShift Pipelines uses **YAML** syntax
- **Concept mapping**: Jenkins Pipeline → Pipeline + PipelineRun; Jenkins Stage → Task; Jenkins Step → a step within a Task
- **Workspace** in OpenShift Pipelines serves as storage for inputs/outputs/artifacts, shared data among tasks, and mount points for secrets/configmaps — Jenkins has no direct equivalent (the control node loosely serves this role)
- **PipelineRun** is the execution of a pipeline; **TaskRun** is the execution of a task — both accept inputs (parameters, workspaces) and produce outputs/artifacts
- OpenShift Pipelines is **serverless and distributed** with no central controller dependency, unlike Jenkins which has a central controller node
- OpenShift Pipelines is **container-first**: every step runs as a container in a pod
- **Tekton Hub** replaces Jenkins plugins as the extensibility mechanism — a catalog of reusable community tasks
- Jenkins shared libraries have no direct equivalent; use Tekton Hub tasks combined with custom tasks/scripts instead
- Authorization: Jenkins uses the Role-based Authorization Strategy **plugin**; OpenShift Pipelines uses OpenShift's built-in **RBAC**

## Commands and Syntax
**Task definition** (each stage becomes a separate Task):
```yaml
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: myproject-build
spec:
  workspaces:
  - name: source
  steps:
  - image: my-ci-image
    command: ["make"]
    workingDir: $(workspaces.source.path)
```

**Pipeline definition** (combines tasks sequentially):
```yaml
apiVersion: tekton.dev/v1beta1
kind: Pipeline
metadata:
  name: myproject-pipeline
spec:
  workspaces:
  - name: shared-dir
  tasks:
  - name: build
    taskRef:
      name: myproject-build
    workspaces:
    - name: source
      workspace: shared-dir
  - name: test
    taskRef:
      name: myproject-test
    workspaces:
    - name: source
      workspace: shared-dir
```

**Using Tekton Hub tasks** (e.g., `git-clone`):
```yaml
tasks:
- name: fetch-from-git
  taskRef:
    name: git-clone
  params:
  - name: url
    value: $(params.repo_url)
  - name: revision
    value: $(params.revision)
  workspaces:
  - name: output
    workspace: source
```

**Custom scripts in steps** (bash or python inline):
```yaml
steps:
- image: python
  script: |
    #!/usr/bin/env python3
    print("hello from python!")
```

**Task ordering** uses `runAfter` to create sequential execution:
```yaml
- name: mvn-tests
  taskRef:
    name: maven
  runAfter:
    - mvn-build
```

## Relationships
- **OpenShift Pipelines / Tekton**: The underlying technology; pipelines are Tekton CRDs
- **Tekton Hub**: Replacement for Jenkins plugin ecosystem — provides reusable tasks
- **OpenShift RBAC**: Replaces Jenkins Role-based Authorization Strategy plugin
- **Workspaces → PVCs/Secrets/ConfigMaps**: Workspaces map to Kubernetes storage primitives
- **`openshift-client` task**: Used to run `oc` commands within pipelines (e.g., `oc new-project`, `oc start-build`)
- Related docs: Understanding OpenShift Pipelines, RBAC documentation

## Exam-Relevant Points
- Know the terminology mapping: Pipeline↔Pipeline+PipelineRun, Stage↔Task, Step↔Step-in-a-Task
- OpenShift Pipelines is **serverless** — no central controller node like Jenkins
- Every step in OpenShift Pipelines runs as a **container in a pod**
- Workspaces serve triple duty: storage, shared data, and mount points for secrets/configmaps
- Extensibility comes from **Tekton Hub** tasks, not plugins
- Authorization uses OpenShift's native **RBAC**, not a plugin
- `runAfter` controls task execution order in a pipeline
- `$(workspaces.source.path)` is the variable syntax for referencing workspace paths
- `$(params.param-name)` is the variable syntax for referencing pipeline parameters
- Jenkins shared libraries have **no direct equivalent** — use Tekton Hub tasks + custom tasks instead
- API version for Tekton resources: `tekton.dev/v1beta1`

