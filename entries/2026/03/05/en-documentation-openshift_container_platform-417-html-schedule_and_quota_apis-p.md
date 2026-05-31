---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis/prioritylevelconfiguration-flowcontrol-apiserver-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis-p.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:43

## Overview

PriorityLevelConfiguration is a Kubernetes API resource (API group `flowcontrol.apiserver.k8s.io/v1`) used in OpenShift 4.17 to configure priority levels for API Priority and Fairness (APF) flow control. It defines how the API server allocates concurrency capacity across different classes of requests, controlling whether requests are exempt from limits, how they are queued, and how concurrency seats are shared or borrowed between priority levels.

## Key Concepts

- **Priority level types**: Two values for `spec.type` — `"Exempt"` (requests bypass all limits, never queued, don't consume capacity) and `"Limited"` (requests are subject to concurrency limits with dedicated capacity)
- **NominalConcurrencyShares (NCS)**: Determines what fraction of the server's total concurrency limit (ServerCL) a priority level receives. Formula: `NominalCL(i) = ceil(ServerCL * NCS(i) / sum_ncs)`. Default is **30** for Limited levels, **0** for Exempt levels.
- **LendablePercent**: Fraction (0–100) of a level's NominalCL that other levels can borrow. Defaults to **0**. Formula: `LendableCL(i) = round(NominalCL(i) * lendablePercent(i) / 100.0)`
- **BorrowingLimitPercent**: Limits how many seats a Limited level can borrow from others. Can exceed 100 (borrow more than own nominal). When nil, borrowing is effectively infinite.
- **LimitResponse**: Controls what happens when requests exceed limits — either `"Queue"` (hold in queue) or `"Reject"` (reject immediately)
- **Shuffle sharding (queuing)**: Requests are distributed across queues using flow identifier hashing
  - `handSize`: Number of queues considered per request (default **8**)
  - `queues`: Total number of queues (default **64**)
  - `queueLengthLimit`: Max requests per queue (default **50**)
- Setting NCS to **zero** creates a "jail" — a priority level that holds requests indefinitely
- Exempt levels have configurable `lendablePercent` and `nominalConcurrencyShares` in the mandatory exempt object

## Commands and Syntax

**API endpoints:**
```
# Collection operations
GET/POST/DELETE /apis/flowcontrol.apiserver.k8s.io/v1/prioritylevelconfigurations

# Individual resource operations
GET/PUT/PATCH/DELETE /apis/flowcontrol.apiserver.k8s.io/v1/prioritylevelconfigurations/{name}

# Status subresource
GET/PUT/PATCH /apis/flowcontrol.apiserver.k8s.io/v1/prioritylevelconfigurations/{name}/status
```

**Common parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (fail on unknown/duplicate fields)

## Relationships

- **FlowSchema**: FlowSchemas reference PriorityLevelConfigurations to assign incoming requests to priority levels. Together they form the API Priority and Fairness system.
- **Schedule and Quota APIs**: Part of the broader scheduling and quota API group in OpenShift, alongside ResourceQuota, LimitRange, and PriorityClass.
- **API Server**: Configured per API server instance — queues exist independently at each apiserver.
- **Kubernetes upstream**: This is a standard Kubernetes resource (`flowcontrol.apiserver.k8s.io/v1`), not OpenShift-specific.

## Exam-Relevant Points

- PriorityLevelConfiguration has exactly two types: **Exempt** and **Limited** — `spec.type` is required
- The concurrency sharing model uses **proportional allocation**: each level gets seats proportional to its NCS relative to the sum of all NCS values
- Default queuing parameters: **64 queues**, **hand size 8**, **queue length limit 50**
- Default NCS for Limited levels is **30**; setting to **0** creates a "jail"
- `limitResponse.type` is required and must be `"Queue"` or `"Reject"`
- `handSize` must be no larger than `queues` and should be significantly smaller
- The watch endpoints are **deprecated** — use the `watch` parameter on list operations instead
- Borrowing and lending are the mechanisms for dynamic capacity sharing between priority levels

