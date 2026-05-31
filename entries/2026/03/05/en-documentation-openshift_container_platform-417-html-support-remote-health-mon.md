---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/remote-health-monitoring-with-connected-clusters
source: sources/en-documentation-openshift_container_platform-417-html-support-remote-health-mon.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:05

## Overview
OpenShift Container Platform includes remote health monitoring capabilities through two mechanisms: **Telemetry** (via the Telemeter Client) and the **Insights Operator**. These collect cluster metrics, configuration, and failure data, sending it to Red Hat to enable proactive support, improve release quality, and surface potential issues via the Insights Advisor on Red Hat Hybrid Cloud Console. A cluster reporting this data is called a **connected cluster**. Both are enabled by default and can be opted out of.

## Key Concepts
- **Connected cluster**: A cluster that reports data to Red Hat through Telemetry and the Insights Operator
- **Telemetry (Telemeter Client)**: Sends a subset of Prometheus monitoring metrics to Red Hat every **4 minutes and 30 seconds**; used for real-time monitoring, upgrade quality, and subscription management
- **Insights Operator**: Gathers configuration and component failure data, uploads an archive every **2 hours** to OpenShift Cluster Manager; produces actionable recommendations via **Insights Advisor**
- **Insights Advisor**: Service on Red Hat Hybrid Cloud Console (`console.redhat.com/openshift/insights/advisor/`) that displays identified issues and remediation steps
- All communication uses **TLS** with **mutual certificate authentication**; data encrypted in transit and at rest
- Neither Telemetry nor Insights Operator collects identifying information (usernames, passwords, certificates)
- Workload information is transformed into **SHA values** to avoid disclosing sensitive details
- Telemetry data includes: cluster version, update info, node config, etcd object counts, CPU/RAM sizing, build strategy counts, certificate validity, degraded operator events
- Insights Operator data includes: cluster component info, image registry config, upgrade progress, platform/region details, pod info from `openshift-*` and `kube-*` namespaces when operators report issues
- Release channels (`candidate`, `fast`, `stable`) graduation from fast to stable depends on telemetry data about update success rates

## Commands and Syntax

**View Telemetry data collected from a cluster:**
```bash
# Requires cluster-admin or cluster-monitoring-view role
curl -G -k -H "Authorization: Bearer $(oc whoami -t)" \
  https://$(oc get route prometheus-k8s-federate -n \
  openshift-monitoring -o jsonpath="{.spec.host}")/federate \
  --data-urlencode 'match[]={__name__=~"cluster:usage:.*"}' \
  --data-urlencode 'match[]={__name__="cluster_version"}' \
  # ... (extensive list of metrics)
```

**View Insights Operator data:**
```bash
# Gather current Insights archive
oc get co insights -o yaml

# Review Insights Operator gathered data
# See: github.com/openshift/insights-operator/blob/master/docs/gathered-data.md
```

**Opting out of remote health reporting** is possible by following the "Remote health reporting" documentation (disabling Telemetry and Insights Operator).

## Relationships
- **Prometheus / Monitoring Stack**: Telemetry pulls metrics from the cluster's Prometheus API; the `prometheus-k8s-federate` route in `openshift-monitoring` namespace is used
- **OpenShift Cluster Manager** (`console.redhat.com/openshift`): Receives Insights archives and displays analysis results
- **Cluster Version Operator / Update channels**: Telemetry data directly influences release graduation from `fast` to `stable`
- **Firewall configuration**: Endpoints for Telemetry and Insights must be allowed through the firewall
- **OLM (Operator Lifecycle Manager)**: Metrics like `csv_succeeded`, `csv_abnormal`, `subscription_sync_total` are collected
- **etcd**: Metrics on etcd object counts, WAL fsync duration, DB size, and peer round-trip time are collected
- **ODF/Ceph storage**: Storage-related metrics are included in telemetry

## Exam-Relevant Points
- Telemetry sends data every **4 minutes 30 seconds**; Insights Operator sends data every **2 hours**
- Both Telemetry and Insights Operator are **installed and enabled by default**
- Viewing telemetry data requires `cluster-admin` or `cluster-monitoring-view` role
- A **connected cluster** = one reporting to Red Hat via Telemetry + Insights Operator
- Data is encrypted using **TLS with mutual certificate authentication** — both in transit and at rest
- Insights results appear in the **Insights status pop-up** on the OCP web console **Overview** page
- Release channel graduation (`fast` → `stable`) depends on connected cluster telemetry data
- No personal/identifying information (usernames, passwords) is collected
- You **can opt out** of both Telemetry and Insights Operator reporting
- Insights Operator collects from Kubernetes API and Prometheus API; Telemeter Client collects from Prometheus API only

