---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extensions/index
source: sources/en-documentation-openshift_container_platform-417-html-extensions-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:16

## Overview
This is the landing page for the Extensions section of OpenShift Container Platform 4.17 documentation. It covers working with extensions and Operators using Operator Lifecycle Manager (OLM) v1, which is explicitly marked as a **Technology Preview feature only**.

## Key Concepts
- **Extensions** in OCP 4.17 are managed through Operator Lifecycle Manager (OLM) v1
- **OLM v1** is a Technology Preview feature — not GA, not supported for production use
- OLM v1 handles installing, managing, and configuring extensions and Operators
- This is distinct from the stable/GA OLM (v0) that has been the default Operator management system in earlier versions

## Commands and Syntax
No commands or configuration syntax are provided on this index page — the content is split across sub-pages covering installation, management, and configuration of extensions.

## Relationships
- **OLM v0 vs OLM v1**: OLM v1 is the next-generation replacement for the existing OLM, but remains Technology Preview in 4.17
- **Operators**: Extensions are the broader category; Operators are a type of extension managed by OLM
- **Technology Preview**: Subject to Red Hat's Technology Preview support scope — no production SLA, may change or be removed

## Exam-Relevant Points
- OLM v1 is **Technology Preview** in OCP 4.17 — this distinction matters for questions about supported vs. unsupported features
- The term "extensions" is the OLM v1 terminology for what OLM v0 calls "Operators" — know the vocabulary shift
- For production/exam purposes, OLM (v0) remains the standard supported mechanism for Operator lifecycle management in OCP 4.17

