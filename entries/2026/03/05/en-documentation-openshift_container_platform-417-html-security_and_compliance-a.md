---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/allowing-javascript-based-access-api-server
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-a.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:44

## Overview
This page describes how to configure OpenShift Container Platform to allow JavaScript applications hosted on additional domains to make cross-origin requests (CORS) to the API server and OAuth server. By default, only the web console is permitted to send requests to the API server.

## Key Concepts
- **CORS (Cross-Origin Resource Sharing)**: By default, OCP restricts which origins can make JavaScript requests to the API server
- **Default behavior**: Only the web console hostname is allowed to send requests to the API server
- **`additionalCORSAllowedOrigins`**: A field on the `APIServer` cluster config resource that accepts a list of Golang regular expressions matching allowed origins
- The setting applies to both the **API server** and the **OAuth server**
- Hostnames are matched against CORS headers from incoming HTTP requests

## Commands and Syntax

**Edit the APIServer config resource:**
```bash
oc edit apiserver.config.openshift.io cluster
```

**Add allowed origins (Golang regex format):**
```yaml
spec:
  additionalCORSAllowedOrigins:
  - (?i)//my\.subdomain\.domain\.com(:|\z)
```

**Regex syntax breakdown:**
| Pattern | Meaning |
|---------|---------|
| `(?i)` | Case-insensitive matching |
| `//` | Pins to domain start (matches after `http:` or `https:`) |
| `\.` | Escaped dot (literal `.`) |
| `(:|\z)` | Matches end of domain (`\z`) or port separator (`:`) |

## Relationships
- **APIServer resource** (`apiserver.config.openshift.io/cluster`): The cluster-scoped configuration object modified here; same resource used for other API server settings (TLS, audit, encryption)
- **OAuth server**: Also governed by this CORS setting
- **Web console**: The default allowed origin; this procedure adds *additional* origins beyond it
- **RBAC / Authentication**: Requires `cluster-admin` role to modify

## Exam-Relevant Points
- The resource to edit is `apiserver.config.openshift.io cluster` (not `kubeapiserver`)
- The field name is `spec.additionalCORSAllowedOrigins` (plural, list of regex strings)
- Values are **Golang regular expressions**, not simple hostnames
- Requires **cluster-admin** privileges
- Changes take effect after saving (no restart command needed — the operator reconciles)

