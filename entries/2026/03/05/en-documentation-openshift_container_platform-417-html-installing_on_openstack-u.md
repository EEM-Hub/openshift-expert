---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_openstack/uninstalling-openstack-user
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_openstack-u.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:55

## Overview
This page describes how to uninstall an OpenShift Container Platform cluster that was deployed on Red Hat OpenStack Platform (RHOSP) using user-provisioned infrastructure (UPI). The process involves downloading Ansible playbook dependencies and then running teardown playbooks in a specific order to remove cluster resources.

## Key Concepts
- Uninstalling a UPI cluster on RHOSP is done via Ansible playbooks (not `openshift-install destroy cluster`, which is for IPI)
- The teardown playbooks are prefixed with `down-` and mirror the installation playbooks
- Any customizations made to installation playbooks must be reflected in the corresponding `down-` playbooks
- Python 3 and specific OpenStack Python modules are required on the machine running the teardown
- DNS record changes made during installation must be manually removed after running the playbooks

## Commands and Syntax

**Install required packages (RHEL 9):**
```bash
sudo subscription-manager repos \
  --enable=rhel-9-for-x86_64-appstream-rpms \
  --enable=rhel-9-for-x86_64-baseos-rpms \
  --enable=openstack-17.1-for-rhel-9-x86_64-rpms

sudo yum install python3-openstackclient ansible python3-openstacksdk
sudo alternatives --set python /usr/bin/python3
```

**Run teardown playbooks:**
```bash
ansible-playbook -i inventory.yaml \
    down-bootstrap.yaml      \
    down-control-plane.yaml  \
    down-compute-nodes.yaml  \
    down-load-balancers.yaml \
    down-network.yaml        \
    down-security-groups.yaml
```

## Relationships
- **UPI vs IPI uninstall**: IPI clusters use `openshift-install destroy cluster`; UPI clusters on RHOSP use Ansible playbooks
- **RHOSP integration**: Requires `python3-openstackclient` and `python3-openstacksdk` to interact with OpenStack APIs
- **Mirrors installation**: Each `down-*.yaml` playbook reverses the corresponding installation playbook
- **Teardown order matters**: Resources are removed in reverse dependency order (bootstrap → control plane → compute → load balancers → network → security groups)

## Exam-Relevant Points
- UPI cluster removal on RHOSP uses Ansible playbooks prefixed with `down-`, not the `openshift-install` binary
- The `down-` playbooks must reflect any changes made to the original installation playbooks
- Required packages: `python3-openstackclient`, `ansible`, `python3-openstacksdk`
- DNS records must be manually cleaned up after running the teardown playbooks
- All playbooks must be in a common directory and use the same `inventory.yaml`
- The teardown order removes dependent resources first (compute/control plane) before infrastructure (network, security groups)

