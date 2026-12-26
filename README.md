# Kubernetes HomeLab

A three-node, highly available Kubernetes cluster on Fedora CoreOS. Every node is a control plane, and the API is served through a virtual IP that any node can hold.

> **Built with AI assistance.** This repo was built with heavy help from Claude Code (Anthropic's AI). Every change was reviewed before it was deployed: I asked what each part does and why, asked for proof that it worked before relying on it, and left out anything I didn't understand. Changes were tested first, for example with dry runs, config validation and test deployments.

## Layout

| Node | Hostname | IP address |
| :-- | :-- | :-- |
| API endpoint (VIP) | kube-api.compute.internal | 10.78.32.3 |
| Node 1 | kube-node-01.compute.internal | 10.78.32.4 |
| Node 2 | kube-node-02.compute.internal | 10.78.32.5 |
| Node 3 | kube-node-03.compute.internal | 10.78.32.6 |

- KVM/libvirt VMs, network interface `enp1s0`, OS disk `/dev/vda`, Ceph disks `/dev/vdb`, `/dev/vdc` and `/dev/vdd`, gateway `10.78.32.1`
- API endpoint: `kube-api.compute.internal:8443`
- Pod CIDR `10.244.0.0/16`, Service CIDR `10.96.0.0/12`
- LoadBalancer IP pool `10.78.32.25`–`10.78.32.75` (Cilium L2 announcements)
- Shared Gateway on `10.78.32.25`, serving apps over HTTPS under `*.home.xato.dev`
- Kasten dashboard: `https://kasten.home.xato.dev/` (internal only)
- Remote access over Tailscale, through the `homelab-subnet` subnet router (advertises only `10.78.32.25/32`)

## Stack

| Component | Version |
| :-- | :-- |
| Fedora CoreOS | 45 |
| Kubernetes (kubeadm) | v1.37.4 |
| CRI-O | 1.37.4 |
| Cilium | 1.20.6 |
| Gateway API | v1.6.3 |
| Rook-Ceph | v1.21.5 (Ceph 20.2.4) |
| cert-manager | v1.22.0 |
| Veeam Kasten | 9.0.13 |
| Tailscale operator | 1.106.6 |

## Repo contents

| Path | What it is |
| :-- | :-- |
| `butane/` | Each node's Butane config (`.bu`) and the Ignition file generated from it (`.ign`) |
| `ha/` | HAProxy and keepalived configs for the API endpoint |
| `kubeadm/` | kubeadm config for bootstrapping the cluster |
| `coredns/` | CoreDNS patch (one replica per node) and PodDisruptionBudget |
| `cilium/` | Helm values, LoadBalancer IP pool and L2 announcement policy for Cilium |
| `gateway/` | The shared Gateway, its wildcard certificate and the HTTP-to-HTTPS redirect |
| `cert-manager/` | Helm values and Let's Encrypt issuers (DNS-01 through Cloudflare) |
| `rook/` | Helm values for the Rook-Ceph operator and cluster |
| `tailscale/` | Helm values for the Tailscale operator, and the subnet router for remote access |
| `kasten/` | Veeam Kasten values; `setup/` (dashboard route, R2 location profile, etcd Blueprint) and `policies/` (backup policies) |
| `docs/` | Step-by-step guides |
| `audits/` | Cluster audits, named by date (ISO 8601) |

## Steps

1. [Provision the nodes](docs/01-provision-nodes.md)
2. [Build the HA API endpoint](docs/02-ha-endpoint.md)
3. [Bootstrap the cluster](docs/03-bootstrap-cluster.md)
4. [Install Cilium](docs/04-install-cilium.md)
5. [Install Rook-Ceph](docs/05-install-rook-ceph.md)
6. [Install cert-manager and the HTTPS Gateway](docs/06-install-cert-manager.md)
7. [Install Veeam Kasten](docs/07-install-kasten.md)
8. [Install Tailscale](docs/08-install-tailscale.md)

## Audits

- [2026-12-26: cluster audit](audits/2026-12-26-cluster-audit.md), carried out by Claude (Anthropic's AI model)

## Knowledge base

Known issues and their solutions:

- [Rook-Ceph mon pods in CrashLoopBackOff on the `chown-container-data-dir` init container](docs/kb/rook-ceph-mon-crashloop-chown.md)
- [PVCs on Rook-Ceph stay Pending: pods fail with "pod has unbound immediate PersistentVolumeClaims"](docs/kb/rook-ceph-pvc-pending-no-csi-driver.md)
