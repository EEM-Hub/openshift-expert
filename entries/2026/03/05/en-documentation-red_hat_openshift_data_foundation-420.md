---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20
source: sources/en-documentation-red_hat_openshift_data_foundation-420.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:06



## Overview

Red Hat OpenShift Data Foundation (ODF) 4.20 is a software-defined storage solution for OpenShift Container Platform that provides block, file, and object storage. The documentation covers the full lifecycle: planning, deploying across multiple infrastructure providers, managing storage resources, updating, monitoring, troubleshooting, and disaster recovery.

## Key Concepts

- ODF is deployed via the Operator Hub as an operator on OpenShift
- Supports **internal mode** (storage runs on OCP nodes) and **external mode** (connects to external Red Hat Ceph Storage or IBM FlashSystem)
- **Multiple storage clusters** can coexist — an external cluster can be deployed alongside an existing internal cluster
- **Multicloud Object Gateway (NooBaa)** enables hybrid and multicloud object storage resource management
- Storage operations include snapshots, clones, scaling, and device/node replacement
- Disaster Recovery is GA for both **Metropolitan** and **Regional** regions, including **stretch cluster** DR

## Commands and Syntax

No specific CLI commands on this index page — it serves as a documentation hub linking to detailed guides for each topic.

## Relationships

- **OpenShift Container Platform**: ODF runs on top of OCP and is installed via OperatorHub
- **Red Hat Ceph Storage**: Used as the backend in external mode deployments
- **IBM FlashSystem**: Supported as an external storage backend
- **Infrastructure providers**: Deployment guides exist for VMware vSphere, bare metal, AWS, Azure, GCP, IBM Power, IBM Z, IBM Cloud, Red Hat OpenStack Platform, and ROSA with hosted control planes
- **Storage classes / PVCs**: ODF provides StorageClasses consumed by workloads via PersistentVolumeClaims
- **ACM / RHACM**: Disaster recovery configurations typically integrate with Red Hat Advanced Cluster Management

## Exam-Relevant Points

- ODF can be deployed on **12 different infrastructure targets** including a generic "any platform" option
- **External mode** connects to an existing Ceph cluster or IBM FlashSystem rather than provisioning local storage
- **NooBaa (Multicloud Object Gateway)** is the component for hybrid/multicloud object storage
- ODF supports **device replacement** and **node replacement** as distinct operational procedures
- **Scaling storage** is a supported day-2 operation (adding capacity to existing clusters)
- Disaster Recovery includes **Metropolitan DR**, **Regional DR**, and **stretch cluster** configurations — all GA in 4.20
- ODF has its own **architecture document** describing component roles and services
- ROSA with hosted control planes (HCP) is a supported deployment target

