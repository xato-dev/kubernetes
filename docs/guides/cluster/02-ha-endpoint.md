# Build the HA API endpoint

Keepalived and HAProxy give the Kubernetes API a single, highly available endpoint: `kube-api.compute.internal` (`10.78.32.3`) on port `8443`.

- **Keepalived** runs on all three nodes and uses VRRP to decide which node holds the virtual IP (VIP). If that node fails, the next-highest priority takes over.
- **HAProxy** runs on all three nodes, listens on `8443` and load-balances to the API servers on `6443`. It health-checks each one on `/readyz` and stops sending traffic to any that aren't ready.

For how each part works and why it's set up this way, see [HAProxy](../../kb/haproxy.md) and [Keepalived](../../kb/keepalived.md).

The VIP stays up as long as any node is up, but etcd needs two of three nodes, so the cluster tolerates losing one.

## Layout

| Node | IP address | Keepalived config | State | Priority |
| :-- | :-- | :-- | :-- | :-- |
| kube-api (VIP)| 10.78.32.3 | n/a | n/a | n/a |
| kube-node-01 | 10.78.32.4 | `ha/keepalived-kube-node-01.conf` | MASTER | 101 |
| kube-node-02 | 10.78.32.5 | `ha/keepalived-kube-node-02.conf` | BACKUP | 100 |
| kube-node-03 | 10.78.32.6 | `ha/keepalived-kube-node-03.conf` | BACKUP | 99 |

All nodes use the interface `enp1s0`. HAProxy is set up before Keepalived, because Keepalived's health check goes through HAProxy.

## 1. Install the packages (all nodes)

```bash
sudo rpm-ostree install keepalived haproxy
sudo systemctl reboot
```

## 2. Configure HAProxy (all nodes)

### Back up the default config

```bash
sudo mv /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bck
```

### Install the config from this repo

[`ha/haproxy.cfg`](../../../ha/haproxy.cfg) is the same on all three nodes.

```bash
sudo curl -fsSL -o /etc/haproxy/haproxy.cfg \
    https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/ha/haproxy.cfg
```

### Validate it

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg
```

### Allow HAProxy to use ports 8443 and 6443 under SELinux

```bash
sudo setsebool -P haproxy_connect_any 1
```

### Start it

```bash
sudo systemctl enable --now haproxy.service
```

## 3. Install the health check script (all nodes)

[`ha/check_apiserver.sh`](../../../ha/check_apiserver.sh) checks that the API answers through the local HAProxy.

```bash
sudo curl -fsSL -o /etc/keepalived/check_apiserver.sh \
    https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/ha/check_apiserver.sh
sudo chmod +x /etc/keepalived/check_apiserver.sh
```

## 4. Configure Keepalived (each node gets its own config)

### Back up the default config

```bash
sudo mv /etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf.bck
```

### Install this node's config

Node 1 is shown. On nodes 2 and 3, change `kube-node-01` to that node's name.

```bash
sudo curl -fsSL -o /etc/keepalived/keepalived.conf \
    https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/ha/keepalived-kube-node-01.conf
```

### Validate it

```bash
sudo keepalived -t -f /etc/keepalived/keepalived.conf
```

### Start it

```bash
sudo systemctl enable --now keepalived.service
```

## 5. Verify

On node 1, check that it holds the VIP:

```bash
ip -4 addr show enp1s0 | grep 10.78.32.3
```

Then test the endpoint:

```bash
curl -k https://kube-api.compute.internal:8443
```

At this stage, an **empty reply or connection reset is expected**. HAProxy is up, but no API server exists until the cluster is bootstrapped, so every backend is DOWN.

| Result | Meaning |
| :-- | :-- |
| Empty reply / reset | Working. The backends are DOWN until `kubeadm init` |
| Connection refused | HAProxy isn't listening, or the VIP isn't on this node |
| Timeout | A problem with the VIP or the network |

The backends go UP after the cluster is bootstrapped. Watch them with:

```bash
sudo journalctl -u haproxy.service -f
```
