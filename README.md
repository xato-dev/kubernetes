# ☸️ Kubernetes

**A highly available Kubernetes cluster, built from scratch in my homelab and documented as I go.**

![Kubernetes](https://img.shields.io/badge/Kubernetes_1.37-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Fedora CoreOS](https://img.shields.io/badge/Fedora_CoreOS_45-51A2DA?style=flat-square&logo=fedora&logoColor=white)
![CRI-O](https://img.shields.io/badge/CRI--O-1E2E3B?style=flat-square)
![Cilium](https://img.shields.io/badge/Cilium-F8C517?style=flat-square&logo=cilium&logoColor=black)
![KVM](https://img.shields.io/badge/KVM_/_libvirt-FF6600?style=flat-square&logo=linux&logoColor=white)

## What I'm building

A three-node cluster where every node is both a control plane and a worker, sitting behind a single highly available API endpoint. It runs on KVM virtual machines on my Linux workstation.

I'm building it to learn Kubernetes properly for the **Certified Kubernetes Administrator (CKA)** exam: no managed services and no installers that hide the details. Each step gets written up as a runbook once I've tested it.

## Architecture

```mermaid
flowchart TB
    client["kubectl · kubelets · controllers"]
    vip["Virtual IP 10.78.32.3:8443<br/>Keepalived (VRRP)"]
    hap["HAProxy on every node<br/>health-checks /readyz"]
    client --> vip --> hap
    hap --> n1["kube-node-01<br/>10.78.32.4"]
    hap --> n2["kube-node-02<br/>10.78.32.5"]
    hap --> n3["kube-node-03<br/>10.78.32.6"]
    subgraph cluster["Stacked etcd · Cilium eBPF networking"]
        n1
        n2
        n3
    end
```

If any node fails, another takes over the virtual IP, and the cluster keeps running as long as two of the three nodes are up.

## The stack

| Layer | Choice | Status |
| :-- | :-- | :-- |
| Hypervisor | KVM / libvirt (virtio) | ✅ Running |
| Operating system | Fedora CoreOS 45 | ✅ Running |
| Kubernetes | 1.37 via kubeadm | ✅ Running |
| Container runtime | CRI-O 1.37 | ✅ Running |
| HA API endpoint | Keepalived + HAProxy | ✅ Running |
| Networking | Cilium (replaces kube-proxy) | ✅ Running |
| Storage | Rook-Ceph | ⚪ Planned |
| Backups | Veeam Kasten | ⚪ Planned |

✅ Running · 🟡 In progress · ⚪ Planned

## The journey so far

- [x] Run the lab on KVM/libvirt with virtio devices
- [x] [Provision Fedora CoreOS nodes declaratively with Butane and Ignition](docs/guides/cluster/01-coreos-provision.md)
- [x] [Build a highly available API endpoint with Keepalived and HAProxy](docs/guides/cluster/02-ha-endpoint.md)
- [x] [Bootstrap three control planes with kubeadm on an immutable OS](docs/guides/cluster/03-cluster-bootstrap.md)
- [x] [Replace kube-proxy with Cilium](docs/guides/cluster/04-cilium-install.md)
- [ ] Add Rook-Ceph for replicated storage
- [ ] Add Veeam Kasten for backup and restore

## What's in this repo

Every config here is what actually runs in the lab, and every guide has been tested end to end.

| Path | What it holds |
| :-- | :-- |
| [`docs/guides/cluster/`](docs/guides/cluster/) | Step-by-step guides to build the cluster, in order |
| [`docs/kb/`](docs/kb/) | Reference pages the guides link to, e.g. [Ignition files](docs/kb/ignition-files.md) |
| [`butane/`](butane/) | Butane config and generated Ignition file for each node |
| [`ha/`](ha/) | HAProxy and Keepalived configs, plus the API health check script |

## Lab network

| Node | Hostname | IP address |
| :-- | :-- | :-- |
| API    | kube-api.compute.internal     | 10.78.32.3 |
| Node 1 | kube-node-01.compute.internal | 10.78.32.4 |
| Node 2 | kube-node-02.compute.internal | 10.78.32.5 |
| Node 3 | kube-node-03.compute.internal | 10.78.32.6 |
