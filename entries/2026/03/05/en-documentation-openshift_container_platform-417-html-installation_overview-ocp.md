---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installation_overview/ocp-installation-overview
source: sources/en-documentation-openshift_container_platform-417-html-installation_overview-ocp.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:42

## Overview
This page provides a comprehensive overview of OpenShift Container Platform 4.17 installation, covering the four deployment methods (Assisted Installer, Agent-based Installer, installer-provisioned infrastructure, and user-provisioned infrastructure), the role of RHCOS as the immutable host OS, the bootstrap process that initializes a cluster, and supported platform types including cloud providers, bare metal, and virtualization platforms.

## Key Concepts
- **Four installation methods**: Interactive (Assisted Installer), Local Agent-based, Automated (installer-provisioned/IPI), and Full control (user-provisioned/UPI)
- **RHCOS (Red Hat Enterprise Linux CoreOS)**: Immutable container host OS used on all cluster machines; includes kubelet, CRI-O runtime, SELinux enabled by default
- **Ignition**: Critical first-boot provisioning tool that configures RHCOS machines; installation program generates separate Ignition configs for bootstrap, control plane, and worker nodes
- **Bootstrap process**: A temporary bootstrap machine creates the control plane, which then creates compute nodes; bootstrap is destroyed after initialization
- **Machine Config Operator (MCO)**: Manages and applies OS-level configurations and updates between kernel and kubelet; OS updates delivered as bootable container images using OSTree/rpm-ostree
- **Cluster Version Operator (CVO)**: Comes online during bootstrap and installs the etcd Operator and other components
- **All control plane nodes must run RHCOS**; compute nodes can optionally run RHEL (UPI only)
- **Highly available by default** — no single points of failure
- **install-config.yaml** is transformed → Kubernetes manifests → Ignition config files (pipeline is destructive — back up configs)
- **Ignition certificates expire after 24 hours** and auto-renew; use Ignition configs within 12 hours of generation
- Installation health checks: web console accessible, all control plane nodes Ready, all cluster Operators available

## Commands and Syntax
```bash
# Verify node status after installation
oc get nodes

# Check machine phase
oc get machines -A
```

- **Wait times for worker troubleshooting**: bare metal = 60 min minimum; other platforms = 40 min minimum
- If certificates expire, manually approve pending `node-bootstrapper` CSRs to recover kubelet certificates

## Relationships
- **Assisted Installer** integrates fully with Nutanix, vSphere, and bare metal; other platforms without integration
- **Agent-based Installer** is the disconnected-environment equivalent of the Assisted Installer
- **IPI** supported on: AWS, Azure, GCP, Azure Stack Hub, bare metal, IBM Cloud, IBM Z/LinuxONE, IBM Power, Nutanix, VMware vSphere, Oracle Cloud (OCI)
- **UPI** supported on: AWS, Azure, GCP, bare metal, IBM Z/LinuxONE, IBM Power, VMware vSphere, Nutanix, Oracle Cloud, IBM Cloud
- Related topics: etcd best practices, control plane node sizing, Machine API, Operators framework, network configuration, storage provisioning

## Exam-Relevant Points
- **Bootstrap sequence (10 steps)**: bootstrap boots → single-node etcd + temp control plane → control plane machines fetch resources → temp CP schedules production CP → CVO installs etcd Operator → temp CP shuts down → bootstrap injects OCP components → bootstrap destroyed → CP sets up compute nodes → Operators installed
- **install-config.yaml files are pruned/consumed** by the installer — always back them up
- **You cannot modify installation parameters after install**, but many cluster attributes can be changed post-install
- **Modifying Ignition or Kubernetes manifests during install is unsupported** unless following documented procedures
- **RHCOS uses rpm-ostree for atomic in-place OS updates** — OS managed like any other cluster application
- **CRI-O** is the container runtime (not Docker)
- **IPI vs UPI responsibility split**: IPI — installer manages infrastructure; UPI — you manage infrastructure (networking, load balancers, DNS, storage, machines)
- **Assisted Installer is the easiest method** and is recommended when possible; provides pre-flight validations and smart defaults
- **Agent-based Installer is ideal for disconnected environments**
- The installation program is a **Go binary** that performs file transformations on assets using a targets-and-dependencies model

