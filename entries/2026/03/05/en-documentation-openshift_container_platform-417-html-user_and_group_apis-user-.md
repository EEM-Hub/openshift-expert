---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/user_and_group_apis/user-user-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-user_and_group_apis-user-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:13



## Overview

The User resource (`user.openshift.io/v1`) represents an authenticated user in OpenShift Container Platform. Every user who logs in automatically receives a User and an Identity resource. The User object tracks attributes like full name, group memberships, and associated identities. User names are unique and derived from the identity provider, with numeric suffixes appended if collisions occur.

## Key Concepts

- **API Group/Version**: `user.openshift.io/v1` — this is an OpenShift-specific API, not a core Kubernetes resource
- **Automatic creation**: User and Identity resources are created automatically upon first login
- **Username uniqueness**: Usernames must be unique; if a collision occurs with an existing name, a number may be appended based on system configuration
- **Compatibility level 1**: Stable within a major release for at least 12 months or 3 minor releases
- **Required field**: `groups` is the only required field on the User object
- **`groups` field is deprecated**: The `groups` array on User is deprecated; the recommended approach is to create separate Group objects that reference users
- **`identities` field**: Lists the Identity resources associated with the user (a user can have multiple identities from different providers)
- **`fullName`**: Optional string for the user's display name

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods | Purpose |
|----------|---------|---------|
| `/apis/user.openshift.io/v1/users` | GET, POST, DELETE | List/create/delete-collection of Users |
| `/apis/user.openshift.io/v1/users/{name}` | GET, PUT, PATCH, DELETE | CRUD on a specific User |
| `/apis/user.openshift.io/v1/watch/users` | GET | Watch user list (deprecated) |
| `/apis/user.openshift.io/v1/watch/users/{name}` | GET | Watch single user (deprecated) |

**Common parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject on unknowns)

**CLI equivalents:**
```bash
oc get users                    # List all users
oc get user <name> -o yaml      # View a specific user
oc create user <name>           # Create a user
oc delete user <name>           # Delete a user
```

## Relationships

- **Identity** (`user.openshift.io/v1`): Each User has one or more associated Identity resources linking them to identity providers
- **Group** (`user.openshift.io/v1`): Users are members of Groups; the preferred method is Group objects referencing users (not the deprecated `groups` field on User)
- **Identity Providers**: The identity provider configuration determines how usernames are assigned and how User/Identity resources are created
- **RBAC**: Users are bound to Roles/ClusterRoles via RoleBindings and ClusterRoleBindings

## Exam-Relevant Points

- User resources are created **automatically** on first login — administrators do not need to pre-create them (though they can)
- The `groups` field on the User object is **deprecated**; use separate Group objects instead
- Usernames are **unique** and derived from the identity provider value
- The User API is OpenShift-specific (`user.openshift.io/v1`), not part of core Kubernetes
- Administrators can manipulate user attributes directly for tracking purposes
- The watch endpoints are **deprecated** in favor of using the `watch` query parameter on list operations

