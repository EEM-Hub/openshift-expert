---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_openstack/preparing-to-install-on-openstack
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_openstack-p.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:55

## Overview
This page covers the prerequisites and preparation steps for installing OpenShift Container Platform (OCP) on Red Hat OpenStack Platform (RHOSP), including choosing between installer-provisioned and user-provisioned infrastructure methods, and a critical requirement to scan RHOSP endpoints for legacy HTTPS certificates that lack Subject Alternative Name (SAN) fields.

## Key Concepts
- OCP can be installed on RHOSP using either **installer-provisioned infrastructure (IPI)** or **user-provisioned infrastructure (UPI)**
- IPI is the **default** installation type — the installer provisions underlying infrastructure automatically
- UPI requires you to create all RHOSP resources yourself (Nova servers, Neutron ports, security groups); Ansible playbooks are provided to assist
- Starting with **OCP 4.10**, HTTPS certificates **must** contain Subject Alternative Name (SAN) fields — certificates with only `CommonName` are rejected
- OCP does **not** automatically check RHOSP infrastructure for legacy certificates before install or upgrade — this is the administrator's responsibility
- Legacy certificate error message: `x509: certificate relies on legacy Common Name field, use SANs instead`

## Commands and Syntax

**List RHOSP public endpoints:**
```bash
openstack catalog list
```

**Manually check a certificate's SAN field:**
```bash
host=<host_name>
port=<port_number>   # default 443 if not specified in URL
openssl s_client -showcerts -servername "$host" -connect "$host:$port" </dev/null 2>/dev/null \
    | openssl x509 -noout -ext subjectAltName
```

**Expected valid output:**
```
X509v3 Subject Alternative Name:
    DNS:your.host.example.net
```
No output = invalid certificate that must be reissued.

**Automated script prerequisites:** Bash 4.0+, `grep`, OpenStack client, `jq`, OpenSSL 1.1.1l+

## Relationships
- **Installation methods**: IPI with customizations, IPI in restricted/disconnected networks, and UPI on your own infrastructure
- **Post-installation**: Many customizations available after IPI install
- **Architecture**: Ties into OCP installation and update process documentation
- **Certificate requirements**: Applies to all OCP 4.10+ installations and upgrades, not just OpenStack
- **Restricted network installs**: Require an internal mirror of installation release content

## Exam-Relevant Points
- IPI is the **default** installation method; UPI requires manual resource creation
- SAN fields in HTTPS certificates are **mandatory** from OCP 4.10 onward — this is a hard requirement that causes cluster dysfunction if not met
- For UPI on RHOSP, you must manually create: **Nova servers, Neutron ports, and security groups**
- Restricted network (disconnected) installs use an **internal mirror** of installation release content
- The installer does **not** validate RHOSP certificates — admins must check manually before install/upgrade
- Three IPI/UPI installation variants for OpenStack: IPI with customizations, IPI restricted network, UPI on own infrastructure

