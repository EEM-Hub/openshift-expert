---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/user_and_group_apis/group-user-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-user_and_group_apis-group.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:12



## Overview

The Group resource (`user.openshift.io/v1`) represents a referenceable set of Users in OpenShift Container Platform. It is a stable API (compatibility level 1) used to organize users into logical groups for access control and policy purposes. The only required field is `users`, which holds a string array of usernames.

## Key Concepts

- **API Group/Version**: `user.openshift.io/v1` — this is an OpenShift-specific API, not a core Kubernetes resource
- **Kind**: `Group` — represents a collection of users
- **Required field**: `users` (array of strings) — the list of usernames belonging to the group
- **Compatibility level 1**: Stable within a major release for at least 12 months or 3 minor releases
- **Type**: `object` — a cluster-scoped resource (no namespace)
- Groups are the primary mechanism for assigning RBAC policies to multiple users simultaneously

## Commands and Syntax

**CLI usage (oc commands):**
```bash
# Create a group
oc adm groups new <group-name> [<user1> <user2> ...]

# Add users to a group
oc adm groups add-users <group-name> <user1> <user2>

# Remove users from a group
oc adm groups remove-users <group-name> <user1>

# List groups
oc get groups
```

**API endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/user.openshift.io/v1/groups` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/user.openshift.io/v1/groups/{name}` | GET, PUT (replace), PATCH, DELETE |

**Group manifest example:**
```yaml
apiVersion: user.openshift.io/v1
kind: Group
metadata:
  name: my-group
users:
  - user1
  - user2
```

**API parameters of note:**
- `dryRun`: Set to `All` to validate without persisting
- `fieldValidation`: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`

## Relationships

- **Users** (`user.openshift.io/v1`): Groups contain references to User objects; they are complementary resources in the same API group
- **RBAC (RoleBindings/ClusterRoleBindings)**: Groups are referenced as subjects in bindings to grant permissions to all group members at once
- **Identity Providers**: External identity providers (LDAP, etc.) can sync groups automatically via `oc adm groups sync`
- **SCCs (Security Context Constraints)**: Groups can be listed in SCC subjects to grant pod security privileges
- **Projects**: Group-based access can be granted to projects via RoleBindings

## Exam-Relevant Points

- Groups are **cluster-scoped** — they are not namespaced
- The `users` field is **required** and is a simple string array of usernames
- The API group is `user.openshift.io/v1`, not a core Kubernetes API
- Groups are the standard way to manage RBAC for multiple users — bind a role to a group rather than individual users
- LDAP group sync (`oc adm groups sync`) can automatically create and maintain Group objects from external directory services
- Watch endpoints are **deprecated** — use the `watch` parameter on list operations instead

