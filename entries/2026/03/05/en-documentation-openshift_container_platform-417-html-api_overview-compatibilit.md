---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/api_overview/compatibility-guidelines
source: sources/en-documentation-openshift_container_platform-417-html-api_overview-compatibilit.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:19

## Overview
This page defines Red Hat's API compatibility guidelines for OpenShift Container Platform, covering how APIs are maintained across releases, what exceptions exist, and key terminology around release types and support tiers. It is essential reading for understanding what is and isn't guaranteed to remain stable between OCP versions.

## Key Concepts

- **Forward compatibility only**: Applications built for OCP 4.14 are not guaranteed to work on 4.13 — they must run on an environment as new or newer than the one they target.
- **No direct etcd access**: All etcd operations must go through the API server or documented backup/restore procedures.
- **`unsupported<FieldName>` prefix**: API fields with this prefix have zero compatibility guarantees across or within releases.
- **Undocumented annotations**: Usage of annotations not explicitly mentioned in product docs is not assured across minor releases.
- **RHCOS filesystem modifications**: Not preserved across minor releases unless made through a supported Operator (MCO, Node Tuning Operator).
- **Cloud infrastructure modifications**: Not preserved unless made through a public product interface or documented supported configuration.
- **Functional defaults may differ**: A fresh install of version X may have different defaults than a cluster upgraded to version X from an earlier version.
- **API availability varies by topology**: Not all APIs are present in every installation topology (e.g., some topologies may restrict or omit certain APIs).
- **z-stream releases never break API/AOE compatibility** except for critical security issues.
- **EUS deprecation policy**: Deprecation is defined across minor releases, not EUS releases — EUS users may need to respond to deprecations when migrating between EUS versions by upgrading through each minor release sequentially.

## Commands and Syntax

No specific CLI commands on this page. The guidelines are policy-oriented, not procedural.

## Relationships

- **Machine Config Operator / Node Tuning Operator**: The supported interfaces for host OS modifications on RHCOS.
- **RHEL compatibility guidelines**: OCP inherits and extends RHEL ABI compatibility principles (avoid `proc`/`sys`/`debug` filesystems, `ioctls`, direct `cgroups` interaction).
- **API tiers**: References a tiered support model (defined elsewhere) that determines compatibility guarantees per API.
- **Cloud provider integrations**: Dynamic volume provisioning, service load balancers, pod workload identity, and compute management are integration points subject to both OCP and cloud vendor compatibility windows.
- **Developer Preview vs Technology Preview**: Two distinct pre-GA support levels — Developer Preview is unsupported and opt-in (may render cluster unsupportable); Technology Preview is partially supported but not production-ready.

## Exam-Relevant Points

- **Release versioning**: In `4.13.2` → 4 = major, 13 = minor, 2 = z-stream.
- **z-stream = no breaking changes** (except critical security).
- **AOE definition**: Containerized environment sharing the host kernel but isolated from host OS libraries/binaries. Does not include CNI plugin selection or admission hooks.
- **EUS**: Extended User Support — extended support window for critical fixes on select minor releases; upgrade path requires sequential minor release adoption.
- **Developer Preview**: Opt-in, unsupported, may render cluster unsupportable, can be removed at any time.
- **Technology Preview**: Opt-in, not fully supported, not for production use, provides early access to upcoming features.
- **Never depend on**: specific kernel versions, `proc`/`sys`/`debug` filesystems, direct `cgroups` interaction, `ioctls`, `unsupported`-prefixed fields, undocumented annotations, or system package config files.
- **Always use**: published client libraries, Operator-provided APIs over direct config file modification, API server for all cluster state access.

