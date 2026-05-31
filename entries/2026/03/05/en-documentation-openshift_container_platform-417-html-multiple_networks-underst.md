---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks/understanding-multiple-networks
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks-underst.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:23

## Overview
OpenShift Container Platform supports multiple networks beyond the default cluster network. Administrators and users can define additional networks using user-defined networks (UDNs) or NetworkAttachmentDefinitions (NADs) to handle various types of network traffic within the cluster, leveraging OVN-Kubernetes as the default CNI.

## Key Concepts
- **OVN-Kubernetes** is the default Container Network Interface (CNI) for OpenShift Container Platform clusters
- Two mechanisms for defining additional networks: **User-Defined Networks (UDNs)** and **NetworkAttachmentDefinitions (NADs)**
- **Primary networks**: Act as the main network for a pod; all traffic passes through unless pod routes direct traffic elsewhere. Only **one** primary network can be created.
- **Secondary networks**: Non-default networks providing separate interfaces for specific traffic types. **Multiple** secondary networks can be created per namespace.
- Pods/VMs in different namespaces run in isolation from each other
- **Multus CNI plugin** enables attaching multiple CNI plugins (ipvlan, macvlan, NADs) as secondary networks
- UDNs are **only supported with OVN-Kubernetes** — not with other CNIs

## Commands and Syntax
No specific CLI commands or YAML examples are provided on this page — it is a conceptual overview. Related configuration is covered in linked pages about creating UDNs and NADs.

## Relationships
- **OVN-Kubernetes CNI** — the underlying network plugin that makes UDNs possible
- **Multus CNI plugin** — enables multiple secondary network attachments during cluster installation
- **NetworkAttachmentDefinition (NAD)** — a CRD-based approach to defining additional networks (alternative to UDNs)
- **CNI plugins** (ipvlan, macvlan) — can be used as secondary network types via Multus
- **Namespaces** — networks are scoped to namespaces; pods in different namespaces are isolated

## Exam-Relevant Points
- OVN-Kubernetes is the default CNI for OpenShift
- UDNs require OVN-Kubernetes — they do not work with other CNIs
- Only **one** primary network per pod; **multiple** secondary networks are allowed
- Secondary network traffic must be **explicitly configured** — it does not route automatically
- Multus CNI plugin is used to attach multiple network interfaces to pods
- Primary network carries all traffic by default unless pod routes override this

