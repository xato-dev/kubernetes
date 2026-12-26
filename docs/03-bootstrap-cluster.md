# 3. Bootstrap the cluster

Initialises the first control plane on node 1, then joins nodes 2 and 3 as control planes.

| Setting | Value |
| :-- | :-- |
| Kubernetes | 1.37 |
| Container runtime | CRI-O 1.37 |
| Control-plane endpoint | `kube-api.compute.internal:8443` |
| Pod network CIDR | `10.244.0.0/16` |
| kube-proxy | Skipped (to be replaced by Cilium) |
| kubeadm config | [`kubeadm/config.yaml`](../kubeadm/config.yaml) |

## Start the runtime (all nodes)

```bash
sudo systemctl enable --now crio.service
sudo systemctl enable kubelet.service
```

The kubelet is only enabled, not started. It restarts in a loop until `kubeadm` gives it a config, which is expected.

## Initialise the first control plane (node 1)

The kubeadm config is read straight from this repo. `kubeadm` can't read a URL, so `curl` downloads it and pipes it in.

Check that `kubernetesVersion` in the repo's config matches the installed kubeadm. If it doesn't, update [`kubeadm/config.yaml`](../kubeadm/config.yaml) in the repo and push it first:

```bash
kubeadm version -o short
curl -fsSL https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kubeadm/config.yaml \
    | grep kubernetesVersion
```

Do a dry run first:

```bash
curl -fsSL https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kubeadm/config.yaml \
    | sudo kubeadm init --config /dev/stdin --upload-certs --dry-run
```

If it shows no errors, run it again without `--dry-run`.

- **Why a pipe and not `--config <(curl ...)`:** `sudo` closes the file that `<(...)` creates, so `kubeadm` fails with `open /dev/fd/63: no such file or directory`. A pipe arrives on standard input, which `sudo` keeps.
- **If the download fails,** `kubeadm` gets an empty config and stops with `no InitConfiguration or ClusterConfiguration kind was found`. It never falls back to its defaults.
- `--upload-certs` stays a flag because the config file has no setting for it.

The VIP comes up a few seconds after node 1's API server starts, so `kubeadm` may pause briefly while it waits for the endpoint.

Then set up `kubectl`:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl get nodes
```

## Join nodes 2 and 3

On node 1, print a control-plane join command:

```bash
sudo kubeadm token create --print-join-command \
    --certificate-key $(sudo kubeadm init phase upload-certs --upload-certs | tail -1)
```

The printed command ends with `--control-plane --certificate-key <key>`. If it doesn't, the node would join as a worker, so don't run it.

Run the printed command with `sudo` on node 2, then on node 3.

The certificate key expires after two hours, so print a new command if you join a node later.

## Allow workloads on the control planes

All three nodes are control planes, and control planes are tainted so that ordinary workloads don't run on them. With no worker nodes, nothing you deploy would be scheduled. Remove the taint from all nodes:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane:NoSchedule-
```

System pods such as Cilium and CoreDNS tolerate the taint, so this only affects your own workloads.

## Run CoreDNS on every node (node 1)

kubeadm runs 2 CoreDNS pods, so one node always has none. Run one on each node instead, so DNS keeps working when any node is down. Then add a PodDisruptionBudget, so draining a node can only take one DNS pod down at a time:

```bash
curl -fsSL https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/coredns/deployment-patch.yaml | kubectl -n kube-system patch deployment coredns --patch-file /dev/stdin
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/coredns/pdb.yaml
```

The pods stay `Pending` until Cilium is installed, and then spread out in [step 4](04-install-cilium.md). `kubeadm upgrade` may reset the Deployment to 2 replicas, so re-run the patch after each upgrade.

## Check it

All three nodes should be listed. They show `NotReady` until Cilium is installed in [step 4](04-install-cilium.md).

```bash
kubectl get nodes
```

One node should now hold the VIP. Run this on each node; exactly one should print the address:

```bash
ip -4 addr show enp1s0 | grep 10.78.32.3
```

Test failover by shutting down the node with the VIP, then check that another node has taken it.

**Never commit `admin.conf` or `~/.kube/config`.** They give full admin access to the cluster.
