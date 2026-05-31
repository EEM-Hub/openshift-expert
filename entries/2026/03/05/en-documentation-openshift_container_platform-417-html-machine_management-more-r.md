---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/more-rhel-compute
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-more-r.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:11

## Overview
This page covers the process of adding Red Hat Enterprise Linux (RHEL) compute (worker) machines to an existing OpenShift Container Platform 4.17 cluster. It details system requirements, host preparation via subscription management, AWS-specific image and IAM considerations, the Ansible-based scaleup procedure, and the CSR approval workflow needed to finalize node addition.

## Key Concepts
- RHEL machines can serve as **compute/worker nodes only** — control plane must always be RHCOS
- Supported on **x86_64 architecture** with **user-provisioned or installer-provisioned infrastructure**
- You are responsible for **all RHEL OS lifecycle management** (updates, patches, maintenance)
- **Dedicated hardware required** — removing OCP from a RHEL machine destroys the OS
- **Swap memory is disabled** and cannot be re-enabled on RHEL compute nodes
- **Package-based RHEL worker support is deprecated** — will be replaced by RHCOS image layering
- RHEL 7 is **not supported** — minimum is **RHEL 8.8** with minimal installation
- Installer-provisioned clusters auto-scale with RHCOS; RHEL workers must be **added manually**
- Minimum hardware: 1 vCPU, 8 GB RAM, 15 GB for `/var/`, 1 GB for `/usr/local/bin/`, 1 GB for temp
- **NetworkManager 1.0+** required
- **firewalld must be disabled** — re-enabling it breaks log access on the worker
- AWS RHEL workers need the **`kubernetes.io/cluster/<clusterid>=owned|shared`** tag
- CSRs must be approved within **one hour** or certificates rotate and multiply

## Commands and Syntax

**List RHEL AMIs on AWS:**
```bash
aws ec2 describe-images --owners 309956199498 \
  --query 'sort_by(Images, &CreationDate)[*].[CreationDate,Name,ImageId]' \
  --filters "Name=name,Values=RHEL-8.8*" \
  --region us-east-1 --output table
```
Red Hat AWS account ID: **309956199498**

**Register and subscribe RHEL host:**
```bash
subscription-manager register --username=<user_name> --password=<password>
subscription-manager refresh
subscription-manager list --available --matches '*OpenShift*'
subscription-manager attach --pool=<pool_id>
subscription-manager repos --disable="*"
```

**Enable required repos (OCP 4.17):**
```bash
subscription-manager repos \
  --enable="rhel-8-for-x86_64-baseos-rpms" \
  --enable="rhel-8-for-x86_64-appstream-rpms" \
  --enable="rhocp-4.17-for-rhel-8-x86_64-rpms" \
  --enable="fast-datapath-for-rhel-8-x86_64-rpms"
```

**Disable firewalld:**
```bash
systemctl disable --now firewalld.service
```

**Ansible inventory format (`/<path>/inventory/hosts`):**
```ini
[all:vars]
ansible_user=root
openshift_kubeconfig_path="~/.kube/config"

[workers]
mycluster-rhel8-0.example.com

[new_workers]
mycluster-rhel8-2.example.com
```

**Run scaleup playbook:**
```bash
cd /usr/share/ansible/openshift-ansible
ansible-playbook -i /<path>/inventory/hosts playbooks/scaleup.yml
```

**CSR approval:**
```bash
oc get csr
oc adm certificate approve <csr_name>
# Approve all pending:
oc get csr -o go-template='{{range .items}}{{if not .status}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | xargs --no-run-if-empty oc adm certificate approve
```

## Relationships
- **Machine Management** — RHEL workers are an alternative to RHCOS-based MachineSets
- **CSR Approval** — same `oc adm certificate approve` workflow as UPI installations
- **Subscription Manager** — ties into Red Hat's entitlement and repo system
- **Ansible openshift-ansible** — the scaleup playbook orchestrates node joining
- **AWS IAM / Tagging** — RHEL instances need proper IAM roles and cluster ownership tags
- **FIPS mode** — must be enabled on RHEL host *before boot* if cluster uses FIPS
- **RHCOS Image Layering** — the designated future replacement for package-based RHEL workers

## Exam-Relevant Points
- Control plane nodes **must** be RHCOS; only compute nodes can be RHEL
- RHEL 7 is **not supported** — minimum RHEL 8.8
- Four repos must be enabled: `baseos`, `appstream`, `rhocp-4.17`, `fast-datapath`
- firewalld must be **disabled** on RHEL workers
- Swap memory is **always disabled** on RHEL compute nodes
- The Ansible playbook path is `/usr/share/ansible/openshift-ansible/playbooks/scaleup.yml`
- New workers go in the `[new_workers]` section; existing workers move to `[workers]`
- Two rounds of CSR approval: first **client CSRs** (from `node-bootstrapper`), then **server/serving CSRs** (from `system:node:*`)
- CSRs must be approved **within one hour** before rotation creates additional certificates
- AWS tag `kubernetes.io/cluster/<clusterid>=owned` means resource is destroyed with cluster; `shared` means it persists
- Red Hat AMI owner account ID on AWS: **309956199498**
- Package-based RHEL compute is **deprecated** — RHCOS image layering is the replacement

