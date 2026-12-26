# 6. Install cert-manager and the HTTPS Gateway

cert-manager gets TLS certificates from Let's Encrypt, and renews them. It proves control of `xato.dev` with DNS-01 challenges: it adds a TXT record in Cloudflare, Let's Encrypt checks it, and cert-manager removes it. Nothing has to be reachable from the internet.

The shared Gateway serves every app in the cluster over HTTPS, with one wildcard certificate for `*.home.xato.dev`.

| Setting | Value |
| :-- | :-- |
| Chart | `oci://quay.io/jetstack/charts/cert-manager` |
| Version | v1.22.0 |
| Namespace | `cert-manager` |
| Values | [`cert-manager/values.yaml`](../cert-manager/values.yaml) |
| Issuers | [`cert-manager/cluster-issuers.yaml`](../cert-manager/cluster-issuers.yaml): `letsencrypt-staging` and `letsencrypt-prod` |
| Gateway | [`gateway/main-gateway.yaml`](../gateway/main-gateway.yaml): `gateways/main` |
| Certificate | `*.home.xato.dev` |

## What the values set

- `crds.enabled: true`: the chart installs cert-manager's CRDs, so they upgrade with it.
- `dns01RecursiveNameservers`: before Let's Encrypt checks a challenge, cert-manager looks up the TXT record itself. This asks Cloudflare's resolvers (`1.1.1.1` and `1.0.0.1`) directly, so the lookup doesn't wait on caches in the cluster, libvirt or the ISP.

## Before you start

- A Cloudflare API token for `xato.dev`, with **Zone → DNS → Edit** and **Zone → Zone → Read** permissions, limited to the `xato.dev` zone.

## Install cert-manager (node 1)

```bash
helm install cert-manager oci://quay.io/jetstack/charts/cert-manager \
    --version v1.22.0 \
    --namespace cert-manager \
    --create-namespace \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/cert-manager/values.yaml
kubectl -n cert-manager get pods
```

## Add the Let's Encrypt issuers (node 1)

Store the Cloudflare API token in a Secret. This is created from the command line so the token is never in git:

```bash
kubectl -n cert-manager create secret generic cloudflare-api-token \
    --from-literal=api-token=<cloudflare-api-token>
```

Add the issuers, and check they're `READY` `True`:

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/cert-manager/cluster-issuers.yaml
kubectl get clusterissuers
```

## Create the shared Gateway (node 1)

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/gateway/main-gateway.yaml
```

This creates:

- **The `*.home.xato.dev` certificate,** from `letsencrypt-prod`. It's stored in the `wildcard-home-xato-dev-tls` Secret in `gateways`, and renewed before it expires.
- **The `main` Gateway.** Cilium gives it a LoadBalancer IP from the pool. Its HTTPS listener on port 443 uses the certificate, and accepts HTTPRoutes from any namespace for names under `home.xato.dev`.
- **An HTTP-to-HTTPS redirect.** The HTTP listener on port 80 only redirects. No app can attach to it.

The certificate takes a minute or two. Check it's `READY` `True`, and the Gateway is `PROGRAMMED` `True` with an address from `10.78.32.25`–`10.78.32.75`:

```bash
kubectl -n gateways get certificate
kubectl -n gateways get gateway main
```

## Point each app's name at the Gateway

Each app's name has to resolve to the Gateway's address. The certificate doesn't depend on this: DNS-01 only needs the TXT records cert-manager creates in Cloudflare.

**This cluster uses a DNS record in Cloudflare** for each app: an `A` record pointing at the Gateway's address, set to **DNS only** (not proxied). Cloudflare can't proxy to a private address. The record is public, but the address is private, so the app is still only reachable from the home network, or over Tailscale.

| Name | Type | Content | Proxy |
| :-- | :-- | :-- | :-- |
| `kasten.home.xato.dev` | `A` | `10.78.32.25` (the Gateway's address) | DNS only |

**To test before adding the record,** put the name in `/etc/hosts` on the machine that opens the app:

```text
10.78.32.25  kasten.home.xato.dev
```

Remove the line once the record exists. Otherwise it overrides DNS, and goes stale if the Gateway's address changes.

**For apps that should be reachable from the internet,** use a Cloudflare Tunnel instead (a future step).

**Kasten stays internal.** It isn't exposed to the internet, through a tunnel or otherwise: anyone who reaches the dashboard can change or delete backups. For access from outside the home network, it's reached over Tailscale (see [step 8](08-install-tailscale.md)). The tailnet routes to the Gateway's address, and the browser still gets the Gateway's trusted certificate, so access is private and still uses TLS.

## Check it

If a certificate stays `READY` `False`, follow it through cert-manager's resources. The last one usually says what's wrong, such as a token without the right permissions:

```bash
kubectl -n gateways describe certificate wildcard-home-xato-dev
kubectl -n gateways get certificaterequests,orders,challenges
```

## Notes

- **Test with staging first** when changing the certificate or issuers. Let's Encrypt production limits how often the same certificate can be issued. Set `issuerRef.name` to `letsencrypt-staging`, check it issues, then set it back. Staging certificates aren't trusted by browsers.
- **The Gateway's address isn't fixed.** It's the first free address in the pool, so after a rebuild it may change, and the DNS records need updating to match.
