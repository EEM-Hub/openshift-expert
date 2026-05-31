---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/logging
source: sources/en-documentation-openshift_container_platform-421-html-logging.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:47

## Overview
The Logging section of OpenShift Container Platform 4.21 covers configuring and using logging to collect, visualize, forward, and store log data. Logging is used for troubleshooting issues, identifying performance bottlenecks, and detecting security threats.

## Key Concepts
- **Log collection**: Gathering log data from across the cluster (node logs, container logs, application logs)
- **Log visualization**: Viewing and querying collected logs (typically via a UI like the OpenShift web console or Kibana)
- **Log forwarding**: Sending logs to external systems or aggregators (e.g., Elasticsearch, Splunk, Fluentd endpoints, CloudWatch)
- **Log storage**: Persisting log data for retention and analysis
- **Four use cases explicitly called out**: troubleshooting, performance bottleneck identification, security threat detection, and general operational visibility

## Commands and Syntax
This is the top-level landing page for the Logging documentation — no specific commands or configuration syntax are provided on this page. Detailed procedures are in sub-pages.

## Relationships
- **Cluster Observability**: Logging is one pillar of observability alongside monitoring (metrics/alerts) and tracing
- **ClusterLogging / ClusterLogForwarder CRDs**: The primary custom resources for configuring logging (covered in sub-pages)
- **OpenShift Logging Operator**: The operator that manages the logging stack deployment — installed via OperatorHub
- **Vector / Fluentd**: Log collector implementations (Vector is the current default; Fluentd is deprecated)
- **LokiStack**: The preferred log storage backend (replacing Elasticsearch in newer versions)
- **Security**: Log data supports audit logging and compliance requirements

## Exam-Relevant Points
- Logging serves four primary purposes in OpenShift: **collect, visualize, forward, and store** log data
- Logging is not installed by default — it requires the **OpenShift Logging Operator**
- Know the three categories of logs: **infrastructure logs**, **application logs**, and **audit logs**
- The **ClusterLogForwarder** CR controls where logs are sent
- **Vector** has replaced Fluentd as the default log collector
- **LokiStack** is the recommended log store (Elasticsearch/Kibana stack is deprecated)
- Logging is distinct from cluster monitoring — they are separate subsystems with separate operators

