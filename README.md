# Kubernetes HomeLab

A three-node, highly available Kubernetes cluster on Fedora CoreOS. Every node is a control plane, and the API is served through a virtual IP that any node can hold.

## Layout

| Node | Hostname | IP address |
| :-- | :-- | :-- |
| API endpoint (VIP) | kube-api.compute.internal | 10.78.32.3 |
| Node 1 | kube-node-01.compute.internal | 10.78.32.4 |
| Node 2 | kube-node-02.compute.internal | 10.78.32.5 |
| Node 3 | kube-node-03.compute.internal | 10.78.32.6 |

- KVM/libvirt VMs, network interface `enp1s0`, OS disk `/dev/vda`, Ceph disks `/dev/vdb`, `/dev/vdc` and `/dev/vdd`, gateway `10.78.32.1`
- API endpoint: `kube-api.compute.internal:8443`

## Repo contents

| Path | What it is |
| :-- | :-- |
| `butane/` | Each node's Butane config (`.bu`) and the Ignition file generated from it (`.ign`) |
| `ha/` | HAProxy and keepalived configs for the API endpoint |
| `kubeadm/` | kubeadm config for bootstrapping the cluster |
| `cilium/` | Helm values for Cilium |
| `rook/` | Helm values for the Rook-Ceph operator and cluster |
| `docs/` | Step-by-step guides |

## Steps

1. [Provision the nodes](docs/01-provision-nodes.md)
2. [Build the HA API endpoint](docs/02-ha-endpoint.md)
3. [Bootstrap the cluster](docs/03-bootstrap-cluster.md)
4. [Install Cilium](docs/04-install-cilium.md)
5. [Install Rook-Ceph](docs/05-install-rook-ceph.md)

## Knowledge base

Known issues and their solutions:

- [Rook-Ceph mon pods in CrashLoopBackOff on the `chown-container-data-dir` init container](docs/kb/rook-ceph-mon-crashloop-chown.md)
