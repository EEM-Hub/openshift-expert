---
source_url: https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/18.0
source: sources/en-documentation-red_hat_openstack_services_on_openshift-180.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:46

## Overview
Red Hat OpenStack Services on OpenShift (RHOSO) 18.0 is the deployment model where OpenStack cloud services run on top of a Red Hat OpenShift Container Platform (RHOCP) cluster. This page is the documentation hub for RHOSO 18.0, organizing all guides into categories: planning, deploying, adopting/updating, customizing/scaling, managing resources, and reference materials.

## Key Concepts
- **RHOSO (Red Hat OpenStack Services on OpenShift)**: OpenStack services deployed as containerized workloads managed by OpenShift operators, replacing the traditional director-based deployment (TripleO).
- **Control Plane on OpenShift**: OpenStack control plane services run as pods on RHOCP; compute and data plane nodes remain separate.
- **Data Plane**: The compute/storage nodes that run tenant workloads, managed from the OpenShift-hosted control plane.
- **Validated Architectures**: Pre-validated deployment patterns including NFV, HCI (hyperconverged infrastructure), DCN (Distributed Compute Node/edge), spine-leaf networking, dynamic routing (FRRouting/OVN BGP), and distributed zones.
- **Adoption Path**: Migration from RHOSP 17.1 (director-deployed) or director Operator environments to RHOSO 18.0.
- **Disconnected Deployment**: Supported for air-gapped environments.
- **Multi-environment on single cluster**: Multiple RHOSO environments can run on one RHOCP cluster.

## Commands and Syntax
This is an index page; no specific commands are listed. Key OpenStack services referenced by their project names:
- **Compute**: nova
- **Networking**: neutron
- **Load Balancing**: octavia
- **DNS**: designate
- **Bare Metal Provisioning**: ironic
- **Telemetry/Observability**: ceilometer, prometheus
- **Dashboard**: horizon
- **Optimization**: watcher

## Relationships
- **RHOCP dependency**: RHOSO 18.0 requires a running OpenShift Container Platform cluster as its foundation.
- **Upgrade path**: RHOSP 17.1 → RHOSO 18.0 via adoption (not in-place upgrade); also supports adoption from director Operator environments.
- **Storage integration**: Persistent storage configuration is a prerequisite for deployment (Cinder, Manila, Swift, Glance).
- **Networking**: Neutron and OVN provide networking; advanced topologies include spine-leaf, BGP dynamic routing, and NFV (SR-IOV, DPDK).
- **Observability stack**: Ceilometer feeds into Prometheus for monitoring; autoscaling depends on telemetry.

## Exam-Relevant Points
- RHOSO 18.0 runs OpenStack control plane services **on OpenShift** — this is the successor to director/TripleO-based RHOSP deployments.
- The adoption path is from **RHOSP 17.1** or **director Operator** environments — know that this is a migration, not an in-place upgrade.
- Validated architectures include **NFV, HCI, DCN (edge), spine-leaf, dynamic routing, and distributed zones** — expect questions on when to use each.
- **Disconnected (air-gapped) deployment** is a supported scenario.
- Multiple RHOSO environments can coexist on a **single RHOCP cluster**.
- Key service-to-project mappings: nova (Compute), neutron (Networking), ironic (Bare Metal), octavia (Load Balancing), designate (DNS), horizon (Dashboard), watcher (Optimization), ceilometer (Telemetry).
- Instance **high availability** and **autoscaling** are configurable features in RHOSO 18.0.
- **GPU workload support** is available for virtual acceleration use cases.

