# Bootstrap

This directory takes newly installed Talos nodes to a cluster that Flux
manages. One command runs the full process:

```sh
mise run //bootstrap:cluster
```

After the command completes, Flux reconciles
[`kubernetes/apps/`](../kubernetes/apps/). You do not use this directory again
until the next rebuild.

## Prerequisites

Before you run the command, do these steps:

- Install these tools on the PATH: `mise`, `talosctl`, `minijinja-cli`, `op`,
  `yq`, `jq`, `kubectl`, `helm`, `helmfile`, `kustomize`, `gum` and `curl`.
- Sign in to the 1Password CLI (`op`).
- To give the cluster new Talos secrets, run `mise run //bootstrap:gen-secrets`.
  Skip this step to keep the secrets that are in 1Password.
- Put a valid `talosconfig` file at the root of the repository.
  `mise run //talos:gen-talosconfig` writes one from the Talos secrets bundle.
- Apply the configuration in the next section to the UDM (the UniFi gateway).

This repository holds no machine secrets. The Talos configuration reads the
Talos secrets bundle from 1Password. `op inject` resolves each `op://`
reference in the bootstrap manifests at apply time.

mise points `TALOSCONFIG` at the `talosconfig` file. The bootstrap tasks read
the controller endpoint and the node list from `talosctl config info`, so this
directory hardcodes no addresses.

`k8s.internal` points at the Cilium LoadBalancer VIP (virtual IP). This VIP
exists only after the `apps` stage installs Cilium. Until then, bootstrap
connects directly to the first endpoint in `talosconfig`.

## UDM configuration

The Kubernetes API is available through a Cilium LoadBalancer `Service`:
`kube-api` at `192.168.69.120`. The `Service` uses
`externalTrafficPolicy: Local`, so only nodes with a healthy apiserver receive
traffic. Cilium announces this IP and every other LoadBalancer IP to the UDM
over BGP (see
[`kubernetes/apps/kube-system/cilium/app/networking.yaml`](../kubernetes/apps/kube-system/cilium/app/networking.yaml)).

```mermaid
graph LR
    client[LAN client] --> udm["UDM (ASN 64513)"]
    udm --> k0["k8s-0 (192.168.42.10)"]
    k0 -. "BGP (ASN 64514): VIPs from 192.168.69.0/24" .-> udm
```

This document uses these VIPs:

| VIP              | Hostname                 | Backs                            |
| ---------------- | ------------------------ | -------------------------------- |
| `192.168.69.120` | `k8s.internal`           | `kube-api` `Service` (apiserver) |
| `192.168.69.121` | `internal.housefam.casa` | `envoy-internal` `Gateway`       |
| `192.168.69.126` | `external.housefam.casa` | `envoy-external` `Gateway`       |

A static A record in UniFi points the API hostname at the VIP. The record is
in the policy section, and the UI location changes between Network releases:

```text
k8s.internal → 192.168.69.120
```

Cilium (ASN 64514) peers from the node IP on the SERVERS subnet
(`192.168.42.10`). It announces LoadBalancer `Service` IPs from the
`192.168.69.0/24` pool. UniFi accepts one FRR configuration upload for each
device (`Settings → Routing → BGP`):

<details>
<summary>FRR configuration</summary>

```text
router bgp 64513
  bgp router-id 192.168.1.1
  no bgp ebgp-requires-policy

  neighbor k8s peer-group
  neighbor k8s remote-as 64514

  neighbor 192.168.42.10 peer-group k8s

  address-family ipv4 unicast
    neighbor k8s next-hop-self
    neighbor k8s soft-reconfiguration inbound
  exit-address-family
exit
```

</details>

> [!WARNING]
> If you upload the FRR configuration again, the established BGP sessions drop
> for a short time.

Make sure that the BGP configuration works. Run these commands on the UDM:

```sh
vtysh -c "show bgp summary"                  # expect: an established session for 192.168.42.10
vtysh -c "show ip route 192.168.69.120"      # expect: a route through 192.168.42.10
```

Then run this command from a LAN client:

```sh
curl -k https://k8s.internal:6443/livez   # expect: ok
```

