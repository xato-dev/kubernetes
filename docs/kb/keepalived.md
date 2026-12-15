# Keepalived

Keepalived runs on every node and makes sure exactly one node holds the virtual IP (VIP) `10.78.32.3`. If that node fails, another one takes the VIP over, usually within seconds.

Configs: [`ha/keepalived-kube-node-01.conf`](../../ha/keepalived-kube-node-01.conf), [`-02`](../../ha/keepalived-kube-node-02.conf), [`-03`](../../ha/keepalived-kube-node-03.conf)

## How the VIP moves: VRRP

Keepalived uses VRRP (Virtual Router Redundancy Protocol). The node holding the VIP sends regular "I'm still here" announcements. If the others stop hearing them, the node with the highest priority among them takes over.

| Node | IP address | Starting state | Priority |
| :-- | :-- | :-- | :-- |
| VIP | 10.78.32.3 | n/a | n/a |
| kube-node-01 | 10.78.32.4 | MASTER | 101 |
| kube-node-02 | 10.78.32.5 | BACKUP | 100 |
| kube-node-03 | 10.78.32.6 | BACKUP | 99 |

`state` is only the starting role. After that, priority decides who holds the VIP.

## The health check: why the VIP moves when the API fails

Keepalived also moves the VIP when the node is up but the API isn't working, using the health check:

```text
vrrp_script check_apiserver {
    script "/etc/keepalived/check_apiserver.sh"
    interval 3
    weight -2
    fall 10
    rise 2
}
```

[`check_apiserver.sh`](../../ha/check_apiserver.sh) asks the local HAProxy for `/readyz`. If it fails 10 times in a row (`fall 10` × `interval 3` = about 30 seconds), the node's priority drops by 2 (`weight -2`):

- node 1 drops from 101 to **99**
- node 2 is still on **100**, so it takes the VIP

Two passes in a row (`rise 2`) restore the original priority.

Before the cluster exists, the check fails on every node, so every priority drops by 2. Node 1 still has the highest, so it keeps the VIP.

## Settings worth knowing

- **`virtual_router_id 51`:** identifies this VRRP group. It must be the same on all three nodes and unique on the network, or two groups would interfere.
- **`interface enp1s0`:** the network interface the VIP is added to and VRRP is sent on.
- **`enable_script_security` and `script_user root`:** Keepalived only runs the health check script if it's owned by root and not writable by other users.
- **`router_id LVS_DEVEL`:** a label for logs and notifications only. It came from the example config and is the same on every node. It's harmless, but a per-node name (or removing it, so the hostname is used) makes logs clearer.

## Authentication isn't security

```text
auth_type PASS
auth_pass 42
```

`PASS` authentication sends the password in plain text, only uses the first 8 characters, and the value is public in this repo. It stops accidental clashes with other VRRP routers on the same network. It doesn't protect anything.

## Preemption

By default, when node 1 recovers, its priority of 101 beats node 2's 100, so it takes the VIP back. That's a second, unnecessary switchover.

`nopreempt` stops this, so the VIP stays where it is until that node fails. It only works if **every** node starts as `state BACKUP`, so node 1 would need changing from `MASTER`. Not set in this lab.

## Useful commands

```bash
ip -4 addr show enp1s0 | grep 10.78.32.3     # does this node hold the VIP?
sudo journalctl -u keepalived.service -f      # watch state changes (MASTER/BACKUP)
sudo keepalived -t -f /etc/keepalived/keepalived.conf   # check the config for errors
```
