---
source_url: https://docs.redhat.com/en/documentation/workload_availability_for_red_hat_openshift/26.1
source: sources/en-documentation-workload_availability_for_red_hat_openshift-261.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:46

## Overview
Workload Availability for Red Hat OpenShift is a separately versioned Red Hat product (current version 26.1) that provides remediation, fencing, and maintenance capabilities for OpenShift workloads. It ensures high availability by detecting and recovering from node-level failures in OpenShift clusters.

## Key Concepts
- **Workload Availability** — A dedicated Red Hat product (separate from OCP versioning) focused on keeping workloads running despite infrastructure failures
- **Remediation** — Automated recovery actions taken when a node or workload is detected as unhealthy
- **Fencing** — Isolating a failed node to prevent split-brain scenarios and ensure workloads can be safely rescheduled (e.g., power-cycling or isolating a node that stops responding)
- **Maintenance** — Controlled node maintenance operations that safely drain and manage workloads during planned downtime
- **Versioning** — Workload Availability follows its own release cadence (26.1, 25.x, 24.x, 23.x series), independent of OpenShift platform versions

## Commands and Syntax
The landing page does not include specific commands. Remediation, fencing, and maintenance procedures are documented in the sub-guide:
- *Remediation, fencing, and maintenance* guide covers operational procedures

## Relationships
- **Node Health Check Operator** — Detects unhealthy nodes and triggers remediation
- **Self Node Remediation (SNR)** — Software-based remediation that doesn't require external fencing agents
- **Fence Agents Remediation (FAR)** — Uses traditional fencing agents (IPMI, cloud APIs) to power-fence failed nodes
- **Machine Health Checks** — OCP-native mechanism that Workload Availability extends
- **Node Maintenance Operator** — Manages cordoning/draining for planned maintenance
- **MachineAPI / BareMetal IPI** — Fencing strategies differ between cloud and bare-metal deployments

## Exam-Relevant Points
- Workload Availability is a **separate product** from OpenShift Container Platform, with its own version numbers
- The three pillars are **remediation, fencing, and maintenance** — know what each means
- Fencing prevents data corruption in shared-storage scenarios by ensuring a failed node is truly isolated before workloads are rescheduled
- This product is critical for **stateful workloads** and **bare-metal deployments** where automatic machine replacement isn't available

