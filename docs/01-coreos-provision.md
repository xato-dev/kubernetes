## Overview

Fedora CoreOS is immutable and is configured once, at first boot, by **Ignition**. Ignition files are JSON and awkward to write by hand, so each node's config is written in **Butane** (readable YAML), converted to Ignition and published in the [xato-dev/kubernetes](https://github.com/xato-dev/kubernetes) repo. The installer fetches it from there, so every node can be rebuilt identically from Git.

## Lab layout

| Node   | Hostname                      | IP address | Ignition file             |
| :----- | :---------------------------- | :--------- | :------------------------ |
| Node 1 | kube-node-01.compute.internal | 10.78.32.4 | `butane/kube-node-01.ign` |
| Node 2 | kube-node-02.compute.internal | 10.78.32.5 | `butane/kube-node-02.ign` |
| Node 3 | kube-node-03.compute.internal | 10.78.32.6 | `butane/kube-node-03.ign` |

KVM/libvirt VMs with virtio devices: the network interface is `enp1s0` and the install disk is `/dev/vda`. Gateway 10.78.32.1.

## Install a node from the live ISO

The Ignition files are already generated and published in the [xato-dev/kubernetes](https://github.com/xato-dev/kubernetes) repo, so installing a node needs no Butane step. The installer fetches the node's file straight from GitHub.

### 1. Boot the VM from the Fedora CoreOS live ISO

### 2. Install to disk with the node's Ignition file

Node 1 is shown. For nodes 2 and 3, change `kube-node-01` in the URL.

```bash
sudo coreos-installer install /dev/vda \
    --ignition-url https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/butane/kube-node-01.ign \
    && sudo systemctl reboot
```

`&&` means the node only reboots if the install succeeds, so any error stays on screen.

## Notes

### What the config sets up

- `core` **user:** SSH key login only. The `core` user is already in `wheel`, so listing the group is explicit but not required.

- `/etc/hostname`**,** `vconsole.conf`**,** `locale.conf` **and** `/etc/localtime`**:** hostname, UK keyboard, en_GB locale and the Europe/London time zone.

- `primary.nmconnection`**:** a static IPv4 address with IPv6 left on automatic. NetworkManager requires the file mode to be `0600`.

- `chrony.conf`**:** replaces the default time servers (`overwrite: true`). Accurate time matters for etcd and TLS certificates.

- `zram-generator.conf` **(empty):** disables CoreOS's default zram swap, because the kubelet expects swap to be off.

- `99-kubernetes.conf` **and** `k8s.conf`**:** enable IP forwarding and load `overlay` and `br_netfilter`, so that bridged pod traffic passes through the netfilter (iptables) rules.

### Public Ignition file

The Ignition files are published in a public repository, so they must never contain passwords or private keys. A public SSH key and private lab IP addresses are fine.

### Rook-Ceph disks

Leave the extra disks for Rook-Ceph out of the Butane config. Rook needs them raw and unpartitioned.

## Next step

Continue with [Install and set up Kubernetes on Fedora CoreOS](https://app.capacities.io/267f2222-5b23-47fe-a2e4-f91a77de4753/615a7c84-d3ac-4dfe-8e99-179b42418307).
