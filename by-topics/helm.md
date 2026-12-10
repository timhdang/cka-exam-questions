# Helm Command Handbook — CKA Exam Reference

A practical Helm 3 command reference for Kubernetes administrators and CKA candidates.

**Objective:** Learn the commands and workflows needed to install, inspect, upgrade, debug, and manage Helm releases under exam conditions.

---

# Table of Contents

1. [Helm Fundamentals](#1-helm-fundamentals)
2. [Helm Command Structure](#2-helm-command-structure)
3. [Repository Management](#3-repository-management)
4. [Finding and Inspecting Charts](#4-finding-and-inspecting-charts)
5. [Installing Helm Charts](#5-installing-helm-charts)
6. [Managing Values](#6-managing-values)
7. [Upgrading Releases](#7-upgrading-releases)
8. [Rollback and Release History](#8-rollback-and-release-history)
9. [Inspecting Helm Releases](#9-inspecting-helm-releases)
10. [Uninstalling Releases](#10-uninstalling-releases)
11. [Chart Development and Debugging](#11-chart-development-and-debugging)
12. [Helm Dependencies and Packaging](#12-helm-dependencies-and-packaging)
13. [OCI Registries](#13-oci-registries)
14. [CKA Exam Scenarios](#14-cka-exam-scenarios)
15. [Common Helm Mistakes](#15-common-helm-mistakes)
16. [Final Helm Command Cheat Sheet](#16-final-helm-command-cheat-sheet)

---

# 1. Helm Fundamentals

## What is Helm?

Helm is a Kubernetes package manager.

It packages Kubernetes resources into reusable templates called **Charts**.

| Component | Meaning |
|---|---|
| Chart | Package containing Kubernetes manifests and templates |
| Release | An installed instance of a chart |
| Repository | Location containing Helm charts |
| Values | Configuration used to customize a chart |
| Revision | Version of an installed release |
| `Chart.yaml` | Chart metadata |
| `values.yaml` | Default configuration values |
| `templates/` | Kubernetes resource templates |

## Understand the relationship

```text
Helm Repository
      |
      v
   Helm Chart
      |
      +---- Chart.yaml
      +---- values.yaml
      +---- templates/
      |
      v
 helm install
      |
      v
 Helm Release
      |
      +---- Kubernetes Deployment
      +---- Kubernetes Service
      +---- Kubernetes ConfigMap
      +---- Other resources
```

**Remember:**

- Chart = Package.
- Release = Installed instance.
- Repository = Where charts are stored.
- Values = How you configure the chart.

---

# 2. Helm Command Structure

Most Helm commands follow this pattern:

```bash
helm <command> <release-name> <chart> [flags]
```

Examples:

```bash
helm install my-release bitnami/nginx
helm upgrade my-release bitnami/nginx
helm uninstall my-release
helm rollback my-release 1
```

## Global commands

| Purpose | Command |
|---|---|
| Helm version | `helm version` |
| Helm environment | `helm env` |
| Helm help | `helm help` |
| Command help | `helm install --help` |
| List plugins | `helm plugin list` |

---

# 3. Repository Management

Repositories provide access to Helm charts.

## Add a repository

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

Syntax:

```bash
helm repo add <repo-name> <repo-url>
```

## List repositories

```bash
helm repo list
```

## Update repository information

```bash
helm repo update
```

**Important:** Run this after adding a repository to refresh the local chart index.

## Search repositories

```bash
helm search repo nginx
```

Search with versions:

```bash
helm search repo nginx --versions
```

Search a specific repository:

```bash
helm search repo bitnami/nginx
```

## Remove a repository

```bash
helm repo remove bitnami
```

### Repository Command Memory Table

| Action | Command |
|---|---|
| Add | `helm repo add` |
| List | `helm repo list` |
| Update | `helm repo update` |
| Search | `helm search repo` |
| Remove | `helm repo remove` |

**Memory trick:** Add → Update → Search → Install.

---

# 4. Finding and Inspecting Charts

Before installing a chart, inspect its metadata and default values.

## Search Helm Hub

```bash
helm search hub nginx
```

Search Helm repositories already configured locally:

```bash
helm search repo nginx
```

**Difference:**

- `helm search hub`: Searches Artifact Hub.
- `helm search repo`: Searches locally configured repositories.

## Show chart information

```bash
helm show chart bitnami/nginx
```

## Show default values

```bash
helm show values bitnami/nginx
```

## Show README

```bash
helm show readme bitnami/nginx
```

## Show all chart information

```bash
helm show all bitnami/nginx
```

## Download a chart without installing it

```bash
helm pull bitnami/nginx
```

Download and extract:

```bash
helm pull bitnami/nginx --untar
```

Specify a version:

```bash
helm pull bitnami/nginx --version 18.3.5
```

---

# 5. Installing Helm Charts

## Basic installation

```bash
helm install my-release bitnami/nginx
```

Syntax:

```bash
helm install <release-name> <chart>
```

## Install in a specific namespace

```bash
helm install my-release bitnami/nginx \
  --namespace web
```

## Create namespace automatically

```bash
helm install my-release bitnami/nginx \
  --namespace web \
  --create-namespace
```

## Install with a specific chart version

```bash
helm install my-release bitnami/nginx \
  --version 18.3.5
```

## Install using a custom values file

```bash
helm install my-release bitnami/nginx \
  -f custom-values.yaml
```

Equivalent:

```bash
helm install my-release bitnami/nginx \
  --values custom-values.yaml
```

## Install with inline values

```bash
helm install my-release bitnami/nginx \
  --set replicaCount=3
```

Multiple values:

```bash
helm install my-release bitnami/nginx \
  --set replicaCount=3 \
  --set service.type=NodePort
```

## Install and wait for resources

```bash
helm install my-release bitnami/nginx \
  --wait \
  --timeout 5m
```

## Dry-run installation

```bash
helm install my-release bitnami/nginx \
  --dry-run \
  --debug
```

**Remember:** Dry-run renders and validates the installation process without creating the release resources in the cluster.

---

# 6. Managing Values

Values customize chart templates.

## Default values

```bash
helm show values bitnami/nginx
```

## Install using values.yaml

```bash
helm install my-release bitnami/nginx \
  -f values.yaml
```

## Override individual values

```bash
helm install my-release bitnami/nginx \
  --set replicaCount=3
```

## Override nested values

```bash
helm install my-release bitnami/nginx \
  --set service.type=NodePort
```

## Override string values

```bash
helm install my-release bitnami/nginx \
  --set-string image.tag=1.25
```

## Use multiple values files

```bash
helm install my-release bitnami/nginx \
  -f values.yaml \
  -f production.yaml
```

**Important:** When multiple values files are supplied, later files take precedence over earlier files for conflicting keys.

## Get user-supplied values

```bash
helm get values my-release -n web
```

## Get all computed values

```bash
helm get values my-release -n web --all
```

## Important values precedence

From lowest to highest priority:

1. Chart default `values.yaml`.
2. Parent chart values.
3. User-supplied values files (`-f`).
4. Command-line overrides (`--set`).

When multiple files or overrides are provided, later conflicting values win.

---

# 7. Upgrading Releases

## Basic upgrade

```bash
helm upgrade my-release bitnami/nginx
```

Syntax:

```bash
helm upgrade <release-name> <chart>
```

## Upgrade with a values file

```bash
helm upgrade my-release bitnami/nginx \
  -f production.yaml
```

## Upgrade with inline values

```bash
helm upgrade my-release bitnami/nginx \
  --set replicaCount=5
```

## Upgrade and install if release does not exist

**One of the most important Helm commands:**

```bash
helm upgrade --install my-release bitnami/nginx
```

This means:

- If release exists → Upgrade.
- If release does not exist → Install.

## Upgrade in a specific namespace

```bash
helm upgrade --install my-release bitnami/nginx \
  -n web \
  --create-namespace
```

## Reuse previously supplied values

```bash
helm upgrade my-release bitnami/nginx \
  --reuse-values \
  --set replicaCount=5
```

## Reset values to chart defaults

```bash
helm upgrade my-release bitnami/nginx \
  --reset-values
```

## Upgrade and wait

```bash
helm upgrade my-release bitnami/nginx \
  --wait \
  --timeout 5m
```

### Important: `--reuse-values` vs `--reset-values`

| Flag | Behavior |
|---|---|
| `--reuse-values` | Reuses the previous release's values and merges new overrides |
| `--reset-values` | Starts with the chart's default values and applies new overrides |
| `--reset-then-reuse-values` | Starts from chart defaults, merges previous values, then applies new overrides |

**Exam tip:** If you need to preserve existing custom values while changing one setting, consider `--reuse-values`.

---

# 8. Rollback and Release History

Helm tracks release revisions.

Every successful upgrade creates a new revision.

## View release history

```bash
helm history my-release
```

Specific namespace:

```bash
helm history my-release -n web
```

Example:

```text
REVISION    STATUS       CHART
1           superseded   nginx-1.0.0
2           superseded   nginx-1.1.0
3           deployed     nginx-1.2.0
```

## Rollback to previous revision

```bash
helm rollback my-release 2
```

## Rollback in a namespace

```bash
helm rollback my-release 2 -n web
```

## Rollback and wait

```bash
helm rollback my-release 2 \
  -n web \
  --wait
```

## Rollback to the previous revision

Identify the previous revision using `helm history`, then specify its revision number.

**Important:** A rollback creates a new revision. It does not delete the newer revision history.

Example:

```text
Revision 1: Install
Revision 2: Upgrade
Revision 3: Upgrade
Revision 4: Rollback to revision 1
```

---

# 9. Inspecting Helm Releases

## List releases in the current namespace

```bash
helm list
```

## List releases in a specific namespace

```bash
helm list -n web
```

## List releases across all namespaces

```bash
helm list -A
```

## List all release states

```bash
helm list -A --all
```

## Get release status

```bash
helm status my-release
```

## Get release status in a namespace

```bash
helm status my-release -n web
```

## Get release values

```bash
helm get values my-release -n web
```

## Get all computed values

```bash
helm get values my-release -n web --all
```

## Get generated Kubernetes manifests

```bash
helm get manifest my-release -n web
```

## Get release hooks

```bash
helm get hooks my-release -n web
```

## Get release notes

```bash
helm get notes my-release -n web
```

### Inspection Command Memory Table

| Purpose | Command |
|---|---|
| List releases | `helm list` |
| List all namespaces | `helm list -A` |
| Release status | `helm status` |
| Release history | `helm history` |
| Release values | `helm get values` |
| Generated manifests | `helm get manifest` |
| Release hooks | `helm get hooks` |
| Release notes | `helm get notes` |

---

# 10. Uninstalling Releases

## Uninstall a release

```bash
helm uninstall my-release
```

## Uninstall in a namespace

```bash
helm uninstall my-release -n web
```

## Keep release history

```bash
helm uninstall my-release \
  -n web \
  --keep-history
```

**Important:**

- `helm uninstall` removes the release and its managed resources.
- `--keep-history` retains release history.
- Without `--keep-history`, the release history is removed.

---

# 11. Chart Development and Debugging

These commands are particularly useful when working with custom Helm charts.

## Create a new chart

```bash
helm create my-chart
```

Generated structure:

```text
my-chart/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    ├── hpa.yaml
    └── _helpers.tpl
```

## Validate a chart

```bash
helm lint my-chart/
```

## Render templates locally

```bash
helm template my-release my-chart/
```

## Render using custom values

```bash
helm template my-release my-chart/ \
  -f values.yaml
```

## Render with inline values

```bash
helm template my-release my-chart/ \
  --set replicaCount=3
```

## Render for a specific Kubernetes version

```bash
helm template my-release my-chart/ \
  --kube-version 1.35.0
```

## Debug installation

```bash
helm install my-release my-chart/ \
  --dry-run \
  --debug
```

## Validate a chart before installing

```bash
helm lint my-chart/

helm template my-release my-chart/ \
  --debug
```

### Difference: `helm template` vs `helm install --dry-run`

| Command | Purpose |
|---|---|
| `helm template` | Renders Kubernetes YAML locally |
| `helm install --dry-run --debug` | Simulates an installation and displays rendered resources and release information |

**Remember:** Neither command performs a normal installation.

---

# 12. Helm Dependencies and Packaging

## Download chart dependencies

```bash
helm dependency update my-chart/
```

## Build chart dependencies from Chart.lock

```bash
helm dependency build my-chart/
```

## List chart dependencies

```bash
helm dependency list my-chart/
```

## Package a chart

```bash
helm package my-chart/
```

Output:

```text
my-chart-0.1.0.tgz
```

## Install a local chart

```bash
helm install my-release ./my-chart/
```

## Install a packaged chart

```bash
helm install my-release ./my-chart-0.1.0.tgz
```

## Generate repository index

```bash
helm repo index .
```

---

# 13. OCI Registries

Helm also supports OCI-based chart registries.

## Login to an OCI registry

```bash
helm registry login registry.example.com
```

## Pull an OCI chart

```bash
helm pull oci://registry.example.com/charts/my-chart \
  --version 1.0.0
```

## Install an OCI chart

```bash
helm install my-release \
  oci://registry.example.com/charts/my-chart \
  --version 1.0.0
```

## Push a chart to an OCI registry

```bash
helm package my-chart/

helm push my-chart-0.1.0.tgz \
  oci://registry.example.com/charts
```

---

# 14. CKA Exam Scenarios

Practice these tasks without looking at the command reference.

## Scenario 1 — Install Argo CD Using Helm

**Requirements:**

1. Add the Argo CD Helm repository.
2. Update repository information.
3. Create namespace
