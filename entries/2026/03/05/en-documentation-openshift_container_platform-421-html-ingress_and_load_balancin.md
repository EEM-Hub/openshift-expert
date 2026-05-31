---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/ingress_and_load_balancing
source: sources/en-documentation-openshift_container_platform-421-html-ingress_and_load_balancin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:41

## Overview
This is the landing page for the **Ingress and load balancing** section of OpenShift Container Platform 4.21 documentation. It covers how to expose services to external traffic, configure routes, manage ingress traffic, and implement load balancing solutions. The actual content is spread across sub-pages; this page serves as the entry point.

## Key Concepts
- **Ingress** — the mechanism by which external traffic reaches services running inside an OpenShift cluster
- **Routes** — OpenShift-native resources that expose services externally by mapping hostnames to backing services (OpenShift extension beyond upstream Kubernetes Ingress)
- **Load balancing** — distributing traffic across multiple pods/backends for availability and performance
- **Ingress Controller** (HAProxy-based by default) — the component that implements Routes and Ingress resources, managed by the **Ingress Operator**
- OpenShift supports both **Route** objects (OpenShift-native) and **Ingress** objects (Kubernetes-native), with the Ingress Controller handling both

## Commands and Syntax
This landing page does not contain specific commands. Sub-topics typically cover:
- `oc expose svc/<service-name>` — create a route from a service
- `oc get routes` — list routes
- `oc create route edge|passthrough|reencrypt` — create TLS routes
- IngressController CR configuration via `oc edit ingresscontroller/default -n openshift-ingress-operator`

## Relationships
- **Networking** — Ingress builds on the cluster networking layer (SDN/OVN-Kubernetes)
- **TLS/Security** — Route TLS termination (edge, passthrough, re-encrypt) connects to certificate management
- **DNS** — External DNS must resolve route hostnames to the Ingress Controller's load balancer or node IPs
- **Services** — Routes and Ingress expose Kubernetes Services, which in turn select pods
- **Ingress Operator** — manages the lifecycle of Ingress Controllers (lives in `openshift-ingress-operator` namespace)
- **MetalLB / cloud LBs** — load balancer implementations for bare-metal vs. cloud environments

## Exam-Relevant Points
- OpenShift uses **Routes** (not just Ingress) as the primary mechanism for exposing HTTP/HTTPS services externally
- The default Ingress Controller uses **HAProxy**
- Three TLS termination types: **edge**, **passthrough**, **re-encrypt**
- The Ingress Operator runs in `openshift-ingress-operator` namespace; the actual router pods run in `openshift-ingress` namespace
- `oc expose` is the quickest way to create a non-TLS route from an existing service
- Ingress resources are automatically translated into Route objects by OpenShift
- Load balancing strategy can be configured per-route (roundrobin, leastconn, source)
- Wildcard routes and route admission policies are controlled by the IngressController CR

