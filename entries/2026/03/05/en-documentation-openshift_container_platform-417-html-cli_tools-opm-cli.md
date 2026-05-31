---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/opm-cli
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-opm-cli.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:42

## Overview
The `opm` CLI is a tool provided by the Operator Framework for creating and maintaining catalogs of Operators using the Operator bundle format. It produces container images containing a database of pointers to Operator manifest content, which can be stored in registries and referenced by OLM via `CatalogSource` objects to install and update Operators on OpenShift clusters.

## Key Concepts
- **opm** is specifically for managing Operator catalogs — not for installing Operators directly
- A **catalog** is a container image containing a queryable database of Operator bundle references
- OLM polls catalog images at regular intervals via `CatalogSource` objects to detect updates
- **File-based catalog (FBC)** is the current default format (since OCP 4.11)
- **SQLite-based catalog format is deprecated** — still supported but will be removed in a future release
- The `opm` CLI is **not forward compatible**: the version used to generate catalog content must be ≤ the version used to serve it
- Red Hat-provided catalogs for OCP 4.6–4.10 used SQLite; OCP 4.11+ uses file-based catalog
- Many SQLite-oriented subcommands (`opm index prune`, etc.) do **not** work with file-based catalogs
- Prerequisites for RHEL 9: `podman` 1.9.3+ (2.0+ recommended) and `glibc` 2.28+

## Commands and Syntax

| Command | Purpose |
|---------|---------|
| `opm generate dockerfile <dcRootDir>` | Generate a Dockerfile for a declarative config index |
| `opm index add` | Add Operator bundles to a (SQLite) index |
| `opm index prune` | Prune index to only specified packages (SQLite only) |
| `opm index prune-stranded` | Remove bundles not associated with an image (SQLite only) |
| `opm index rm` | Delete an Operator from an index (SQLite only) |
| `opm init <package_name>` | Generate an `olm.package` declarative config blob |
| `opm migrate <index_ref> <output_dir>` | Migrate SQLite index to file-based catalog |
| `opm render <source>` | Generate declarative config from index/bundle images or SQLite files |
| `opm serve <source_path>` | Serve declarative configs via gRPC (default port 50051) |
| `opm validate <directory>` | Validate declarative config JSON files |

**Key flags:**
- `--skip-tls-verify` — skip TLS for registries
- `--use-http` — use plain HTTP for registries
- `-i, --binary-image` — for `generate dockerfile`, use `registry.redhat.io/openshift4/ose-operator-registry-rhel9:v4.17` for official Red Hat builds
- `opm index add --mode` — graph update modes: `replaces` (default), `semver`, `semver-skippatch`
- `opm serve --cache-only` — sync cache and exit without serving

**Installation:**
```bash
# Download from mirror.openshift.com, unpack, and move to PATH
tar xvf <file>
sudo mv ./opm /usr/local/bin/
opm version
```

## Relationships
- **OLM / CatalogSource**: opm builds catalog images that OLM references via `CatalogSource` objects
- **Operator SDK**: Used to create bundle images that opm then assembles into catalogs
- **Operator bundle format**: opm operates on bundles packaged in the Operator Framework bundle format
- **Disconnected installs**: opm catalogs are relevant when mirroring images with `oc-mirror`
- **File-based catalogs vs SQLite**: `opm migrate` bridges the deprecated SQLite format to the current FBC format

## Exam-Relevant Points
- The SQLite catalog format is **deprecated** — file-based catalog is the current standard (since OCP 4.11)
- `opm` is **not forward compatible** — generating version must be ≤ serving version
- `opm serve` loads config at startup only; runtime changes are **not** reflected
- Default gRPC port for `opm serve` is **50051**
- To build with the official Red Hat image, use `-i registry.redhat.io/openshift4/ose-operator-registry-rhel9:v4.17`
- `opm index` subcommands (add, prune, rm) are for **SQLite format only** — do not work with file-based catalogs
- `opm migrate` converts SQLite → file-based catalog
- `opm render` can accept index images, bundle images, or SQLite files as input
- `opm validate` checks declarative config JSON for correctness
- Graph update modes for `opm index add`: `replaces` (default), `semver`, `semver-skippatch`

