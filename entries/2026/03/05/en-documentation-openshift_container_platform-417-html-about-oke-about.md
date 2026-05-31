---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/about/oke-about
source: sources/en-documentation-openshift_container_platform-417-html-about-oke-about.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:15

## Overview
OpenShift Kubernetes Engine (OKE), formerly Red Hat OpenShift Container Engine, is a lower-cost subset of OpenShift Container Platform (OCP). It uses the same binary distribution and installation process as OCP but offers a reduced feature set focused on core Kubernetes orchestration, enterprise security, and infrastructure services — excluding developer-oriented tools, service mesh, serverless, pipelines, and logging.

## Key Concepts
- **Same binary, different entitlement**: OKE and OCP are the same download/product; OKE is a subscription that limits which features are supported, not a separate binary.
- **Renamed in April 2020**: "OpenShift Container Engine" → "OpenShift Kubernetes Engine"
- **Includes**: Automated installers (IPI/UPI), OTA upgrades, enterprise Kubernetes, `oc`/`kubectl`, OLM, admin console, cluster monitoring (Prometheus), OpenShift Virtualization, RHEL/RHCOS entitlements, all storage/network plugins, Helm, OVN/OVS SDN, MetalLB, Multus, Route API, HAProxy ingress, Compliance Operator, Local Storage Operator, SR-IOV, VPA, OADP, embedded registry, OperatorHub
- **Excludes (requires OCP)**: Developer console, developer catalog, S2I/builder automation, OpenShift Pipelines (Jenkins/Tekton), Service Mesh (Istio/Kiali), Distributed Tracing, Serverless (Knative/Kourier), Platform Logging, User Workload Monitoring, OpenShift GitOps, Dev Spaces, `odo` CLI, sandboxed containers, Web Terminal, Migration Toolkit for Containers
- **Separate subscription required (for both OKE and OCP)**: RHACM, ACS, ODF, Red Hat Quay, Gatekeeper, Ansible Automation Platform, various middleware/integration products
- **Windows Containers**: OKE includes the Community Windows Machine Config Operator; OCP includes the Red Hat-supported version (separate subscription)

## Commands and Syntax
No unique commands — OKE uses the same `oc`, `kubectl`, and installer tooling as OCP. The difference is purely a subscription/support entitlement.

## Relationships
- **OCP superset**: OKE is a strict subset of OCP; understanding OKE means knowing what OCP features are excluded
- **OpenShift Virtualization**: Included in OKE (kubevirt-based)
- **ODF**: Compatible with OKE but requires separate purchase
- **RHACM**: Compatible with OKE but requires separate purchase
- **Red Hat Quay**: Compatible with OKE but requires separate purchase
- **Networking**: Full CNI, OVN-Kubernetes, Multus, Network Policy support — but no Service Mesh or Kourier
- **Monitoring**: Cluster monitoring included; User Workload Monitoring excluded
- **Logging**: Log forwarding included; Platform Logging (Elasticsearch/Fluentd/Kibana stack) excluded

## Exam-Relevant Points
- OKE and OCP are the **same binary download** — the difference is subscription entitlement only
- OKE **includes** OpenShift Virtualization, cluster monitoring, OLM, admin console, all storage plugins, full networking (OVN, Multus, Network Policy, egress controls)
- OKE **excludes** the developer experience: no developer console, no S2I, no Pipelines, no `odo`, no Dev Spaces
- OKE **excludes** Service Mesh, Serverless, Distributed Tracing, Platform Logging, and sandboxed containers
- **User Workload Monitoring** is NOT included in OKE (cluster monitoring IS included)
- **Log forwarding** is included in OKE; **Platform Logging** is not
- OKE receives the **same SLAs, bug fixes, and CVE protection** as OCP
- Products requiring **separate subscriptions regardless of OKE or OCP**: RHACM, ACS, ODF, Quay, Gatekeeper

