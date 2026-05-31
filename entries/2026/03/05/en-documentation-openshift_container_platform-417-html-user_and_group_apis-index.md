---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/user_and_group_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-user_and_group_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:13

## Overview
This is the reference guide landing page for User and Group API objects in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications for API resources that manage users and groups within an OpenShift cluster.

## Key Concepts
- **User and Group APIs** are a distinct category of OpenShift API objects, separate from other API groups (workloads, networking, etc.)
- These APIs govern **identity, authentication context, and authorization grouping** within the cluster
- Key API resources in this category typically include:
  - **User** — represents a person or service that interacts with the cluster
  - **Identity** — links a User to an authentication provider record
  - **Group** — a collection of users, used for RBAC policy binding
  - **UserIdentityMapping** — maps an Identity to a User object
- These are **OpenShift-specific API objects** (not upstream Kubernetes), found under the `user.openshift.io/v1` API group

## Commands and Syntax
```bash
# List users
oc get users

# List groups
oc get groups

# Describe a specific user
oc describe user <username>

# Add a user to a group
oc adm groups add-users <group-name> <username>

# Create a new group
oc adm groups new <group-name> [<user1> <user2> ...]

# Remove a user from a group
oc adm groups remove-users <group-name> <username>

# View API resource details
oc explain user
oc explain group
```

## Relationships
- **RBAC / ClusterRoleBindings** — Groups and Users are subjects in role bindings; policies are applied to groups for scalable access control
- **Identity Providers** — OAuth/identity provider configuration (HTPasswd, LDAP, OIDC) creates Identity and User objects upon authentication
- **LDAP Sync** — `oc adm groups sync` synchronizes Group membership from external LDAP directories
- **OAuth API** — OAuthClient and token APIs work alongside User/Identity objects to manage authentication sessions
- **Projects/Namespaces** — Users and groups are granted access to projects via rolebindings

## Exam-Relevant Points
- The `user.openshift.io/v1` API group contains User, Identity, Group, and UserIdentityMapping resources
- Groups are the recommended way to manage access at scale rather than binding roles to individual users
- `oc adm groups` commands manage group membership from the CLI
- Users are automatically created when a user first authenticates via a configured identity provider
- LDAP group sync (`oc adm groups sync`) is a common exam topic for integrating external directory services
- A single User can have multiple Identities (one per identity provider)

