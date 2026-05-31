---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/creating-applications
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-cre.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:33

## Overview
This page covers OpenShift Container Platform templates — a mechanism for defining, parameterizing, and instantiating sets of Kubernetes/OpenShift objects. It explains how to upload, use, modify, and write templates, including parameter handling, labels, descriptions, and exposing templates in the service catalog via the Template Service Broker.

## Key Concepts
- A **template** describes a parameterized set of objects (services, build configs, deployment configs, etc.) that OCP can create
- Templates can be uploaded to a **project** or to the **global `openshift` project** for cluster-wide availability
- Templates support **parameters** with default values, descriptions, and auto-generation via regex-like expressions (`generate: expression`, `from: '[A-Z0-9]{8}'`)
- Parameters can be **required** (`required: true`) — processing fails if not supplied and no default/generator exists
- Template **labels** are applied to every object created from the template; labels support parameter expansion on both keys and values
- The **`message` field** displays instructional text after instantiation, supporting parameter substitution
- **Quick start templates** are pre-built examples (Rails, Django, Node.js, CakePHP, Dancer) that reference public GitHub repos
- Quick start database templates use **ephemeral storage** by default — data is lost on pod restart
- Image streams must have the `builder` tag in annotations to appear as builder images in the web console
- The **Template Service Broker** (TSB) exposes templates from the `openshift` project as services in the service catalog (deprecated in OCP 4.x but still documented)
- Templates can expose **infrastructure objects** (routes, services) via annotations like `expose` and `expose-with-route`

## Commands and Syntax

**Upload a template:**
```bash
oc create -f <filename>
oc create -f <filename> -n <project>
```

**Process a template (generate object list):**
```bash
oc process -f <filename>
oc process <template_name>
```

**Process and create objects in one step:**
```bash
oc process -f <filename> | oc create -f -
```

**Add labels during processing:**
```bash
oc process -f <filename> -l name=otherLabel
```

**List template parameters:**
```bash
oc process --parameters -f <filename>
oc process --parameters -n openshift <template_name>
```

**Override parameters:**
```bash
oc process -f my-rails-postgresql -p POSTGRESQL_USER=bob -p POSTGRESQL_DATABASE=mydatabase
```

**Use a parameter file:**
```bash
oc process -f my-rails-postgresql --param-file=postgres.env
```

**Read params from stdin:**
```bash
sed s/bob/alice/ postgres.env | oc process -f my-rails-postgresql --param-file=-
```

**List available quick start templates:**
```bash
oc get templates -n openshift
```

**Edit an uploaded template:**
```bash
oc edit template <template>
```

**Template YAML structure (key fields):**
```yaml
apiVersion: template.openshift.io/v1
kind: Template
metadata:
  name: redis-template
  annotations:
    description: "Description"
    iconClass: "icon-redis"
    tags: "database,nosql"
objects:
- apiVersion: v1
  kind: Pod
  metadata:
    name: redis-master
  spec:
    containers:
    - env:
      - name: REDIS_PASSWORD
        value: ${REDIS_PASSWORD}
      image: dockerfile/redis
      name: master
parameters:
- description: Password used for Redis authentication
  from: '[A-Z0-9]{8}'
  generate: expression
  name: REDIS_PASSWORD
labels:
  redis: master
message: "Your password is ${REDIS_PASSWORD}"
```

**Parameter definition with `required`:**
```yaml
parameters:
- name: NAMESPACE
  required: true          # Fails if not provided and no default/generator
- name: SECRET
  generate: expression
  from: '[A-Z0-9]{8}'    # Auto-generated if not overridden
```

## Relationships
- **Build Configurations & Deployment Configs**: Templates typically bundle these together with services and routes to define a complete application
- **Image Streams**: Builder images referenced by templates must have `tags: "builder"` in annotations to appear in the web console catalog
- **Projects/Namespaces**: Templates are scoped to a project; the global `openshift` project holds cluster-wide templates
- **Service Catalog / Template Service Broker**: The TSB advertises templates from the `openshift` namespace as provisionable services (deprecated but exam-relevant)
- **Labels and Selectors**: Template-level labels propagate to all created objects, enabling management and grouping

## Exam-Relevant Points
- `oc process -f <file> | oc create -f -` is the standard pattern for creating objects from a template file
- `oc process --parameters` lists overridable parameters — know this command
- Parameters with `generate: expression` and `from:` produce auto-generated values (e.g., passwords)
- `required: true` on a parameter causes template processing to fail if no value is supplied
- Templates are uploaded with `oc create -f`, not `oc apply` in this context
- The `-p KEY=VALUE` flag overrides parameters; `--param-file=` reads from a file
- Default quick start templates live in the `openshift` project: `oc get templates -n openshift`
- Quick start database templates use **ephemeral storage** — not suitable for production
- The `message` field supports parameter substitution and displays post-instantiation instructions
- Template labels apply to **all** objects created from the template
- The `builder` annotation tag controls whether an image stream appears in the Developer Catalog

