---
source_url: https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/18.0/html-single/planning_your_deployment/index
source: sources/en-documentation-red_hat_openstack_services_on_openshift-180-html-single-plannin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:46

## Overview

Red Hat OpenStack Services on OpenShift (RHOSO) 18.0 deploys OpenStack as a container-native workload on Red Hat OpenShift Container Platform (RHOCP). The control plane runs as pods on an RHOCP cluster, while the data plane consists of external RHEL nodes managed via Ansible automation. This page covers the architecture overview, service operators, supported topologies, deployment planning steps, CRD usage, and infrastructure/system requirements.

## Key Concepts

- **RHOSO architecture**: Control plane hosted on RHOCP cluster; data plane on external RHEL nodes (Compute, Storage, Networker nodes)
- **OpenStack Operator** (`openstack-operator`): Master operator installed via OperatorHub that installs and manages all individual service operators
- **Only x86_64 architecture supported** for RHOCP master and worker nodes
- **Two supported topologies**:
  - **Compact topology** (default): RHOSO and RHOCP control planes share the same physical nodes on a 3-node compact cluster
  - **Dedicated nodes topology**: Separate node clusters for RHOSO control plane and RHOCP control plane
- **Container-native delivery**: Spans RHOCP and RHEL platforms
- **Data plane management**: OpenStack Operator runs Ansible jobs to configure RHEL data plane nodes
- **Infrastructure provisioning models**: Installer-provisioned (bare-metal management) or user-provisioned (pre-provisioned hardware)
- **Hosted openstackclient pod**: Preconfigured with admin access to the RHOSO environment
- **CRDs**: OpenStack Operator installs Custom Resource Definitions; CRs configure control plane and data plane
- **Key CRD**: `OpenStackControlPlane` (apiVersion: `core.openstack.org/v1beta1`)

### Service Operators — Enabled by Default
- Block Storage (cinder), Compute (nova), Identity (keystone), Image (glance), Key Management (barbican), MariaDB, Memcached (infra-operator), Networking (neutron), Object Storage (swift), OVN, Placement, RabbitMQ, Telemetry (ceilometer/prometheus), openstack-baremetal-operator

### Service Operators — Disabled by Default
- Bare Metal Provisioning (ironic), Dashboard (horizon), DNS (designate), Load Balancing (octavia), Orchestration (heat), Shared File Systems (manila)

### Known Limitations
- No Cinder replication, LVM driver, or NFS < v4
- No nova-serialproxy, nova-spicehtml5proxy, file injection (personality files), vPMEM, QEMU non-native emulation, ploop image format
- No off-path network backends
- Manila: NFS ≥ 4.1 required for CephFS-NFS; no simultaneous Windows/Linux client access

## Commands and Syntax

```bash
# List all OpenStack CRDs
oc get crd | grep "^openstack"

# Describe a specific CRD
oc describe crd openstackcontrolplane

# View configurable fields for a CRD
oc explain openstackcontrolplane.spec
```

```yaml
# CRD usage in manifests
apiVersion: core.openstack.org/v1beta1
kind: OpenStackControlPlane
```

```bash
# Interact with a single resource using singular name
oc describe openstackcontrolplane/compute
```

## Relationships

- **RHOCP dependency**: RHOSO 18.0 requires RHOCP 4.18 as the hosting platform
- **OperatorHub**: Source for installing the OpenStack Operator
- **Ansible**: Used by OpenStack Operator to configure data plane RHEL nodes
- **cert-manager**: Integrated for TLS certificate management (seen in CRD annotations)
- **NMState Operator / MetalLB / Multus**: Used for network preparation on RHOCP
- **Migration path**: RHOSP 17.1 → RHOSO 18.0 via adoption process (separate guide)
- **Infrastructure requirements**: Minimum 3-node bare-metal RHOCP cluster

## Exam-Relevant Points

- RHOSO control plane runs **on** RHOCP; data plane runs on **external RHEL nodes**
- The **OpenStack Operator** is the single operator installed from OperatorHub; it manages all other service operators
- **Compact topology is the default**; requires minimum 3-node bare-metal RHOCP 4.18 cluster
- **Only x86_64** architecture is supported
- Know which services are **enabled vs disabled by default** (e.g., Horizon, Heat, Octavia, Manila, Designate, Ironic are all **disabled**)
- Deployment order: Install Operator → Secrets → Control plane network → Data plane network → Control plane → Customize → Data plane → Optional storage
- Use `oc explain` to explore CRD field definitions
- CRD API group: `core.openstack.org/v1beta1` for `OpenStackControlPlane`
- Data plane nodes are configured via **Ansible automation execution environments**
- Two infrastructure provisioning models: **installer-provisioned** and **user-provisioned** (pre-provisioned)
- NFS versions earlier than 4 are **not supported** across multiple services (Cinder, Nova, Glance)