`k8s.internal` uses the Cilium `kube-api` LoadBalancer. If Cilium is not
healthy, connect directly to the Kubernetes API at
`https://192.168.42.10:6443`. Use the same node address for the Talos API.
These two APIs do not depend on the CNI (the cluster network plugin, here
Cilium).

This setup needs no custom UDM boot scripts or kernel settings.

## Stages

`mise run //bootstrap:cluster` runs these stages in order (see
[`mise.toml`](mise.toml)):

```mermaid
graph LR
    nodes --> k8s --> kc1[kubeconfig] --> base --> apps --> kc2[kubeconfig]
```

1. The `nodes` stage renders the Talos configuration of each node from the
   templates in [`talos/`](../talos/) and injects the 1Password secrets. It
   applies the configuration with `talosctl apply-config --insecure`. The
   stage skips nodes that already have a configuration.

2. The `k8s` stage runs `talosctl bootstrap` on the first endpoint in
   `talosconfig`. It tries again every 5 seconds until Talos answers
   `AlreadyExists`.

3. The `kubeconfig` stage fetches the kubeconfig with `talosctl kubeconfig`.
   The `--direct` flag then sets the server address to the first endpoint in
   `talosconfig`. The generated address `https://k8s.internal:6443` points at
   the Cilium VIP, and this VIP does not exist until the `apps` stage installs
   Cilium.

4. The `base` stage waits until the apiserver on each node answers `/readyz`.
   It then waits until each node that Kubernetes lists reports a `Ready`
   condition. Nodes stay `Ready=False` until the `apps` stage installs the
   CNI. The stage then applies the bootstrap `Secret` resources and the CRDs.

    [`kustomize/personal/`](kustomize/personal/) holds the bootstrap `Secret`
    resources and their namespaces: the 1Password Connect credentials, the
    1Password Connect token and the Cloudflare tunnel ID. `op inject` fills in
    the secret values. Each `Secret` exists before its controller starts, so
    no controller waits for a `Secret` that is missing.

    [`helmfile/crds.yaml`](helmfile/crds.yaml) lists the charts that supply
    the CRDs: `envoy-gateway`, `grafana-operator`, `kopiur`,
    `prometheus-operator-crds` and `snapshot-controller`. The stage renders the
    CRDs from these charts and applies them with `kubectl`. As a result, Flux
    `Kustomization` resources need no `dependsOn` entry to wait for these
    CRDs.

5. The `apps` stage runs `helmfile sync` on
   [`helmfile/apps.yaml`](helmfile/apps.yaml). These releases are the minimum
   that Flux needs before it can manage the cluster:

    ```text
    cilium → coredns → cert-manager → external-secrets →
    onepassword-connect → flux-operator → flux-instance
    ```

    After `flux-instance` is healthy, Flux reconciles
    [`kubernetes/apps/`](../kubernetes/apps/) and manages these same releases.

6. The `kubeconfig` stage runs a second time, without `--direct`, and fetches
   the kubeconfig again. The server address is then
   `https://k8s.internal:6443`, because Cilium now serves the VIP.

You can run each stage again safely. If bootstrap fails, correct the cause.
Then run `mise run //bootstrap:cluster` again.

## Data restore (Kopiur)

