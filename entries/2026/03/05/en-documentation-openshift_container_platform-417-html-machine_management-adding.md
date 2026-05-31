---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/adding-rhel-compute
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-adding.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:06

## Overview
This page covers how to add Red Hat Enterprise Linux (RHEL) compute machines to an OpenShift Container Platform 4.17 cluster. It details system requirements, host preparation, Ansible playbook-based provisioning, and CSR approval workflows. RHEL can only be used for compute (worker) nodes—never control plane nodes—and this package-based approach is deprecated in favor of RHCOS image layering.

## Key Concepts
- **RHEL workers only on x86_64**: RHEL compute machines are supported only on `x86_64` architecture, for both UPI and IPI clusters
- **Control plane must be RHCOS**: You cannot use RHEL for control plane (master) nodes
- **RHEL lifecycle is your responsibility**: Unlike RHCOS, you must handle all OS updates, patches, and maintenance for RHEL workers
- **Dedicated hardware required**: Removing OCP from a RHEL machine requires destroying the OS, so use dedicated hardware only
- **Swap memory disabled**: Swap is disabled on all RHEL compute machines and cannot be re-enabled
- **RHEL 7 not supported**: Only RHEL 8.8+ is supported; RHEL 7 machines cannot be upgraded, they must be replaced
- **Deprecation notice**: Package-based RHEL compute is deprecated; RHCOS image layering will replace it
- **IPI clusters require manual RHEL addition**: Auto-scaling in IPI adds RHCOS by default, so RHEL workers must be added manually
- **AWS tagging**: RHEL instances must be tagged with `kubernetes.io/cluster/<clusterid>=owned` or `=shared`
- **CSR approval required**: Both client and server CSRs must be approved for new nodes; approve within 1 hour before certificates rotate
- **Firewalld must be disabled**: `systemctl disable --now firewalld.service` — re-enabling it breaks log access

## Commands and Syntax

**List RHEL AMIs on AWS:**
```bash
aws ec2 describe-images --owners 309956199498 \
  --query 'sort_by(Images, &CreationDate)[*].[CreationDate,Name,ImageId]' \
  --filters "Name=name,Values=RHEL-8.8*" \
  --region us-east-1 --output table
```
Red Hat's AWS account ID: `309956199498`

**Register and subscribe the host:**
```bash
subscription-manager register --username=<user_name> --password=<password>
subscription-manager refresh
subscription-manager list --available --matches '*OpenShift*'
subscription-manager attach --pool=<pool_id>
```

**Enable required repos (on RHEL compute node):**
```bash
subscription-manager repos --disable="*"
subscription-manager repos \
  --enable="rhel-8-for-x86_64-baseos-rpms" \
  --enable="rhel-8-for-x86_64-appstream-rpms" \
  --enable="rhocp-4.17-for-rhel-8-x86_64-rpms" \
  --enable="fast-datapath-for-rhel-8-x86_64-rpms"
```

**Enable required repos (on playbook machine — no fast-datapath):**
```bash
subscription-manager repos \
  --enable="rhel-8-for-x86_64-baseos-rpms" \
  --enable="rhel-8-for-x86_64-appstream-rpms" \
  --enable="rhocp-4.17-for-rhel-8-x86_64-rpms"
```

**Install packages on playbook machine:**
```bash
yum install openshift-ansible openshift-clients jq
```

**Ansible inventory file (`/<path>/inventory/hosts`):**
```ini
[all:vars]
ansible_user=root
openshift_kubeconfig_path="~/.kube/config"

[new_workers]
mycluster-rhel8-0.example.com
mycluster-rhel8-1.example.com
```

**Run the scaleup playbook:**
```bash
cd /usr/share/ansible/openshift-ansible
ansible-playbook -i /<path>/inventory/hosts playbooks/scaleup.yml
```

**Approve CSRs:**
```bash
oc get csr
oc adm certificate approve <csr_name>
# Approve all pending:
oc get csr -o go-template='{{range .items}}{{if not .status}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | xargs oc adm certificate approve
```

## Relationships
- **Machine Management**: This is an alternative to MachineSet-based compute scaling (which uses RHCOS)
- **RHCOS Image Layering**: The future replacement for RHEL package-based workers
- **CSR Approval**: Ties into cluster security and the `machine-approver` controller; UPI clusters need manual or custom CSR approval
- **FIPS Mode**: If cluster uses FIPS, RHEL nodes must be installed with FIPS enabled before joining
- **Subscription Manager / RHSM**: Required for host registration and repo access
- **AWS IAM Roles**: RHEL instances on AWS need proper IAM role attachments
- **Node Deletion**: RHEL 7 nodes must be deleted (not upgraded) and replaced with RHEL 8

## Exam-Relevant Points
- RHEL is supported **only for compute/worker nodes**, never for control plane — and only on **x86_64**
- Package-based RHEL workers are **deprecated**; replacement is RHCOS image layering
- Minimum hardware: **1 vCPU, 8 GB RAM, 15 GB for /var/, 1 GB for /usr/local/bin/**
- Required RHEL version: **8.8 or later** (RHEL 7 is not supported)
- The playbook machine needs `openshift-ansible`, `openshift-clients`, and `jq` packages
- RHEL compute nodes need the **`fast-datapath-for-rhel-8-x86_64-rpms`** repo (playbook machine does not)
- Scaleup playbook path: `/usr/share/ansible/openshift-ansible/playbooks/scaleup.yml`
- CSRs must be approved **within 1 hour** or certificates rotate, creating additional CSRs
- Two rounds of CSR approval: **client CSRs first**, then **server/serving CSRs**
- **Firewalld must be permanently disabled** on RHEL worker nodes
- AWS RHEL instances need the tag `kubernetes.io/cluster/<clusterid>=owned|shared`
- Red Hat's AWS owner account ID for AMIs: **309956199498**
- If `ansible_user` is not root, set `ansible_become=True` with sudo permissions
- SSH key-based auth requires managing keys with an **SSH agent**

