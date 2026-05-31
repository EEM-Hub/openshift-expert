---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/cli-tools-overview
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-cli-tools-overv.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:39

## Overview
OpenShift Container Platform provides a suite of command-line interface (CLI) tools that enable users to manage clusters, build and deploy applications, manage deployment processes, develop Operators, and maintain Operator catalogs—all from the terminal.

## Key Concepts
- OCP offers **five primary CLI tools**, each serving a distinct purpose
- CLI tools complement the web console by enabling scripted, terminal-based workflows
- **`oc`** (OpenShift CLI) — the most commonly used tool; supports both admin and developer operations, allows working directly with project source code via command scripts
- **`kn`** (Knative CLI) — interacts with OpenShift Serverless components (Knative Serving and Eventing)
- **`tkn`** (Pipelines CLI) — interacts with OpenShift Pipelines (CI/CD based on Tekton)
- **`opm`** — creates and maintains Operator catalogs
- **Operator SDK** — part of the Operator Framework; used to build, test, and deploy Operators

## Commands and Syntax
No specific command syntax on this overview page. The tools themselves are:

| Tool | Binary | Primary Users |
|------|--------|--------------|
| OpenShift CLI | `oc` | Admins & developers |
| Knative CLI | `kn` | Serverless developers |
| Pipelines CLI | `tkn` | CI/CD / pipeline users |
| OPM CLI | `opm` | Operator devs & admins |
| Operator SDK | `operator-sdk` | Operator developers |

## Relationships
- **`oc`** is the general-purpose CLI; all other tools are specialized
- **`tkn`** relates to OpenShift Pipelines, which is built on **Tekton**
- **`kn`** relates to **OpenShift Serverless** (Knative)
- **`opm`** and **Operator SDK** both relate to the **Operator Framework** and Operator lifecycle
- CLI tools are an alternative interface to the **web console**, with the advantage of scriptability

## Exam-Relevant Points
- Know which CLI tool maps to which function: `oc` = general, `kn` = serverless, `tkn` = pipelines, `opm` = operator catalogs, Operator SDK = operator development
- `oc` is the primary CLI tool and is used by both administrators and developers
- OpenShift Pipelines is based on **Tekton** (not Jenkins)
- `opm` is specifically for Operator **catalog** management, distinct from the Operator SDK which is for **building/testing/deploying** Operators
- The Operator SDK is a component of the **Operator Framework**

