<div align="center">

<img src="https://avatars.githubusercontent.com/u/1490024" align="center" width="175px" height="175px"/>

### <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f680/512.gif" alt="🚀" width="16" height="16"> My Home Operations Repository <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f6a7/512.gif" alt="🚧" width="16" height="16">

_... managed with Flux, Renovate, and GitHub Actions_ <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f916/512.gif" alt="🤖" width="16" height="16">

</div>

<div align="center">

[![Home-Internet](https://img.shields.io/uptimerobot/status/m797044251-175b66fd080347cba92eab7d?label=Home%20Internet&logo=ubiquiti&color=97ca00)](https://status.housefam.casa)&nbsp;&nbsp;
[![Status-Page](https://img.shields.io/uptimerobot/status/m797044253-d5e05cfb7efa9b098b99d258?label=Status%20Page&logo=statuspage&color=97ca00)](https://status.housefam.casa)&nbsp;&nbsp;
[![Alertmanager](https://img.shields.io/endpoint?url=https%3A%2F%2Fhealthchecks.io%2Fb%2F2%2F03387ff3-d245-4a6f-89b7-c20f9b494bd0.shields&label=Alertmanager&logo=prometheus&logoColor=white&color=97ca00)](https://status.housefam.casa)

</div>

<div align="center">

[![Discord](https://img.shields.io/discord/673534664354430999?label&logo=discord&logoColor=white&color=blue)](https://discord.gg/home-operations)&nbsp;&nbsp;
[![Talos](https://kromgo.housefam.casa/badges/talos_version)](https://talos.dev)&nbsp;&nbsp;
[![Kubernetes](https://kromgo.housefam.casa/badges/kubernetes_version)](https://kubernetes.io)&nbsp;&nbsp;
[![Flux](https://kromgo.housefam.casa/badges/flux_version)](https://fluxcd.io)&nbsp;&nbsp;
![Renovate](https://img.shields.io/badge/enabled-blue?logo=renovate)

</div>

<div align="center">

[![Age](https://kromgo.housefam.casa/badges/cluster_birth_age)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Uptime](https://kromgo.housefam.casa/badges/cluster_uptime_age)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Nodes](https://kromgo.housefam.casa/badges/cluster_node_count)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Pods](https://kromgo.housefam.casa/badges/cluster_pod_count)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![CPU](https://kromgo.housefam.casa/badges/cluster_cpu_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Memory](https://kromgo.housefam.casa/badges/cluster_memory_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Power](https://kromgo.housefam.casa/badges/cluster_power_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Alerts](https://kromgo.housefam.casa/badges/cluster_alert_count)](https://github.com/home-operations/kromgo)

</div>

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f4a1/512.gif" alt="💡" width="20" height="20"> Overview

This is a mono repository for my home infrastructure and Kubernetes cluster. I try to follow Infrastructure as Code (IaC) and GitOps practices. I use [Talos](https://www.talos.dev), [Kubernetes](https://kubernetes.io/), [Flux](https://github.com/fluxcd/flux2), [Renovate](https://github.com/renovatebot/renovate), and [GitHub Actions](https://github.com/features/actions) as my main tools.

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f331/512.gif" alt="🌱" width="20" height="20"> Kubernetes

I deploy my Kubernetes cluster with [Talos](https://www.talos.dev). It runs on a single node: workloads and local storage share the resources of that node.

To try some of the practices I use here, see the template at [onedr0p/cluster-template](https://github.com/onedr0p/cluster-template).

### Core Components

- Networking: [cilium](https://github.com/cilium/cilium) provides eBPF-based networking, and [envoy-gateway](https://github.com/envoyproxy/gateway) routes HTTP traffic to my applications with the Gateway API. [cloudflared](https://github.com/cloudflare/cloudflared) sends public traffic through a Cloudflare tunnel, and [external-dns](https://github.com/kubernetes-sigs/external-dns) keeps DNS records in sync automatically. [multus](https://github.com/k8snetworkplumbingwg/multus-cni) attaches extra network interfaces to pods, so a workload can join another VLAN.
- Security and secrets: [cert-manager](https://github.com/cert-manager/cert-manager) manages the SSL/TLS certificates. For secrets, I use [external-secrets](https://github.com/external-secrets/external-secrets) with [1Password Connect](https://github.com/1Password/connect) to inject secrets into Kubernetes.
- Storage and data protection: [miroir](https://github.com/home-operations/miroir) provides local persistent volumes from LVM thin pools on a raw volume that Talos manages, and [kopiur](https://github.com/home-operations/kopiur) does the backups and the restores.
- Automation and CI/CD: [actions-runner-controller](https://github.com/actions/actions-runner-controller) runs self-hosted GitHub Actions runners in the cluster for continuous integration workflows.

### GitOps

[Flux](https://github.com/fluxcd/flux2) watches my [kubernetes](./kubernetes/) folder (see Directories below) and makes the changes to my cluster based on the state of my Git repository.

Flux searches the `kubernetes/apps` folder recursively. In each directory, it stops at the top-level `kustomization.yaml` and applies all the resources that it lists. That `kustomization.yaml` usually has only a namespace resource and one or more Flux kustomizations (`ks.yaml`). Each Flux kustomization then applies a `HelmRelease` or other resources of the application.

[Renovate](https://github.com/renovatebot/renovate) watches my entire repository for dependency updates. For each update, it creates a PR automatically. After a PR merges, Flux applies the changes to my cluster.

### Directories

This Git repository contains the following directories under [Kubernetes](./kubernetes/).

```sh
📁 kubernetes
├── 📁 apps       # applications
└── 📁 components # re-useable kustomize components
```

### Flux Workflow

This is a high-level look at how Flux deploys my applications with dependencies. A `Kustomization` can depend on other `Kustomization` resources. Flux applies it only after each dependency is healthy. The example below shows that Flux does not deploy `kritika` until its database is ready. The database waits for the CloudNativePG operator, the image catalog and the backup plugin.

```mermaid
graph TD
    A>Kustomization: cloudnative-pg] -->|Creates| B[HelmRelease: cloudnative-pg]
    C>Kustomization: cloudnative-pg-catalog] -->|Depends on| A
    D>Kustomization: cloudnative-pg-plugin] -->|Depends on| A
    E>Kustomization: kritika-database] -->|Depends on| C
    E -->|Depends on| D
    E -->|Creates| F[Cluster: kritika-postgres]
    G>Kustomization: kritika] -->|Depends on| E
    G -->|Creates| H(HelmRelease: kritika)
```

### Networking

<details>
  <summary>Click here to see my high-level network diagram</summary>

```mermaid
graph LR
    %% Class Definitions
    classDef isp fill:#f87171,stroke:#fff,stroke-width:2px,color:#fff,font-weight:bold;
    classDef core fill:#60a5fa,stroke:#fff,stroke-width:2px,color:#fff,font-weight:bold;
    classDef switch fill:#a78bfa,stroke:#fff,stroke-width:2px,color:#fff,font-weight:bold;
    classDef device fill:#facc15,stroke:#fff,stroke-width:2px,color:#000,font-weight:bold;
    classDef vlan fill:#1f2937,stroke:#fff,stroke-width:1px,color:#fff,font-size:12px;

    %% Nodes
    ISP[🛜 Brightspeed<br/>1Gbps WAN]:::isp
    UDM[📦 UDM Pro]:::core
    K8s[☸️ Kubernetes<br/>1 Node]:::device
    USW[🔌 16 Port<br/>2.5G PoE]:::switch
    DEV[💻 Devices]:::device
    WIFI[📶 WiFi Clients]:::device

    %% Subgraph for VLANs
    subgraph VLANs [LAN +vlan]
        direction TB
        DEFAULT[DEFAULT<br/>192.168.1.0/24]:::vlan
        TRUSTED[TRUSTED*<br/>192.168.10.0/24]:::vlan
        SERVERS[SERVERS*<br/>192.168.42.0/24]:::vlan
        GUEST[GUEST*<br/>192.168.50.0/24]:::vlan
        SERVICES[SERVICES*<br/>192.168.69.0/24]:::vlan
        IOT[IOT*<br/>192.168.70.0/24]:::vlan
        WIREGUARD[WIREGUARD*<br/>192.168.80.0/24]:::vlan
    end

    style VLANs fill:#111,stroke:#fff,stroke-width:2px,rx:0,ry:0,padding:20px;

    %% Links
    SERVERS -.-> ISP
    ISP -.->|WAN| UDM
    UDM -- 10G --- USW
    USW -- 1G --> K8s
    USW --> DEV
    USW --> WIFI

    %% Keep SERVERS->ISP as a hidden layout constraint and style bonded links thicker
    linkStyle 0 stroke:transparent,stroke-width:0px,color:transparent;
    linkStyle 2 stroke-width:4px;
    linkStyle 3 stroke-width:4px;
    linkStyle 4 stroke-width:2px;
    linkStyle 5 stroke-width:4px;
```

</details>

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f636_200d_1f32b_fe0f/512.gif" alt="😶" width="20" height="20"> Cloud Dependencies

Most of my infrastructure and workloads are self-hosted, but I rely on the cloud for some key parts of my setup. This saves me from three problems:

1. Chicken-and-egg scenarios.
2. Services that I need whether my cluster is online or not.
3. The "hit by a bus" factor: critical apps that my family relies on after I am gone, for example email, the password manager and photos.

One alternative for the first two problems is a second Kubernetes cluster in the cloud. Applications like [HCVault](https://www.vaultproject.io/), [Vaultwarden](https://github.com/dani-garcia/vaultwarden), [ntfy](https://ntfy.sh/), and [Gatus](https://gatus.io/) can run there. But a second cluster means more work, and it probably costs the same as the services below or more.

| Service                                   | Use                                                               | Cost          |
| ----------------------------------------- | ----------------------------------------------------------------- | ------------- |
| [1Password](https://1password.com/)       | Secrets with [External Secrets](https://external-secrets.io/)     | ~$65/yr       |
| [Cloudflare](https://www.cloudflare.com/) | Domain and R2 for backups                                         | ~$40/yr       |
| [GitHub](https://github.com/)             | Hosting this repository and continuous integration/deployments    | Free          |
| [Pushover](https://pushover.net/)         | Kubernetes Alerts and application notifications                   | $5 OTP        |
| [UptimeRobot](https://uptimerobot.com/)   | Monitoring internet connectivity and external facing applications | Free          |
|                                           |                                                                   | Total: ~$9/mo |

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f30e/512.gif" alt="🌎" width="20" height="20"> DNS

Two instances of [ExternalDNS](https://github.com/kubernetes-sigs/external-dns) run in my cluster. One syncs private DNS records to my `UDM Pro` with the [ExternalDNS webhook provider for UniFi](https://github.com/home-operations/external-dns-unifi-webhook). The other syncs public DNS records to `Cloudflare`. The `HTTPRoute` of an application attaches to one of two gateways: `envoy-internal` or `envoy-external`. The UniFi instance creates a private record for every route. The Cloudflare instance creates a public record only for the routes on `envoy-external`.

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/2699_fe0f/512.gif" alt="⚙" width="20" height="20"> Hardware

### Compute

**Dell OptiPlex 5080 Micro (i5-10600T) × 1** · 64 GB RAM · Talos / Kubernetes

- **OS**: 500 GB PNY CS2140 NVMe (2280)
- **Storage**: 960 GB Micron 5100 PRO SATA SSD (LVM thin, Miroir local)
- **Out-of-band**: GL.iNet Comet PoE (GL-RM1PE)

### Networking (UniFi)

- **UDM Pro**: router & NVR · 1 × 10 TB HGST Ultrastar He10 HDD
- **USW Pro Max 16 PoE**: 2.5 G PoE++ switch

### Power (UniFi)

- **UniFi UPS 2U**: rack power backup for network and compute equipment
- **UniFi PDU Pro**: switched power distribution and remote outlet control for recovery

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f64f/512.gif" alt="🙏" width="20" height="20"> Gratitude and Thanks

Thanks to all the people who donate their time to the [Home Operations](https://discord.gg/home-operations) Discord community. See [kubesearch.dev](https://kubesearch.dev/) for ideas on what to deploy and how to deploy it.
