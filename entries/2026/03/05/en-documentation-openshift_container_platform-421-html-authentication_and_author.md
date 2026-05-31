---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/authentication_and_authorization
source: sources/en-documentation-openshift_container_platform-421-html-authentication_and_author.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:35

## Overview
This is the landing page for the Authentication and Authorization section of OpenShift Container Platform 4.21 documentation. It covers configuring identity providers for user authentication and implementing role-based access control (RBAC) to secure the cluster.

## Key Concepts
- **Identity Providers**: Pluggable authentication backends that define how users prove their identity to the cluster
- **Role-Based Access Control (RBAC)**: The authorization mechanism that determines what authenticated users and services can do
- **Authentication vs Authorization**: Authentication verifies identity ("who are you?"); authorization enforces permissions ("what can you do?")
- OpenShift separates these concerns — identity providers handle authentication, RBAC handles authorization

## Commands and Syntax
*(This is an index page; specific commands are found in sub-pages. Common related commands include:)*
- `oc login` — authenticate to the cluster
- `oc whoami` — display current authenticated user
- `oc adm policy add-cluster-role-to-user <role> <user>` — grant cluster-level roles
- `oc adm policy add-role-to-user <role> <user> -n <namespace>` — grant namespace-level roles
- Identity providers are configured via the OAuth custom resource on the cluster

## Relationships
- **Identity Providers** (sub-topic): HTPasswd, LDAP, GitHub, GitLab, Google, OpenID Connect, Keystone, Basic Authentication, Request Header
- **RBAC**: Cluster roles, local roles, role bindings, cluster role bindings
- **OAuth**: OpenShift runs an internal OAuth server that integrates with configured identity providers
- **Service Accounts**: Non-human identities used by pods and controllers, also governed by RBAC
- **SCCs (Security Context Constraints)**: Authorization mechanism for pod-level security, related but distinct from RBAC
- **Certificates and TLS**: Underpins secure communication and can be used for authentication

## Exam-Relevant Points
- OpenShift uses an internal **OAuth server** for authentication — identity providers are configured on this server
- The default authentication method after install uses a **kubeadmin** temporary admin account; a real identity provider must be configured for production
- RBAC operates at two levels: **cluster roles** (cluster-wide) and **local/project roles** (namespace-scoped)
- Key default cluster roles: `cluster-admin`, `admin`, `edit`, `view`, `self-provisioner`
- After configuring at least one identity provider, the kubeadmin account should be removed
- Users, Groups, Service Accounts, and system identities are the four types of subjects in RBAC

