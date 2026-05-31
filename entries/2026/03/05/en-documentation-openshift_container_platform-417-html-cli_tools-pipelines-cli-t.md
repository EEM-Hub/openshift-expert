---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/pipelines-cli-tkn
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-pipelines-cli-t.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:42

## Overview
This page is the comprehensive reference for the `tkn` CLI tool used to manage Red Hat OpenShift Pipelines from the terminal. It covers installation across platforms (Linux, Windows, macOS), configuration (tab completion), and the full command reference for managing pipelines, pipeline runs, tasks, task runs, conditions, pipeline resources, ClusterTasks, triggers (EventListeners, TriggerBindings, TriggerTemplates), and hub interactions.

## Key Concepts
- **tkn** is the dedicated CLI for Red Hat OpenShift Pipelines, separate from the `oc` CLI
- The tkn archive includes three executables: `tkn`, `tkn-pac`, and `opc`
- **opc** is a Technology Preview feature — not supported for production use
- **ClusterTask** functionality is deprecated as of OpenShift Pipelines 1.10 and planned for removal
- `tkn pipelinerun delete --all` does **not** delete resources in a running state (since Pipelines 1.6)
- `tkn resource create` is an interactive command that prompts for resource name, type, and values
- The `--keep` flag on delete commands retains the N most recently executed runs
- Tab completion is supported for `bash` and `zsh` shells
- The tkn CLI version for OCP 4.17 is **1.18.0**

## Commands and Syntax

**Basic syntax:** `tkn [command or options] [arguments...]`

### Pipeline Commands
| Command | Example |
|---------|---------|
| `tkn pipeline list` | List all pipelines |
| `tkn pipeline describe <name>` | Describe a pipeline |
| `tkn pipeline start <name>` | Start a pipeline |
| `tkn pipeline delete <name> -n <ns>` | Delete a pipeline |
| `tkn pipeline logs -f <name>` | Stream live pipeline logs |

### PipelineRun Commands
| Command | Example |
|---------|---------|
| `tkn pipelinerun list -n <ns>` | List pipeline runs |
| `tkn pipelinerun describe <name> -n <ns>` | Describe a run |
| `tkn pipelinerun cancel <name> -n <ns>` | Cancel a run |
| `tkn pipelinerun delete <n1> <n2> -n <ns>` | Delete specific runs |
| `tkn pipelinerun delete -n <ns> --keep 5` | Delete all but 5 most recent |
| `tkn pipelinerun logs <name> -a -n <ns>` | Logs with all tasks/steps (`-a`) |

### Task Commands
| Command | Example |
|---------|---------|
| `tkn task list -n <ns>` | List tasks |
| `tkn task describe <name> -n <ns>` | Describe a task |
| `tkn task start <name> -s <SA> -n <ns>` | Start a task (requires ServiceAccount via `-s`) |
| `tkn task delete <n1> <n2> -n <ns>` | Delete tasks |
| `tkn task logs <task> <taskrun> -n <ns>` | View task logs |

### TaskRun Commands
| Command | Example |
|---------|---------|
| `tkn taskrun list -n <ns>` | List task runs |
| `tkn taskrun describe <name> -n <ns>` | Describe a task run |
| `tkn taskrun cancel <name> -n <ns>` | Cancel a task run |
| `tkn taskrun delete -n <ns> --keep 5` | Delete all but 5 most recent |
| `tkn taskrun logs -f <name> -n <ns>` | Stream live task run logs (`-f`) |

### Trigger Commands
| Command | Example |
|---------|---------|
| `tkn eventlistener list -n <ns>` | List EventListeners |
| `tkn eventlistener describe <name> -n <ns>` | Describe an EventListener |
| `tkn eventlistener logs <name> -n <ns>` | View EventListener logs |
| `tkn triggerbinding list -n <ns>` | List TriggerBindings |
| `tkn triggertemplate list -n <ns>` | List TriggerTemplates |

### Hub Commands
| Command | Purpose |
|---------|---------|
| `tkn hub search <name>` | Search hub for tasks/pipelines |
| `tkn hub get task <name>` | Get a task from hub |
| `tkn hub install task <name>` | Install a task from hub |
| `tkn hub reinstall task <name>` | Reinstall a task |
| `tkn hub downgrade task <name> --to <ver>` | Downgrade a task version |

### Installation (RPM on RHEL 8)
```bash
subscription-manager register
subscription-manager refresh
subscription-manager list --available --matches '*pipelines*'
subscription-manager attach --pool=<pool_id>
subscription-manager repos --enable="pipelines-1.18-for-rhel-8-x86_64-rpms"
yum install openshift-pipelines-client
```

### Tab Completion Setup
```bash
tkn completion bash > tkn_bash_completion
sudo cp tkn_bash_completion /etc/bash_completion.d/
```

## Relationships
- **OpenShift Pipelines** is the operator that provides Tekton-based CI/CD; `tkn` is its CLI counterpart
- `tkn` complements the `oc` CLI — `oc` manages general OpenShift resources, `tkn` is specialized for pipeline objects
- **Triggers** (EventListeners, TriggerBindings, TriggerTemplates) connect external events to pipeline execution
- **Hub** integration allows discovering and installing reusable tasks/pipelines from Tekton Hub
- ClusterTasks are cluster-scoped (no namespace), unlike regular Tasks — but are deprecated in favor of other patterns
- The `tkn-pac` binary relates to **Pipelines as Code**, a GitOps-style pipeline management approach

## Exam-Relevant Points
- Know the three binaries in the tkn package: `tkn`, `tkn-pac`, `opc` — and that `opc` is Tech Preview only
- **ClusterTask is deprecated** since Pipelines 1.10
- `tkn pipelinerun delete --all` does NOT delete running resources
- The `--keep N` flag preserves the N most recent runs when bulk deleting
- `tkn task start` requires `-s <ServiceAccountName>` to specify a service account
- `-f` flag streams live/follow logs; `-a` flag shows all tasks and steps in pipeline run logs
- Tab completion supports `bash` and `zsh`
- RPM installation requires RHEL 8, Red Hat subscription, and enabling the `pipelines-1.18-for-rhel-8-<arch>-rpms` repo
- The CLI can also be found via the OCP web console under **? > Command Line Tools**
- `tkn hub` commands interact with Tekton Hub for reusable task/pipeline catalog

