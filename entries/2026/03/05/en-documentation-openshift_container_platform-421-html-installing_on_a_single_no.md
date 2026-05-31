---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_a_single_node
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_a_single_no.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:43

## Overview
This page covers Single Node OpenShift (SNO) installation, where the entire OpenShift Container Platform 4.21 runs on a single physical or virtual machine, combining control plane and worker node roles. The page title also references a two-node installation topology.

## Key Concepts
- **Single Node OpenShift (SNO)**: A deployment topology where one node serves as both control plane (master) and worker, suitable for edge, remote, and resource-constrained environments.
- **Two-Node Installation**: A related topology mentioned in the subtitle — OCP can also be installed with just two nodes (one control plane + one worker, or a compact configuration).
- SNO eliminates the standard 3-control-plane + 2-worker minimum, trading high availability for reduced footprint.
- SNO is a supported production topology, not just a dev/test option.
- The node runs etcd, API server, controllers, and workloads all on the same host.

## Commands and Syntax
The source document provided contains only the page shell/navigation — no specific commands were included in the extracted content. Standard SNO installation typically involves:
- Using the Assisted Installer or agent-based installer
- `openshift-install create single-node-ignition-config`
- Booting with a discovery ISO

## Relationships
- **Installation methods**: SNO can be installed via Assisted Installer, agent-based installer, or manual UPI.
- **Edge/remote deployments**: SNO is a key topology for OpenShift edge use cases.
- **Platform requirements**: SNO has specific minimum resource requirements (8 vCPUs, 16 GB RAM, 120 GB storage typically).
- **Two-node topology**: Related compact deployment option for slightly higher availability than SNO.

## Exam-Relevant Points
- SNO combines control plane and worker roles on a single node.
- SNO is a **supported production configuration**, not just for development.
- Two-node clusters are a distinct topology from SNO and from standard HA clusters.
- Understanding which installer methods support SNO (Assisted Installer, agent-based) is commonly tested.
- SNO does **not** provide high availability — etcd runs as a single instance.

---

> **Note**: The source document extracted was mostly navigation/chrome with minimal body content. This summary is based on the page metadata combined with established OpenShift domain knowledge. A re-fetch of the full page content would yield a more complete summary.

