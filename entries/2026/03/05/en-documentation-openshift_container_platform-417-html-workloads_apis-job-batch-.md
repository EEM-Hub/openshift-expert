---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/job-batch-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-job-batch-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:31

## Overview
This page documents the **Job** resource in the `batch/v1` API group for OpenShift Container Platform 4.17. A Job represents a one-time execution workload that creates one or more Pods and ensures a specified number of them successfully terminate. The page covers the full Job specification (`.spec`), status fields (`.status`), pod failure policies, success policies, and the complete set of REST API endpoints for creating, reading, updating, and deleting Jobs.

## Key Concepts
- **Job** (`batch/v1`): Runs Pods to completion; unlike Deployments, Jobs are designed for finite tasks
- **completions**: Number of successfully finished Pods required; `null` means any single Pod success suffices
- **parallelism**: Maximum number of Pods running concurrently for a Job
- **backoffLimit**: Number of retries before marking a Job as failed (default: **6**)
- **backoffLimitPerIndex** (beta): Per-index retry limit; requires `completionMode=Indexed` and `restartPolicy=Never`
- **completionMode**: `NonIndexed` (default) or `Indexed` — Indexed assigns each Pod a completion index (0 to completions-1)
- **activeDeadlineSeconds**: Max duration (in seconds) a Job can run; timer resets on suspend/resume
- **suspend**: When `true`, no Pods are created; suspending deletes active Pods and resets `startTime`
- **ttlSecondsAfterFinished**: Auto-delete the Job after it finishes; `0` means immediate cleanup
- **template**: Required field — the PodTemplateSpec; `restartPolicy` must be `Never` or `OnFailure`
- **podReplacementPolicy**: `TerminatingOrFailed` (default) or `Failed` — controls when replacement Pods are created
- **managedBy** (alpha): Allows a custom controller to manage the Job instead of the built-in controller
- **manualSelector**: When `true`, user must provide unique labels/selectors; leave unset unless necessary

## Pod Failure Policy (`.spec.podFailurePolicy`)
- Rules evaluated **in order**; first match wins, rest ignored
- Each rule specifies an **action**: `FailJob`, `FailIndex` (beta), `Ignore`, or `Count`
  - `FailJob`: Marks Job as Failed, terminates all running Pods
  - `FailIndex`: Marks the specific index as failed (requires `backoffLimitPerIndex`)
  - `Ignore`: Does NOT increment backoff counter; creates replacement Pod
  - `Count`: Default behavior — increments the backoff counter
- Match criteria: **onExitCodes** or **onPodConditions** (mutually exclusive per rule)
- `onExitCodes`: Match container exit codes using `In` or `NotIn` operators; exit code 0 excluded
- `onPodConditions`: Match by pod condition `type` and `status`; max 20 patterns
- Max **20 rules** allowed

## Success Policy (`.spec.successPolicy`)
- Declares a Job as succeeded based on a **subset** of indexes completing (before all completions are met)
- Rules evaluated in order; first match wins
- Each rule uses `succeededIndexes` (index ranges like `"1,3-5,7"`) and/or `succeededCount`
- When criteria met: `SucceededCriteriaMet` condition added, lingering Pods removed

## Job Status Fields
- **active**: Count of non-terminating pending/running Pods
- **succeeded/failed**: Monotonically increasing counters of Pod outcomes
- **ready**: Pods with Ready condition
- **terminating**: Pods with deletionTimestamp (beta, requires `JobPodReplacementPolicy` gate)
- **completedIndexes/failedIndexes**: Compressed index notation (e.g., `"1,3-5,7"`)
- **startTime/completionTime**: RFC3339 UTC timestamps
- **conditions**: `Complete`, `Failed`, or `Suspended` — Job is finished when in terminal condition (`Complete` or `Failed`)
- **uncountedTerminatedPods**: UIDs of terminated Pods not yet reflected in counters

## Commands and Syntax
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: example-job
spec:
  completions: 5
  parallelism: 2
  backoffLimit: 4
  activeDeadlineSeconds: 600
  ttlSecondsAfterFinished: 120
  completionMode: Indexed
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: worker
        image: busybox
        command: ["echo", "hello"]
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/batch/v1/jobs` | GET (list all) |
| `/apis/batch/v1/namespaces/{ns}/jobs` | GET, POST, DELETE (collection) |
| `/apis/batch/v1/namespaces/{ns}/jobs/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/batch/v1/namespaces/{ns}/jobs/{name}/status` | GET, PUT, PATCH |

## Relationships
- **Pods**: Jobs create and manage Pods via PodTemplateSpec
- **CronJobs**: CronJob creates Jobs on a schedule (CronJob `.spec.jobTemplate` wraps Job `.spec`)
- **PodDisruptionBudget**: Can apply to Job Pods for disruption management
- **RBAC**: API endpoints require appropriate `batch` API group permissions
- **Feature gates**: Several fields gated behind `JobBackoffLimitPerIndex`, `JobPodReplacementPolicy`, `JobManagedBy`

## Exam-Relevant Points
- Default `backoffLimit` is **6** retries
- Job Pod `restartPolicy` must be `Never` or `OnFailure` — `Always` is not allowed
- `completionMode` has two values: `NonIndexed` (default) and `Indexed`
- Indexed mode: parallelism must be <= 10^5; Pod names follow `$(job-name)-$(index)-$(random-string)`
- Suspending a Job **resets** `startTime` and `activeDeadlineSeconds` timer
- `ttlSecondsAfterFinished: 0` deletes the Job immediately after completion
- A Job is "finished" when it has either `Complete` or `Failed` condition — it cannot have both
- Pod failure policy actions: `FailJob`, `FailIndex`, `Ignore`, `Count`
- The `batch/v1` API group and namespaced endpoints are important for RBAC questions
- `completions: null` means any single Pod success completes the entire Job

