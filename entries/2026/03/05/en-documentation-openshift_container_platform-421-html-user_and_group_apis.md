---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/user_and_group_apis
source: sources/en-documentation-openshift_container_platform-421-html-user_and_group_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:59

## Overview
This is a reference landing page for the User and Group API objects in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of API resources used to manage users and groups within an OpenShift cluster. The page itself contains minimal content beyond navigation.

## Key Concepts
- OpenShift has dedicated **API objects** for managing users and groups, separate from Kubernetes core RBAC primitives
- User and Group APIs are part of OpenShift's identity and access management layer (the `user.openshift.io` API group)
- Key API resources in this category typically include:
  - **User** — represents a person or service that interacts with the cluster
  - **Identity** — maps an authentication provider identity to an OpenShift User
  - **Group** — a named collection of users, used for applying RBAC policies collectively
  - **UserIdentityMapping** — binds an Identity to a User object

## Commands and Syntax
```bash
# List users
oc get users

# List groups
oc get groups

# Create a group
oc adm groups new <group-name> [<user1> <user2> ...]

# Add a user to a group
oc adm groups add-users <group-name> <username>

# Remove a user from a group
oc adm groups remove-users <group-name> <username>

# View user details
oc get user <username> -o yaml
```

## Relationships
- **Authentication & Identity Providers** — Users and Identities are created through configured identity providers (LDAP, HTPasswd, OpenID Connect, etc.)
- **RBAC** — Groups are referenced in RoleBindings and ClusterRoleBindings to grant permissions collectively
- **OAuth** — The OAuth server creates User and Identity objects upon successful authentication
- **LDAP Sync** — Groups can be synced from external LDAP directories using `oc adm groups sync`
- **Projects** — Users and groups are bound to project access via role bindings

## Exam-Relevant Points
- Users in OpenShift are **not** Kubernetes ServiceAccounts — they are a separate `user.openshift.io/v1` API resource
- The `oc adm groups` commands are the standard way to manage group membership
- Groups enable **bulk RBAC assignment** — binding a role to a group grants it to all members
- Identity objects link external authentication identities to internal User objects (one user can have multiple identities from different providers)
- The `system:authenticated` and `system:unauthenticated` are virtual groups automatically assigned
- LDAP group sync (`oc adm groups sync`) is a key operational task for enterprise identity management

