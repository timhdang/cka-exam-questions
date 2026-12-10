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

14. CKA Exam Scenarios

Practice these tasks without looking at the command reference.

Scenario 1 — Install Argo CD Using Helm

Requirements:

Add the Argo CD Helm repository.

Update repository information.

Create namespace argocd.

Install the chart as release argo-cd.

Skip CRDs during installation.

Hints:

helm repo add

helm repo update

helm install

--namespace

--create-namespace

--skip-crds

Scenario 2 — Find a Chart's Default Values

You need to identify the default values for an NGINX chart.

Requirements:

Search for the chart.

Display its default values.

Identify the replica count.

Identify the Service type.

Hints:

helm search repo

helm show values

Scenario 3 — Upgrade an Existing Release

You have an installed release:

Release: my-nginx
Namespace: web

Requirements:

Upgrade the release.

Set replica count to 3.

Preserve previously configured custom values.

Wait for the upgrade to complete.

Hints:

helm upgrade

--reuse-values

--set

--wait

Scenario 4 — Rollback a Failed Upgrade

Your release has three revisions.

REVISION    STATUS
1           superseded
2           superseded
3           deployed

Revision 3 contains a broken configuration.

Requirements:

Inspect release history.

Roll back to revision 2.

Verify the release status.

Confirm the new revision.

Hints:

helm history

helm rollback

helm status

Scenario 5 — Inspect an Existing Release

You are given:

Release: my-app
Namespace: production

Requirements:

Display release status.

Display user-supplied values.

Display all computed values.

Display generated Kubernetes manifests.

Display release history.

Hints:

helm status

helm get values

helm get manifest

helm history

Scenario 6 — Render a Chart Without Installing It

You have a local chart:

/course/nginx/

Requirements:

Render all Kubernetes manifests.

Set replica count to 4.

Save the rendered YAML to /tmp/nginx-rendered.yaml.

Validate the chart.

Hints:

helm template

--set

--output-dir (optional)

Shell redirection (>)

helm lint

Example target command pattern:

helm template my-nginx /course/nginx/ \
  --set replicaCount=4 \
  > /tmp/nginx-rendered.yaml

Scenario 7 — Install a Chart in a Specific Namespace

Requirements:

Install a chart called nginx.

Name the release web-server.

Namespace: web.

Create the namespace if it does not exist.

Set the Service type to NodePort.

Hints:

helm install

--namespace

--create-namespace

--set

15. Common Helm Mistakes

Mistake

Correct approach

Forgetting to update repository information

Run helm repo update

Confusing chart name with release name

Release name is the installed instance name

Installing into the wrong namespace

Specify -n <namespace>

Losing custom values during upgrade

Consider --reuse-values

Upgrading without inspecting changes

Use helm diff if the diff plugin is installed, or helm template

Using helm search repo without adding a repository

Add the repository first

Confusing chart version with application version

Inspect helm show chart

Assuming rollback deletes newer history

Rollback creates another revision

Assuming helm template installs resources

It only renders YAML

Assuming uninstall always retains history

Use --keep-history

Important: Chart Version vs App Version

Inside Chart.yaml:

apiVersion: v2
name: nginx
version: 1.2.0
appVersion: "1.25.0"

Field

Meaning

version

Helm chart version

appVersion

Application version packaged by the chart

Remember: helm install --version selects the chart version, not the application version.

Important: Helm and CRDs

Helm handles CRDs differently from ordinary chart templates.

CRDs placed in the chart's crds/ directory are installed before templates.

Helm does not upgrade existing CRDs in this directory.

Helm does not delete these CRDs during uninstall.

--skip-crds skips installing CRDs during installation.

16. Final Helm Command Cheat Sheet

The commands worth memorizing for the CKA exam.

Repository

Purpose

Command

Add repository

helm repo add <name> <url>

List repositories

helm repo list

Update repositories

helm repo update

Search charts

helm search repo <keyword>

Search Artifact Hub

helm search hub <keyword>

Remove repository

helm repo remove <name>

Chart Inspection

Purpose

Command

Show chart metadata

helm show chart <chart>

Show default values

helm show values <chart>

Show README

helm show readme <chart>

Show all chart information

helm show all <chart>

Download chart

helm pull <chart>

Installation

Purpose

Command

Install

helm install <release> <chart>

Install in namespace

helm install <release> <chart> -n <ns>

Create namespace

helm install <release> <chart> -n <ns> --create-namespace

Install with values

helm install <release> <chart> -f values.yaml

Install with override

helm install <release> <chart> --set key=value

Dry run

helm install <release> <chart> --dry-run --debug

Skip CRDs

helm install <release> <chart> --skip-crds

Upgrade

Purpose

Command

Upgrade

helm upgrade <release> <chart>

Upgrade or install

helm upgrade --install <release> <chart>

Upgrade with values

helm upgrade <release> <chart> -f values.yaml

Upgrade with override

helm upgrade <release> <chart> --set key=value

Preserve old values

helm upgrade <release> <chart> --reuse-values

Wait for completion

helm upgrade <release> <chart> --wait

Release Management

Purpose

Command

List releases

helm list

List all namespaces

helm list -A

Release status

helm status <release>

Release history

helm history <release>

Rollback

helm rollback <release> <revision>

Uninstall

helm uninstall <release>

Keep history

helm uninstall <release> --keep-history

Release Inspection

Purpose

Command

Get values

helm get values <release>

Get all values

helm get values <release> --all

Get manifest

helm get manifest <release>

Get hooks

helm get hooks <release>

Get notes

helm get notes <release>

Chart Development

Purpose

Command

Create chart

helm create <chart>

Validate chart

helm lint <chart>

Render templates

helm template <release> <chart>

Package chart

helm package <chart>

Update dependencies

helm dependency update <chart>

Build dependencies

helm dependency build <chart>

List dependencies

helm dependency list <chart>

Recommended Memorization Strategy

Learn Helm in six command groups:

Group

Commands to memorize

Repository

add, list, update, search

Chart

show, pull, template, lint

Install

install, --set, -f, --namespace

Upgrade

upgrade, --install, --reuse-values, --wait

Inspect

list, status, history, get

Recovery

rollback, uninstall

The 10 Commands I Would Memorize First

# 1. Add repository
helm repo add <name> <url>

# 2. Update repositories
helm repo update

# 3. Search charts
helm search repo <keyword>

# 4. Inspect default values
helm show values <chart>

# 5. Install chart
helm install <release> <chart> -n <ns> --create-namespace

# 6. Install or upgrade
helm upgrade --install <release> <chart> -n <ns>

# 7. List all releases
helm list -A

# 8. Inspect release
helm status <release> -n <ns>

# 9. Inspect history
helm history <release> -n <ns>

# 10. Rollback
helm rollback <release> <revision> -n <ns>

Final exam mindset: Repository → Search → Show Values → Install → Inspect → Upgrade → History → Rollback.

If you understand this lifecycle and can execute these commands without looking them up, you have the core Helm command knowledge needed for CKA-style tasks.
