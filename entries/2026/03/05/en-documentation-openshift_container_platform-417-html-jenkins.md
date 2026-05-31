---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/jenkins
source: sources/en-documentation-openshift_container_platform-417-html-jenkins.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:57

## Overview
This is the top-level landing page for the Jenkins section of OpenShift Container Platform 4.17 documentation. It serves as an index page for Jenkins-related topics in OCP and contains no substantive technical content itself — only navigation structure and metadata.

## Key Concepts
- Jenkins is a recognized component within the OpenShift Container Platform ecosystem, significant enough to have its own top-level documentation section.
- The Jenkins documentation applies to OCP 4.17 (and is available across many versions from 3.0 through 4.21).
- Jenkins integration with OpenShift is maintained by the Red Hat OpenShift Documentation Team.

## Commands and Syntax
No commands or configuration syntax are present on this landing page.

## Relationships
- **OpenShift Container Platform**: Jenkins is documented as a first-class integration within OCP.
- **CI/CD Pipelines**: Jenkins historically served as the default CI/CD engine in OpenShift (OpenShift Pipelines / Tekton is the newer replacement).
- **OpenShift Jenkins images**: OCP provides curated Jenkins container images and plugins (Jenkins agent images, the OpenShift Jenkins sync plugin, etc.).
- **Builds**: Jenkins pipelines were the original `JenkinsPipeline` build strategy in OCP before Tekton/Pipelines became the recommended approach.

## Exam-Relevant Points
- Jenkins has its own dedicated section in OCP documentation, indicating it remains a supported (though increasingly deprecated) CI/CD option.
- Candidates should know that OpenShift historically shipped Jenkins integration but that **OpenShift Pipelines (Tekton)** is the strategic replacement.
- Jenkins availability spans OCP versions 3.x through 4.x, reflecting its long-standing role in the platform.
- The Jenkins functionality in OCP is provided via container images and operators, not as a built-in platform component in newer versions.

