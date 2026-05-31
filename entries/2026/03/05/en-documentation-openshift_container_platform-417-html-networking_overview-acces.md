---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_overview/accessing-hosts
source: sources/en-documentation-openshift_container_platform-417-html-networking_overview-acces.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:49

## Overview
This page covers how to establish secure administrative SSH access to OpenShift Container Platform instances and control plane nodes by creating a bastion host, with specific instructions for AWS installer-provisioned infrastructure (IPI) clusters where nodes lack public IP addresses.

## Key Concepts
- **Bastion host**: A dedicated entry point for SSH traffic that bridges the public internet into the private VPC of an OCP cluster
- RHCOS nodes in IPI clusters do not have public IP addresses — a bastion is required for SSH access
- The bastion instance OS choice is flexible; what matters is network connectivity and SSH key configuration
- SSH keys for the bastion instance and the OCP cluster can be different (but don't have to be)
- RHCOS nodes accept SSH keys via Ignition configs (similar to installer method)
- Default SSH user for RHCOS nodes is `core`

## Commands and Syntax
SSH into a control plane node from the bastion:
```bash
ssh -i <ssh-key-path> core@<control_plane_hostname>
```

Identify control plane nodes:
```bash
oc get nodes
```
Control plane hostnames follow the pattern `ip-10-0-1-163.ec2.internal` on AWS.

## Relationships
- **AWS IPI installation**: The bastion is created in the same VPC and public subnets that the installer creates
- **Security groups**: A new security group must allow SSH into the installer-created VPC
- **Ignition / RHCOS**: SSH keys can be injected via Ignition configs
- **Kubernetes API / `oc` CLI**: Direct SSH is a fallback — normal administration uses the API
- **Disaster recovery**: SSH access is primarily for when the Kubernetes API is unresponsive

## Exam-Relevant Points
- **Direct SSH access should only be used for disaster recovery** — when the Kubernetes API is responsive, use privileged pods instead
- The default SSH username for RHCOS nodes is **`core`**
- On AWS IPI, cluster nodes are on **private subnets** without public IPs; a bastion on a **public subnet** is needed
- The bastion requires: a security group allowing SSH, placement on a public subnet, and a public IP association
- The SSH key used to access cluster nodes must match the one specified during OCP installation

