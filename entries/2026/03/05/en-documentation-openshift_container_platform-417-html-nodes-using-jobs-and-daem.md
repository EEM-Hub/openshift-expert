---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/using-jobs-and-daemon-sets
source: sources/en-documentation-openshift_container_platform-417-html-nodes-using-jobs-and-daem.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:57

## Overview
This page covers two workload types in OpenShift Container Platform 4.17 for running tasks on cluster nodes: **DaemonSets** (which ensure a pod runs on all or selected nodes) and **Jobs/CronJobs** (which run tasks to completion, either once or on a schedule).

## Key Concepts

- **DaemonSet**: Ensures all (or some) nodes run a copy of a pod. Pods are automatically added/removed as nodes join/leave the cluster.
- **ScheduleDaemonSetPods** feature (enabled by default): Uses the default scheduler instead of the daemon set controller by injecting `NodeAffinity` terms instead of `spec.nodeName`.
- DaemonSet pods automatically get a `node.kubernetes.io/unschedulable:NoSchedule` toleration, so they run even on unschedulable nodes.
- DaemonSet scheduling is **incompatible with project default node selectors** — you must disable the default node selector or pods get merged with it, causing frequent recreates.
- **Job**: A run-once object that creates pods to complete a task. Three types: non-parallel, parallel with fixed completion count, parallel with work queue.
- **CronJob**: Schedules Jobs using cron format. Creates a Job object ~once per execution; jobs must be **idempotent**.
- `activeDeadlineSeconds`: Maximum duration a job can run (from first pod scheduling).
- `backoffLimit`: Number of retries before considering a job failed. Exponential backoff (10s, 20s, 40s…) capped at 6 minutes.
- `ttlSecondsAfterFinished`: Auto-deletes completed jobs after specified seconds. Set to `0` for immediate deletion.
- **Restart policy caveat**: `restartPolicy: Never` and `restartPolicy: OnFailure` both result in retries, but differ in *who* performs the restart — the job controller (Never, creates new pods) vs. kubelet (OnFailure, restarts on same node).
- CronJob history limits: `successfulJobsHistoryLimit` (default 3), `failedJobsHistoryLimit` (default 1).
- CronJob `concurrencyPolicy`: `Allow` (default), `Forbid`, or `Replace`.
- Too many completed job artifacts can cause **etcd issues, latency, and performance degradation**.

## Commands and Syntax

**Disable default node selector for DaemonSets:**
```shell
oc patch namespace myproject -p \
    '{"metadata": {"annotations": {"openshift.io/node-selector": ""}}}'
```

**Create a new project without default node selector:**
```shell
oc adm new-project <name> --node-selector=""
```

**DaemonSet YAML:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: hello-daemonset
spec:
  selector:
    matchLabels:
      name: hello-daemonset
  template:
    metadata:
      labels:
        name: hello-daemonset
    spec:
      nodeSelector:
        role: worker
      containers:
      - image: openshift/hello-openshift
        name: registry
        ports:
        - containerPort: 80
          protocol: TCP
```

**Job YAML key fields:**
```yaml
apiVersion: batch/v1
kind: Job
spec:
  parallelism: 1
  completions: 1
  activeDeadlineSeconds: 1800
  backoffLimit: 6
  ttlSecondsAfterFinished: 100
  template:
    spec:
      restartPolicy: OnFailure
```

**Create job from CLI:**
```shell
oc create job pi --image=perl -- perl -Mbignum=bpi -wle 'print bpi(2000)'
```

**CronJob YAML key fields:**
```yaml
apiVersion: batch/v1
kind: CronJob
spec:
  schedule: "*/1 * * * *"
  timeZone: Etc/UTC
  concurrencyPolicy: "Replace"
  startingDeadlineSeconds: 200
  suspend: true
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
```

**Create cron job from CLI:**
```shell
oc create cronjob pi --image=perl --schedule='*/1 * * * *' -- perl -Mbignum=bpi -wle 'print bpi(2000)'
```

**Delete a cron job:**
```shell
oc delete cronjob/<cron_job_name>
```

## Relationships

- **Node scheduling**: DaemonSets interact with node selectors, node affinity, and tolerations. The default scheduler integration (ScheduleDaemonSetPods) connects to the broader scheduling subsystem.
- **Namespaces/Projects**: DaemonSets require disabling the `openshift.io/node-selector` annotation on the namespace.
- **Pod lifecycle**: Job restart policies interact with kubelet and job controller behavior.
- **etcd/cluster health**: Accumulated job artifacts impact cluster performance — connects to cluster administration and monitoring topics.
- **CronJobs → Jobs → Pods**: CronJobs create Jobs, which create Pods — a three-level hierarchy.
- **RBAC**: Only cluster admins and project admins can create daemon sets.

## Exam-Relevant Points

- You **must** disable the default project node selector (`openshift.io/node-selector: ""`) before creating DaemonSets, or pods will be incorrectly scheduled.
- DaemonSet label selector and pod template labels **must match**.
- Updating a DaemonSet pod template does **not** affect existing pod replicas — you must delete old pods manually.
- `restartPolicy: Never` vs `OnFailure` — both retry, but `Never` creates **new pods** (increasing pod count), while `OnFailure` restarts **in-place** on the same node.
- `backoffLimit` defaults to **6**; exponential backoff capped at **6 minutes**.
- CronJob `concurrencyPolicy` values: `Allow`, `Forbid`, `Replace`.
- CronJob history defaults: **3** successful, **1** failed.
- `ttlSecondsAfterFinished` controls automatic cleanup of completed jobs.
- CronJobs use the timezone of the **control plane node** running the cronjob controller (unless `timeZone` is specified).
- CronJobs may fail to create a job or create duplicates — jobs must be **idempotent**.
- `spec.suspend: true` on a CronJob suspends all future executions.

