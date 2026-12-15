# HAProxy

HAProxy runs on every node and load-balances the Kubernetes API. It listens on port `8443` and forwards to the API servers on `6443`, sending traffic only to the ones that are ready.

Config: [`ha/haproxy.cfg`](../../ha/haproxy.cfg)

## Why port 8443 and not 6443?

Each node's API server already listens on `6443`, so HAProxy can't use that port on the same node. Clients connect to the VIP on `8443`, and HAProxy passes them on to `6443` on one of the nodes.

## Why TCP mode?

`mode tcp` means HAProxy passes the encrypted connection straight through without decrypting it. The API server needs the TLS connection from the client itself, because Kubernetes authenticates clients by their certificates. If HAProxy terminated TLS, the API server would never see the client certificate.

## Health checks

```text
option httpchk
http-check connect ssl
http-check send meth GET uri /readyz
http-check expect status 200
```

Although traffic is passed through as TCP, the health check is a real HTTPS request. HAProxy opens a TLS connection to each API server, asks for `/readyz` and only counts the server as healthy if it answers `200`.

### Why `/readyz` and not `/healthz`?

`/readyz` reports whether the API server is ready to serve traffic, so a node drops out of rotation during startup or when its etcd check fails. `/healthz` is deprecated upstream in favour of `/livez` and `/readyz`. The kubeadm HA example still uses `/healthz`. I've chosen `/readyz` because it's the recommended readiness probe.

## Server options

```text
server kube-node-01.compute.internal 10.78.32.4:6443 check verify none inter 3s fall 3 rise 2
```

| Option | Meaning |
| :-- | :-- |
| `check` | Turn on health checks, using the `httpchk` rules above |
| `verify none` | Don't verify the API server's certificate during the health check. It's signed by the cluster's own CA, which HAProxy doesn't have |
| `inter 3s` | Check every 3 seconds |
| `fall 3` | Mark the server DOWN after 3 failed checks in a row (about 9 seconds) |
| `rise 2` | Mark it UP again after 2 successful checks in a row |

## Other settings worth knowing

- **`balance roundrobin`:** new connections are spread evenly across healthy API servers.
- **`timeout client 10m` / `timeout server 10m`:** long timeouts, because Kubernetes clients hold open "watch" connections that can sit idle for minutes. Short timeouts would keep cutting them.
- **`option redispatch` and `retries 3`:** if a connection to a server fails, try again, on a different server if needed.
- **`log stdout format raw local0`:** HAProxy logs to standard output, which systemd sends to the journal. Read them with `journalctl -u haproxy.service`.
- **`ssl-default-server-ciphers PROFILE=SYSTEM`:** this applies to the TLS health checks, so it's used. `ssl-default-bind-ciphers` does nothing here, because HAProxy doesn't accept TLS connections itself.
- **`mode tcp` and `option tcplog` in the frontend and backend** repeat what `defaults` already sets. They're harmless.

## SELinux

```bash
sudo setsebool -P haproxy_connect_any 1
```

By default, SELinux only lets HAProxy use standard web ports. This boolean allows it to listen on `8443` and connect to `6443`. `-P` makes the setting survive reboots.

## Before the cluster exists

Before `kubeadm init`, no API servers are running, so every backend is DOWN, and a request to the VIP gets an empty reply or a connection reset. That's expected. The backends go UP as each control plane starts.
