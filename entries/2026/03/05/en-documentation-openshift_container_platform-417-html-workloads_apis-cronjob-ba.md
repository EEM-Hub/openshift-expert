---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/cronjob-batch-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-cronjob-ba.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:29

## Overview
This page documents the **CronJob** resource in the `batch/v1` API group for OpenShift Container Platform 4.17. A CronJob represents a scheduled task that creates Job objects on a recurring cron-based schedule. The page covers the full API specification (all fields and nested objects), status reporting, and the complete set of REST API endpoints for CRUD operations on CronJobs.

## Key Concepts
- **CronJob** is a `batch/v1` resource that creates Jobs on a time-based schedule using standard cron format
- **Required spec fields**: `schedule` (cron expression) and `jobTemplate` (embedded Job spec)
- **concurrencyPolicy** controls overlapping executions:
  - `Allow` (default) — permits concurrent runs
  - `Forbid` — skips new run if previous hasn't finished
  - `Replace` — cancels running job and starts a new one
- **History limits**: `failedJobsHistoryLimit` defaults to **1**; `successfulJobsHistoryLimit` defaults to **3**
- **suspend** flag (default `false`) — stops creating new Jobs without affecting already-running ones
- **timeZone** — accepts IANA tz database names; defaults to kube-controller-manager's time zone if unset
- **startingDeadlineSeconds** — deadline for starting a missed job; missed executions count as failures
- **backoffLimit** — retries before marking a Job failed; defaults to **6**
- **completionMode**: `NonIndexed` (default) or `Indexed` (each pod gets a completion index 0..n-1)
- **ttlSecondsAfterFinished** — auto-deletes completed/failed Jobs after the specified seconds; `0` means delete immediately
- **podFailurePolicy** — rules to customize handling of pod failures (actions: `FailJob`, `FailIndex`, `Ignore`, `Count`)
- **successPolicy** — declare a Job succeeded based on a subset of indexes (Indexed mode)
- **podReplacementPolicy**: `TerminatingOrFailed` or `Failed` — controls when replacement pods are created
- Pod template `restartPolicy` must be `Never` or `OnFailure` for Jobs

## Commands and Syntax
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: my-cronjob
spec:
  schedule: "*/5 * * * *"        # Every 5 minutes
  timeZone: "America/New_York"   # Optional IANA timezone
  concurrencyPolicy: Forbid
  suspend: false
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 6
      ttlSecondsAfterFinished: 3600
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: worker
            image: my-image:latest
```

**Key API endpoints:**
| Endpoint | Methods |
|---|---|
| `/apis/batch/v1/cronjobs` | GET (list/watch all) |
| `/apis/batch/v1/namespaces/{ns}/cronjobs` | GET, POST, DELETE (collection) |
| `/apis/batch/v1/namespaces/{ns}/cronjobs/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/batch/v1/namespaces/{ns}/cronjobs/{name}/status` | GET, PUT, PATCH |

## Relationships
- **CronJob -> Job**: A CronJob creates Job objects according to its schedule; the Job spec is embedded in `.spec.jobTemplate`
- **Job -> Pod**: Each Job creates Pods based on its `.spec.template` (PodTemplateSpec)
- **batch/v1 API group**: CronJob shares the `batch/v1` group with Job
- **PodFailurePolicy** ties into Pod status conditions and container exit codes
- **SuccessPolicy** is relevant only for `Indexed` completionMode Jobs
- **Suspend** field exists on both CronJob (stops scheduling) and Job (stops pod creation) — distinct behaviors

## Exam-Relevant Points
- CronJob is `batch/v1` (not `batch/v1beta1` — fully GA since Kubernetes 1.21 / OCP 4.8+)
- Default `concurrencyPolicy` is **Allow**; know all three values and their behavior
- `failedJobsHistoryLimit` defaults to **1**, `successfulJobsHistoryLimit` defaults to **3**
- `backoffLimit` defaults to **6** retries
- Pod `restartPolicy` in a Job template must be **Never** or **OnFailure** (not Always)
- `suspend: true` on a CronJob prevents new Jobs from being created but does NOT stop already-running Jobs
- Suspending a Job resets `StartTime` and the `activeDeadlineSeconds` timer
- `timeZone` field uses IANA tz database names; if the timezone becomes invalid, the controller stops creating Jobs and emits an `UnknownTimeZone` event
- `startingDeadlineSeconds` — if a CronJob misses its schedule beyond this deadline, the execution is counted as failed
- `ttlSecondsAfterFinished: 0` means the Job is eligible for deletion immediately after finishing
- CronJobs are **namespaced** resources (all CRUD endpoints include `{namespace}`)
- `completionMode: Indexed` requires `.spec.completions` to be set and parallelism <= 10^5

