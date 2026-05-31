---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/user_and_group_apis/useridentitymapping-user-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-user_and_group_apis-useri.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:14



## Overview
The UserIdentityMapping resource (`user.openshift.io/v1`) maps a User object to an Identity object in OpenShift. It is the binding that connects an authenticated identity (from an identity provider) to an OpenShift user account. This is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **UserIdentityMapping** is the glue between a `User` and an `Identity` resource — it defines which identity belongs to which user
- The resource has two key references: `user` (ObjectReference to a User) and `identity` (ObjectReference to an Identity)
- Standard Kubernetes object structure: `apiVersion`, `kind`, `metadata`, plus the two references
- API group: `user.openshift.io/v1`
- Compatibility Level 1 — stable API contract

## Commands and Syntax
**API Endpoints:**

| Method | Endpoint | Action |
|--------|----------|--------|
| `POST` | `/apis/user.openshift.io/v1/useridentitymappings` | Create a mapping |
| `GET` | `/apis/user.openshift.io/v1/useridentitymappings/{name}` | Read a specific mapping |
| `PUT` | `/apis/user.openshift.io/v1/useridentitymappings/{name}` | Replace a mapping |
| `PATCH` | `/apis/user.openshift.io/v1/useridentitymappings/{name}` | Partially update a mapping |
| `DELETE` | `/apis/user.openshift.io/v1/useridentitymappings/{name}` | Delete a mapping |

**Query parameters:** `dryRun` (set to `All` for dry-run) and `fieldValidation` (`Ignore`, `Warn`, or `Strict`) are supported on mutating operations.

**Note:** There is no `LIST` endpoint — you cannot list all UserIdentityMappings directly.

## Relationships
- **User** (`user.openshift.io/v1`): The user account side of the mapping
- **Identity** (`user.openshift.io/v1`): The identity provider side of the mapping; represents a specific identity from a configured identity provider (e.g., LDAP, HTPasswd, GitHub)
- **Identity Providers (OAuth)**: Identity providers create Identity objects during authentication; UserIdentityMappings connect those to User objects
- **Group**: Users referenced by mappings can also be members of Group objects for RBAC

## Exam-Relevant Points
- UserIdentityMapping maps a **User** to an **Identity** — know this relationship
- The API group is `user.openshift.io/v1`, not core Kubernetes
- There is **no LIST operation** on UserIdentityMappings (unlike most resources)
- A single user can have multiple identities (from different identity providers), each requiring its own UserIdentityMapping
- This is how OpenShift resolves "which user account does this login correspond to?" after authentication
- `fieldValidation` defaults changed at Kubernetes v1.23: prior to v1.23 defaults to `Ignore`, v1.23+ defaults to `Warn`

