---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/extensions
source: sources/en-documentation-openshift_container_platform-421-html-extensions.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:39

## Overview
This is the landing page for the Extensions section of OpenShift Container Platform 4.21 documentation. It covers working with extensions (including Operators) using **Operator Lifecycle Manager (OLM) v1**, the next-generation framework for installing, managing, and configuring extensions on OpenShift.

## Key Concepts
- **Extensions** are the broad category for add-on capabilities in OpenShift, with **Operators** being the primary type of extension.
- **OLM v1** is the lifecycle manager used in OCP 4.21 for extensions — this represents a significant evolution from the original OLM (sometimes called "classic OLM" or "OLM v0").
- The terminology shift from "Operators" to "Extensions" signals that OLM v1 is designed to manage a broader set of add-on types beyond just Operators.
- OLM v1 handles the full lifecycle: **installation, management, and configuration** of extensions.

## Commands and Syntax
No specific commands or syntax are provided on this index page. Subpages would contain detailed procedures for:
- Installing extensions
- Managing extension lifecycle
- Configuring extensions and Operators

## Relationships
- **OLM v1** replaces/evolves the classic Operator Lifecycle Manager that has been central to OpenShift since OCP 4.x.
- Connects to the broader **Operator Framework** ecosystem (OperatorHub, catalog sources, bundle format).
- Related to **cluster administration** — extensions modify cluster capabilities.
- The shift to "Extensions" terminology aligns with the upstream **operator-framework/operator-controller** project.

## Exam-Relevant Points
- OCP 4.21 uses **OLM v1** for extension management — know the distinction between OLM v0 (classic) and OLM v1.
- The documentation frames Operators as a subset of **extensions**, not the other way around.
- OLM v1 is the standard mechanism for managing the lifecycle of extensions on OpenShift Container Platform.
- Be aware that OLM v1 introduces different APIs and workflows compared to classic OLM (Subscriptions, CSVs, etc. are replaced by new CRDs).

