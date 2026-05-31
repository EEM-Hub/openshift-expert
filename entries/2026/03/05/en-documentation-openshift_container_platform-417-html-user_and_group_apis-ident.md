---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/user_and_group_apis/identity-user-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-user_and_group_apis-ident.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:13



## Overview

The Identity resource (`user.openshift.io/v1`) records a successful authentication of a user with an identity provider in OpenShift. It stores information about the authentication source and is associated with a single User object. Multiple identities can reference the same user, enabling authentication from multiple providers. It is a Compatibility level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- An **Identity** represents a successful authentication event linking a user to an identity provider
- Multiple Identity objects can map to a **single User** object (e.g., a user authenticating via both LDAP and GitHub)
- The Identity object stores the **source of authentication** (`providerName`) and the **user's identifier within that provider** (`providerUserName`)
- The `extra` field holds additional provider-specific information using a schema determined by the provider
- Required fields: `providerName`, `providerUserName`, `user`
- The `user` field is an ObjectReference requiring both `Name` and `UID` to be set
- API group: `user.openshift.io/v1`

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/user.openshift.io/v1/identities` | DELETE (collection), GET (list/watch), POST (create) |
| `/apis/user.openshift.io/v1/identities/{name}` | DELETE, GET, PATCH, PUT |
| `/apis/user.openshift.io/v1/watch/identities` | GET (deprecated — use `watch` parameter instead) |
| `/apis/user.openshift.io/v1/watch/identities/{name}` | GET (deprecated — use `watch` + `fieldSelector` instead) |

**Common operations via CLI:**
```bash
# List identities
oc get identities

# Get a specific identity
oc get identity <providerName>:<providerUserName>

# Delete an identity
oc delete identity <identity-name>
```

**Key parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`)

## Relationships

- **User** (`user.openshift.io/v1`): Each Identity references exactly one User via the `user` ObjectReference; a User can have multiple Identities
- **Identity Providers** (OAuth configuration): The `providerName` field corresponds to a configured identity provider (LDAP, HTPasswd, GitHub, etc.) in the OAuth server config
- **Group** (`user.openshift.io/v1`): Users (linked through identities) can be members of Groups for RBAC
- **OAuth**: Identity objects are created as a result of successful OAuth authentication flows

## Exam-Relevant Points

- An Identity requires **both** `providerName` and `providerUserName` — these together uniquely identify an authentication record
- **Multiple identities can map to one user** — this is how multi-provider login works
- The `user` reference must include both **Name and UID**
- Identity is in the `user.openshift.io/v1` API group (not `v1` core)
- The watch endpoints are **deprecated** — the correct approach is to use the `watch` parameter on list operations
- When deleting a user, you may also need to delete associated Identity objects to fully clean up authentication state
- Compatibility level 1 means this API is **stable** and will not change within a major release for at least 12 months