Bootstrap restores no application data.
[Kopiur](https://github.com/home-operations/kopiur) restores the data after
Flux takes control. Flux deploys Kopiur from
[`kubernetes/apps/kopiur-system/`](../kubernetes/apps/kopiur-system/). Kopiur
uses the `s3` `ClusterRepository`, which is a kopia repository in Cloudflare
R2.

Apps that keep data run as a StatefulSet and use the `kopiur/statefulset`
component (see
[`kubernetes/components/kopiur/statefulset/`](../kubernetes/components/kopiur/statefulset/)).
This component has no PVC. The StatefulSet creates the PVC from a
volumeClaimTemplate. The `spec.dataSourceRef` of this template points at a
Kopiur `Restore` with `target.populator: {}`. This configuration makes the
`Restore` a passive volume-populator source. When Flux applies the app on a
new cluster, Kopiur fills the PVC from the latest snapshot of the app's
`SnapshotPolicy`. The PVC stays unbound while the restore mover `Job` runs, so
the pod of the app stays `Pending` until the data is back. No ordering logic
is necessary.

The component expects a template named `config`. The PVC of the first pod is
then `config-${APP}-0`, and the `SnapshotPolicy` backs up that PVC. If a chart
fixes a different template name, set `KOPIUR_CLAIM` to that name. The policy
sets `sourcePathOverride: /pvc/${APP}`, so the snapshots of an app keep the
kopia path that they had before the app became a StatefulSet. The restore
mover writes the files as `KOPIUR_PUID` and `KOPIUR_PGID`, which are `1000` by
default.

The `Restore` resources use `onMissingSnapshot: Continue`. An app that has no
snapshot starts with an empty volume and does not fail. As a result, the same
manifests do the first deploy and the disaster recovery
("deploy-or-restore").

Kopiur pins the snapshot that it resolves for each claiming PVC, and it never
resolves that claim again. If a schedule runs during the restore, the claim
keeps the same snapshot. Pods stay `Pending` for the time that their volume
restore takes.

## Data restore (CloudNativePG)

Kopiur does not restore Postgres. An app that needs Postgres uses the `cnpg`
component (see
[`kubernetes/components/cnpg/`](../kubernetes/components/cnpg/)). The Flux
Kustomization of the app sets `APP` and `CNPG_MAJOR` in
`postBuild.substitute`. For a volume larger than the default 5Gi, it also sets
`CNPG_CAPACITY`. The component creates the CloudNativePG `Cluster`
`${APP}-postgres`.

The Barman Cloud plugin archives the write-ahead log (WAL), the record of
every change, to the `cloudnative-pg` bucket in Cloudflare R2. A daily
`ScheduledBackup` adds a base backup, which is a full copy of the data. Each
database uses the folder `s3://cloudnative-pg/${APP}/pg${CNPG_MAJOR}/`.

The `Cluster` uses `bootstrap.recovery`. CloudNativePG reads this setting only
at the creation of a `Cluster`. It has no effect on a running database. On a
new cluster, CloudNativePG restores the latest base backup and replays the
archived WAL. The annotation `cnpg.io/skipEmptyWalArchiveCheck: enabled` lets
the restored `Cluster` archive to the folder that it restored from.

The Flux Kustomization of each database must list `cloudnative-pg-catalog` and
`cloudnative-pg-plugin` (namespace `cnpg-system`) in `dependsOn`. The image
catalog and the plugin are then ready before Flux applies the `Cluster`.

The restore stops at the last archived WAL file. Before a planned rebuild,
archive the current WAL file of each database. Run the command from this
repository, where mise sets `KUBECONFIG`:

```sh
kubectl cnpg psql <cluster> -n <namespace> -- -c 'select pg_switch_wal();'
```

CloudNativePG has no equivalent of `onMissingSnapshot: Continue`. If the bucket
has no backup for a database, the restore fails and the database does not
start. For the first deploy of a new database:

1. Add `../../../../components/cnpg/initdb` to `spec.components` in the Flux
   Kustomization of the app. This component creates an empty database with
   `initdb`.
2. Merge the change.
3. Wait for the first base backup. After Flux creates the `Cluster`, the
   `ScheduledBackup` takes it.
4. Remove the `initdb` component from the Flux Kustomization. While a backup
   exists and the component is still set, the `PostgresInitdbBootstrap` alert
   fires.

Remove the `initdb` component before the next rebuild of the cluster. If it is
still set, the rebuilt `Cluster` starts with an empty database. Barman refuses
to archive into a folder that already has backups, so the old backups stay
safe, and the `PostgresWALArchivingFailing` alert fires.

For a Postgres major upgrade:

1. Add the new major to the `postgresql-minimal` `ClusterImageCatalog` in
   [`kubernetes/apps/cnpg-system/cloudnative-pg/catalog/`](../kubernetes/apps/cnpg-system/cloudnative-pg/catalog/),
   with the extensions that the database uses.
2. Take a base backup of the database:

    ```sh
    kubectl cnpg backup <cluster> -n <namespace> --method plugin --plugin-name barman-cloud.cloudnative-pg.io
    ```

3. Change `CNPG_MAJOR` in the Flux Kustomization of the app. CloudNativePG
   upgrades the data with `pg_upgrade`. `pg_upgrade` starts a new WAL history,
   so the plugin archives to a new `pg<major>` folder.
4. Take a base backup again with the command from step 2. Until it completes,
   a rebuild cannot restore the database.

## UPS shutdown

The node and the network gear use one UniFi UPS 2U at `192.168.42.80`. The UPS
runs its own NUT (Network UPS Tools) server on port 3493, and this repository
does not manage it. The node runs the `siderolabs/nut-client` extension from
[`talos/schematic.yaml.j2`](../talos/schematic.yaml.j2) as a NUT secondary. The
`ExtensionServiceConfig` in [`talos/cluster.yaml.j2`](../talos/cluster.yaml.j2)
holds its configuration.

The node monitors `ups@192.168.42.80` as the user `upsmon`, with the password
from `op://kubernetes/nut/password`. The UPS starts the shutdown when 5 minutes
of battery runtime remain. As a secondary, the node then shuts down.

To set up the NUT server on the UPS:

1. In UniFi Network, give the UPS the static address `192.168.42.80`.
2. In the UPS Settings of the UPS, set these fields:

    | Field            | Value                                       |
    | ---------------- | ------------------------------------------- |
    | NUT Server       | On                                          |
    | ID / Hostname    | `ups`                                       |
    | Port             | `3493`                                      |
    | Login Credential | On                                          |
    | Username         | `upsmon`                                    |
    | Password         | The value of `op://kubernetes/nut/password` |

3. In Default Trigger Point, set these fields. Then apply the changes.

    | Field                                                      | Value |
    | ---------------------------------------------------------- | ----- |
    | Start safe shutdown when battery runtime remaining reaches | 5 Min |
    | Power Cycle on Restore                                     | Off   |

4. Make sure that the node connected:

    ```sh
    talosctl -n 192.168.42.10 logs ext-nut-client
    ```

    The log shows `Connected to NUT server 192.168.42.80`.

Power Cycle on Restore stays off. When it is on, the UPS power-cycles its
outlets each time utility power returns, also after a short outage that started
no shutdown (see
[this feature request](https://community.ui.com/questions/Feature-Request-Make-UPS-2U-Auto-Recovery-Power-Cycle-conditional-on-Safe-Shutdown/e73bf22c-8622-480e-8ce5-31532054f02f)).
That cut reboots the node and the network gear.

The BIOS of the node turns it on after AC power loss. As a result:

- If utility power returns before the trigger point, the node keeps running on
  battery.
- If the battery runs out after the node shuts down, the UPS turns off its
  outlets. When utility power returns, the outlets get power again and the node
  starts.
- If utility power returns after the node shuts down but before the battery
  runs out, the node stays off. In UniFi, turn off the `k8s-0` outlet of the
  PDU Pro, then turn it on again. You can also press the power button on the
  node.

## Single source of truth

The helmfiles define no chart versions and no values of their own. A template
reads the chart and the version of each release from the `OCIRepository` chart
template in the app's `helmrelease.yaml`. A second template reads the values
from the same file. The file is under
[`kubernetes/apps/`](../kubernetes/apps/) (see
[`helmfile/templates/`](helmfile/templates/)). As a result, bootstrap installs
the same releases that Flux reconciles later, and Renovate updates only one
place.

Cilium is the one exception. The apps helmfile turns off Hubble Relay and the
Hubble UI, because Relay is not ready until CoreDNS runs, and CoreDNS installs
after Cilium. When Flux reconciles Cilium, it turns them on. If you run the
apps stage again on a running cluster, Relay and the UI stop until the next Flux
reconcile.

Both templates read from `kubernetes/apps/<namespace>/<release>/app`. If the
manifests of a release are in a different directory, the release sets a `path`
label in the helmfile. The value is relative to the namespace directory. For
example, `flux-instance` sets `path: flux-operator/instance`.
