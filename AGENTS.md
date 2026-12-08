# AGENTS.md

This file provides guidance to AI coding agents working with this repository.

## What this is

A GitOps mono-repo for a home Kubernetes cluster running on [Talos](https://talos.dev), reconciled by [Flux](https://fluxcd.io) and kept up to date by Renovate. There is no application source code here — everything is declarative YAML (Kubernetes manifests, Helm values, Talos machine config). Changes take effect by being merged to `main` and reconciled by Flux, not by running a build.

## Tooling & commands

Tasks are run through [`mise`](https://mise.jdx.dev), which also manages the toolchain and environment. `mise` exports `KUBECONFIG`, `TALOSCONFIG`, and `FLATE_PATH` (see `.mise/config.toml`), so always run commands through `mise` rather than invoking `kubectl`/`talosctl`/`flate` with ad-hoc env. Tasks live in the `bootstrap/`, `kubernetes/`, and `talos/` `mise.toml` files, wired up as monorepo config roots from `.mise/config.toml`.

```sh
mise tasks ls --all    # all tasks (root, bootstrap, kubernetes, talos)
```

Common cluster operations (`mise run //kubernetes:…`):

- `sync hr|ks|gitrepo|ocirepo|es` — force-reconcile all resources of a Flux kind
- `apply-ks <ns> <ks>` / `delete-ks <ns> <ks>` — render a Flux Kustomization locally (via `flate build ks`) and apply/delete it
- `browse-pvc <ns> <claim>`, `view-secret <ns> <secret>`, `debug-node <node>`

Talos / bootstrap (destructive tasks prompt for confirmation):

- `mise run //talos:apply-node <node>`, `upgrade-node <node>`, `upgrade-k8s <version>`, `reboot-node`, `reset-node`
- `mise run //bootstrap:cluster` — full Talos + Kubernetes bring-up from scratch

### Validation

There is no test suite. Validation = "does Flux render and accept it." Pre-commit hooks come from a remote `lefthook` config (`.lefthook.toml` → home-operations/.github). To check a change locally, render the affected Flux Kustomization with `flate build ks <path>` (what `mise run //kubernetes:render-local-ks` does) and confirm it produces clean YAML before pushing. For Helm chart changes, `helm template` against the pinned chart version is the fastest sanity check.

### Live-system investigation

For runtime, reconciliation, deployment, or incident questions, use the MCP gateway tools before drawing conclusions from repository manifests alone:

- `flux__*` — inspect Flux state, Kubernetes resources, events, logs, and metrics.
- `victoria-logs__*` — query VictoriaLogs for application and controller failures.
- `grafana__*` — inspect dashboards, alerts, and Prometheus datasource queries when available.

Use these read-only tools automatically when relevant. Do not perform cluster mutations unless the user explicitly requests them.

The cluster also hosts MCP servers for its applications and PR workflow — reach for these when the task calls for them (not for cluster investigation):

- `home-assistant__*` — read and control Home Assistant (entities, automations, scripts, dashboards). Treat state changes as mutations: confirm before acting.
- `actual__*` — query and modify the Actual Budget ledger (accounts, transactions, budgets). Treat writes as mutations: confirm before acting.
- `unifi__*` — read and control the UniFi Network controller (clients, devices, firewall/port rules, events). Treat writes as mutations: confirm before acting.

Each MCP server lives next to the app it serves (for example `kubernetes/apps/default/actual/mcp/`). They are aggregated by the Agent Router `MCPRoute`s in `kubernetes/apps/network/agent-router/mcp/` at `https://mcp-ro.housefam.casa/mcp` (read-only tools across all backends) and `https://mcp-rw.housefam.casa/mcp` (mutating tools for Home Assistant, Actual, and UniFi; internal-only; clients send the shared key from the `mcp-gateway` 1Password item as `Authorization: Bearer <key>`); each tool's prefix is its `Backend` name. The write-capable servers (Home Assistant, Actual, UniFi) accept traffic only from the `envoy-internal` pods. The Agent Router controller itself is installed from `kubernetes/apps/network/agent-router/app/` and hooks into Envoy Gateway as an extension.

## Architecture

### App layout

The root Kustomization `kubernetes/flux/cluster/ks.yaml` injects cluster-wide HelmRelease defaults (install/upgrade/rollback behavior, remediation/retries) via `patches`; individual apps do **not** repeat these.

The directory hierarchy is a strict three-level pattern:

```
kubernetes/apps/<namespace>/
├── kustomization.yaml          # namespace + list of ./app/ks.yaml entries + shared components
├── namespace.yaml
└── <app>/
    ├── ks.yaml                 # Flux Kustomization: path, dependsOn, components, postBuild.substitute
    └── app/
        ├── kustomization.yaml  # plain kustomize: lists the resources below
        ├── helmrelease.yaml    # HelmRelease (values inline; chart is an inline OCIRepository template)
        └── externalsecret.yaml # optional, pulls from 1Password Connect
```

- The per-namespace `kustomization.yaml` sets the `namespace:` and lists each app's `./<app>/ks.yaml`. Adding an app = create the `<app>/` tree **and** register `./<app>/ks.yaml` here.
- Each app's `ks.yaml` is a Flux `Kustomization` (not a kustomize one). It declares `dependsOn` (only when its manifests need CRDs or resources that bootstrap doesn't preinstall, like `cloudflare-dns` providing `DNSEndpoint`, or an always-running pod needs something to start; not for prerequisites of on-demand job pods), `targetNamespace`, optional `components`, and `postBuild.substitute` (commonly `APP: <name>`, consumed by shared components).

### Reusable components (`kubernetes/components/`)

Kustomize Components included by apps via `components:` in their `ks.yaml` (or the namespace `kustomization.yaml`):

- **kopiur/statefulset** — kopiur SnapshotPolicy/SnapshotSchedule/Restore for backups of a StatefulSet app; parameterized by the `${APP}` substitution from the app's `ks.yaml`. The app's volumeClaimTemplate is named `config` (or `KOPIUR_CLAIM`) and its `dataSourceRef` points at the `Restore`, so the policy backs up `config-${APP}-0`. Snapshot backup and populator restore movers run centrally in `kopiur-system`, so the repository ExternalSecret lives only there. A restore into an existing PVC (`target.pvcRef`, or `target.pvc` when the PVC already exists) still runs in the workload namespace and needs repository credentials there, which this component does not supply.
- **cnpg** — CloudNativePG `Cluster` `${APP}-postgres` with Barman Cloud plugin WAL archiving and daily base backups to R2 (`s3://cloudnative-pg/${APP}/pg${CNPG_MAJOR}/`); set `APP` and `CNPG_MAJOR` (and optionally `CNPG_CAPACITY`, default 5Gi) in `postBuild.substitute`. It bootstraps by restoring from backup; add `cnpg/initdb` for a database's first deploy and remove it after the first base backup. `cnpg/vchord` enables the vchord extension. See `bootstrap/README.md`.
- **alerts** — Alertmanager + GitHub-status providers, included namespace-wide.

### Secrets

Secrets are never in-repo. `ExternalSecret` resources pull from **1Password Connect** via the `onepassword-connect` ClusterSecretStore. The generated Secret name is referenced from the HelmRelease (e.g. `{{ .Release.Name }}-secret`).

## Conventions

- YAML files start with a `# yaml-language-server: $schema=…` line; keep it and use the home-operations schema host for Flux/CRD kinds.
- When renaming or moving an app, rename **every** resource (`ks.yaml` name, HelmRelease, ExternalSecret target, generated ConfigMap, PrometheusRule) and update the namespace `kustomization.yaml` reference — names cascade because release name drives resource names.
- Prefer `git mv` for renames to preserve history.
- Most apps use the bjw-s `app-template` chart. Pin image and chart versions (tag + digest); Renovate bumps them.
- Reloader: pod-roll-on-config-change is opt-in via the workload annotation `reloader.stakater.com/auto: "true"`.
- Talos node config is composed from `talos/cluster.yaml.j2` + `talos/<role>.yaml.j2` + `talos/nodes/<role>/<node>.yaml.j2` (role comes from the node file's directory), each rendered through `minijinja-cli | op inject` (the root `//:template` task) and merged with `talosctl machineconfig patch`. See `talos/README.md`.
