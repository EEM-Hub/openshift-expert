---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/user_and_group_apis
source: sources/en-documentation-openshift_container_platform-417-html-user_and_group_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:14

## Overview
This is a reference landing page for the OpenShift Container Platform 4.17 User and Group API objects. It serves as an index to the detailed API specifications for managing users and groups within an OCP cluster. The page itself contains minimal content beyond navigation.

## Key Concepts
- **User and Group APIs** are a distinct API category in OpenShift Container Platform, separate from core Kubernetes APIs
- These APIs govern identity, authentication-adjacent objects, and role-based access grouping within the cluster
- OpenShift extends Kubernetes with its own User and Group custom resource types (not native to upstream K8s)
- The APIs are documented as part of the OCP 4.17 API reference, indicating they are versioned with the platform

## Commands and Syntax
No specific commands or syntax are provided on this landing page. Typical interactions with these APIs would use:

```bash
# List users
oc get users

# List groups
oc get groups

# Describe a specific user
oc describe user <username>

# Create a group
oc adm groups new <group-name> [<user1> <user2> ...]

# Add user to group
oc adm groups add-users <group-name> <user>
```

## Relationships
- **Authentication & Identity Providers**: User objects are typically created automatically when users authenticate via configured identity providers (LDAP, HTPasswd, OAuth, etc.)
- **RBAC**: Groups are used with RoleBindings and ClusterRoleBindings to assign permissions collectively
- **OAuth**: The User API ties into OpenShift's OAuth server and OAuthAccessToken / OAuthAuthorizeToken APIs
- **Projects/Namespaces**: Group membership can control project access via RoleBindings
- **LDAP Sync**: Groups can be synced from external LDAP directories using `oc adm groups sync`

## Exam-Relevant Points
- OpenShift has its own **User** and **Group** API objects distinct from Kubernetes ServiceAccounts
- Users in OpenShift are cluster-scoped resources (not namespaced)
- Groups are cluster-scoped and can be referenced in ClusterRoleBindings and namespace-scoped RoleBindings
- The `oc adm groups` command family is the primary CLI for group management
- LDAP group sync is a key operational task for managing group membership at scale
- Understanding the difference between a User (identity representation) and an Identity (provider-specific record) is important

