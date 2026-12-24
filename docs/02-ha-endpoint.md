# 2. Build the HA API endpoint

The API endpoint is `kube-api.compute.internal:8443`, on the virtual IP `10.78.32.3`.

- **HAProxy** runs on every node. It listens on port `8443` and spreads traffic across the API servers on port `6443`, skipping any that aren't ready.
- **keepalived** runs on every node and decides which node holds the VIP. All three nodes are equal: none is preferred, and the VIP stays where it is until the node holding it fails.

Run every step on **all three nodes**.

## Install the packages

CoreOS is immutable, so packages are layered onto the OS image. This installs everything the cluster needs, so you only reboot once.

```bash
sudo rpm-ostree install \
    haproxy \
    keepalived \
    kubernetes1.37 \
    kubernetes1.37-client \
    kubernetes1.37-kubeadm \
    kubernetes1.37-systemd \
    cri-o1.37 \
    cri-tools1.37 \
    helm
sudo systemctl reboot
```

## Configure HAProxy

The config is the same on every node.

```bash
sudo curl -fsSL -o /etc/haproxy/haproxy.cfg \
    https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/ha/haproxy.cfg
haproxy -c -f /etc/haproxy/haproxy.cfg
sudo setsebool -P haproxy_connect_any 1
sudo systemctl enable --now haproxy.service
```

`setsebool` lets HAProxy use ports 8443 and 6443 under SELinux.

## Install the health check

The check asks the API through the local HAProxy. If it fails, keepalived gives up the VIP on this node.

```bash
sudo curl -fsSL -o /etc/keepalived/check_apiserver.sh \
    https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/ha/check_apiserver.sh
sudo chmod 0755 /etc/keepalived/check_apiserver.sh
```

## Configure keepalived

Each node has its own config. On nodes 2 and 3, change `kube-node-01` in the URL.

```bash
sudo curl -fsSL -o /etc/keepalived/keepalived.conf \
    https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/ha/keepalived-kube-node-01.conf
sudo keepalived -t -f /etc/keepalived/keepalived.conf
sudo systemctl enable --now keepalived.service
```

## Check it

HAProxy should be listening:

```bash
sudo ss -tlnp | grep 8443
```

**No node holds the VIP yet. That's expected.** The health check fails until an API server exists, so all three nodes stay in the `FAULT` state until the cluster is bootstrapped:

```bash
sudo journalctl -u keepalived.service | grep -i fault
```
