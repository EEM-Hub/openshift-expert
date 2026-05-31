---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_overview/cidr-range-definitions
source: sources/en-documentation-openshift_container_platform-417-html-networking_overview-cidr-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:49

## Overview
This page defines the Classless Inter-Domain Routing (CIDR) subnet ranges used in OpenShift Container Platform 4.17 clusters with OVN-Kubernetes. It explains the mandatory internal subnet types (join, masquerade, transit), the default ranges for machine, service, and pod CIDRs, the host prefix mechanism for per-node pod address allocation, and special CIDR considerations for hosted control planes.

## Key Concepts
- **Non-overlapping CIDR ranges** are critical — overlapping ranges cause IP conflicts and routing failures
- **OVN-Kubernetes** is the default network provider since OCP 4.14
- Three mandatory internal subnet types for OVN-Kubernetes:
  - **Join subnet**: connects gateway routers to distributed routers via a join switch, reducing IP address consumption
  - **Masquerade subnet**: prevents collisions for hairpin traffic (same source/destination IP on a node after load balancer routing)
  - **Transit subnet**: a distributed switch spanning all nodes, routing traffic between zones
- **Machine CIDR** (`10.0.0.0/16` default) — cannot be changed post-install
- **Service CIDR** (`172.30.0.0/16` default) — dedicated block for cluster services
- **Pod CIDR** (`10.128.0.0/14` default) — same as `clusterNetwork` CIDR; can be expanded post-install
- **Host prefix** (`/23` default) — determines how many pod IPs each node gets (510 pods per node with `/23`)
- Join, masquerade, and transit CIDR ranges **can** be changed post-installation

## Commands and Syntax
**OVN-Kubernetes reserved internal subnets (do NOT use elsewhere):**
| Parameter | Default |
|---|---|
| `V4JoinSubnet` | `100.64.0.0/16` |
| `V6JoinSubnet` | `fd98::/64` |
| `V4TransitSwitchSubnet` | `100.88.0.0/16` |
| `V6TransitSwitchSubnet` | `fd97::/64` |
| `defaultV4MasqueradeSubnet` | `169.254.0.0/17` |
| `defaultV6MasqueradeSubnet` | `fd69::/112` |

**Host prefix calculation example:**
```
clusterNetwork.cidr = 10.128.0.0/16  (65,536 IPs)
hostPrefix = /23                      (512 IPs per node, 510 usable)
Max nodes = 65536 / 512 = 128
```

**Hosted control planes CIDR ranges:**
| Parameter | Range |
|---|---|
| `v4InternalSubnet` | `100.65.0.0/16` |
| `clusterNetwork` | `10.132.0.0/14` |
| `serviceNetwork` | `172.31.0.0/16` |

## Relationships
- **OVN-Kubernetes network plugin** — this is the networking provider these CIDRs serve
- **Cluster Network Operator (CNO)** — configures `clusterNetwork`, `serviceNetwork`, and `hostPrefix`
- **Hosted control planes (HCP)** — uses distinct CIDR ranges to avoid conflicts with management cluster
- **Install-config.yaml** — where Machine CIDR, Service CIDR, Pod CIDR, and host prefix are initially defined
- **Post-installation network configuration** — join, masquerade, transit subnets and pod CIDR expansion

## Exam-Relevant Points
- **Machine CIDR cannot be changed after cluster creation**; pod CIDR can be expanded post-install
- Default masquerade subnet changed to `169.254.0.0/17` (IPv4) and `fd69::/112` (IPv6) in OCP 4.17+
- The six OVN-Kubernetes internal subnets must **never** overlap with any other CIDR in the cluster
- Default values: Machine `10.0.0.0/16`, Service `172.30.0.0/16`, Pod `10.128.0.0/14`, Host prefix `/23`
- Host prefix `/23` = 510 pod IPs per node, 510 max nodes (with default `/14` pod CIDR)
- Pod CIDR is synonymous with `clusterNetwork` CIDR and cluster CIDR
- Hosted control planes use **different** default CIDRs than standard clusters (`10.132.0.0/14` for pods, `172.31.0.0/16` for services)
- The Red Hat OpenShift Network Calculator tool exists for sizing calculations

