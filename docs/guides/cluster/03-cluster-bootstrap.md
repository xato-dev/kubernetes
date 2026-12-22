# Bootstrap the cluster

Installs the Kubernetes packages on every node, initialises the first control plane behind the HA endpoint, then joins nodes 2 and 3 as additional control planes.

| Component | Value |
| :-- | :-- |
| Kubernetes | 1.37 |
| Container runtime | CRI-O 1.37 |
| Control-plane endpoint | `kube-api.compute.internal:8443` (Keepalived VIP + HAProxy) |
| Pod network CIDR | `10.244.0.0/16` |
| kube-proxy | Skipped (replaced by Cilium) |

**Before you start:** the nodes are provisioned ([01](01-coreos-provision.md)) and the HA endpoint is up ([02](02-ha-endpoint.md)).

## 1. Install the Kubernetes packages (all nodes)

### Layer the packages onto the image

CoreOS is immutable, so packages are layered onto the OS image with `rpm-ostree`.

```bash
sudo rpm-ostree install \
    kubernetes1.37 \
    kubernetes1.37-client \
    kubernetes1.37-kubeadm \
    kubernetes1.37-systemd \
    cri-o1.37 \
    cri-tools1.37 \
    helm
```

### Reboot to apply them

```bash
sudo systemctl reboot
```

### Enable and start CRI-O

```bash
sudo systemctl enable --now crio.service
```

### Enable the kubelet

The kubelet is only enabled, not started. It crash-loops until `kubeadm init` or `kubeadm join` gives it a configuration, which is expected.

```bash
sudo systemctl enable kubelet.service
```

## 2. Initialise the first control plane (node 1 only)

### Do a dry run

```bash
sudo kubeadm init --pod-network-cidr "10.244.0.0/16" --control-plane-endpoint "kube-api.compute.internal:8443" --skip-phases=addon/kube-proxy --apiserver-cert-extra-sans "10.78.32.3" --upload-certs --dry-run
```

### Initialise the cluster

If the dry run shows no errors:

```bash
sudo kubeadm init --pod-network-cidr "10.244.0.0/16" --control-plane-endpoint "kube-api.compute.internal:8443" --skip-phases=addon/kube-proxy --apiserver-cert-extra-sans "10.78.32.3" --upload-certs
```

### Configure kubeconfig

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl get pods -A -o wide
```

## 3. Join nodes 2 and 3 as control planes

### Generate the join command (on node 1)

This re-uploads the control-plane certificates and prints a join command that includes the certificate key.

```bash
kubeadm token create --print-join-command --certificate-key $(sudo kubeadm init phase upload-certs --upload-certs | sed -n '3p')
```

### Run the printed command on the new node

Run it with `sudo` on node 2, then on node 3.

## 4. Verify

### HAProxy backends

The backends should change from DOWN to UP as each API server comes up:

```bash
sudo journalctl -u haproxy.service -f
```

### VIP failover

Shut down the node that holds the VIP, then check on another node that it has taken over:

```bash
ip -4 addr show enp1s0 | grep 10.78.32.3
```

## Notes

- **Nodes show as `NotReady` until a CNI is installed.** With kube-proxy skipped, Cilium also provides Service routing. See [04](04-cilium-install.md).
- **The certificate key from `upload-certs` expires after two hours,** so generate a new join command for each node you add later.
- **Version pinning:** the `kubernetes1.37` packages pin the minor version. Upgrading to 1.38 means swapping to the `kubernetes1.38` packages, not just running `rpm-ostree upgrade`.
- **Never commit `admin.conf` or `~/.kube/config`.** They give full admin access to the cluster.
