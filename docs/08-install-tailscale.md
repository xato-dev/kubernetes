# 8. Install Tailscale

Tailscale gives private access to the cluster's apps from anywhere, without exposing them to the internet. The Tailscale operator runs a subnet router in the cluster. Devices on the tailnet reach the shared Gateway through it, and still get the Gateway's trusted Let's Encrypt certificate. Kasten stays reachable only this way.

| Setting | Value |
| :-- | :-- |
| Chart | `tailscale-operator` from `https://pkgs.tailscale.com/helmcharts` |
| Version | 1.106.6 |
| Namespace | `tailscale` |
| Values | [`tailscale/values.yaml`](../tailscale/values.yaml) |
| Subnet router | [`tailscale/connector.yaml`](../tailscale/connector.yaml): `homelab-subnet`, advertising `10.78.32.25/32` |
| Tags | `tag:k8s-operator` (the operator), `tag:k8s` (the router) |

## How a request gets to an app

1. A tailnet device looks up `kasten.home.xato.dev`. The Cloudflare record answers `10.78.32.25`.
2. `10.78.32.25` is a private address, but the tailnet has a route to it, so the device sends the request over Tailscale to the `homelab-subnet` router.
3. The router pod passes it on to the Gateway, which serves it with the `*.home.xato.dev` certificate.

Only the Gateway's address is advertised, not the node network (`10.78.32.0/24`). The tailnet can reach the apps, but not the nodes' SSH, etcd or kubelet ports.

## Before you start (Tailscale admin console)

**1. Add the tags and route approval to the tailnet policy file:**

```json
"tagOwners": {
  "tag:k8s-operator": [],
  "tag:k8s": ["tag:k8s-operator"]
},
"autoApprovers": {
  "routes": {
    "10.78.32.25/32": ["tag:k8s"]
  }
}
```

- `tag:k8s-operator` is the operator's own tag. `tag:k8s` is the tag it gives the devices it creates, such as the router, so the operator has to own it.
- `autoApprovers` approves the router's route automatically. Without it, you approve the route by hand in the admin console.

**2. Create an OAuth client** (Settings → OAuth clients) with the write scopes Tailscale's operator guide lists (Devices Core, Auth Keys and Services), and the tag `tag:k8s-operator`. Note its **client ID** and **client secret**.

## Install the operator (node 1)

Store the OAuth client in a Secret. This is created from the command line so the credentials are never in git:

```bash
kubectl create namespace tailscale
kubectl -n tailscale create secret generic operator-oauth \
    --from-literal=client_id=<client-id> \
    --from-literal=client_secret=<client-secret>
```

Install the operator:

```bash
helm repo add tailscale https://pkgs.tailscale.com/helmcharts
helm repo update
helm install tailscale-operator tailscale/tailscale-operator \
    --version 1.106.6 \
    --namespace tailscale \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/tailscale/values.yaml
kubectl -n tailscale get pods
```

The values give the images' full names, `docker.io/tailscale/...`. CRI-O on Fedora CoreOS won't pull a short name such as `tailscale/k8s-operator`, and the pod fails with `short name mode is enforcing`.

The operator shows up in the admin console as `tailscale-operator`, tagged `tag:k8s-operator`.

## Add the subnet router (node 1)

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/tailscale/connector.yaml
kubectl get connector homelab-subnet
```

The Connector should be `ConnectorReady` `True`, with `SUBNETROUTES` `10.78.32.25/32`. The operator runs the router as a pod called `ts-homelab-subnet-<random>-0`, in `tailscale`.

## Check it

In the admin console, `homelab-subnet` should be tagged `tag:k8s`, with the route `10.78.32.25/32` approved. From this cluster's side:

```bash
tailscale status --json | grep -A3 PrimaryRoutes
```

Then, on a tailnet device off the home network, for example a phone on mobile data, open `https://kasten.home.xato.dev/`. The Kasten login page should load, with a trusted certificate.

On a Linux device, routes from the tailnet are only used with `tailscale set --accept-routes`. Phones and tablets use them by default. A machine on the home network doesn't need the route.

## Notes

- **The router pods are privileged.** They need to change network settings, such as turning on IP forwarding. When Pod Security levels are added, label `tailscale` as `privileged` on purpose.
- **There's only one router.** If its node goes down, remote access stops until the pod is rescheduled, after about 5 minutes. `spec.replicas: 2` in the Connector runs a second router on another node, and Tailscale fails over between them.
- **Limit who can reach the Gateway.** The policy file's access rules decide which tailnet users and devices can use the route. Allow only what's needed, for example only TCP 443 to `10.78.32.25`.
- **The route has to follow the Gateway.** If the Gateway's address changes after a rebuild, update `advertiseRoutes`, `autoApprovers` and the Cloudflare DNS record.
- **Upgrading from an install with the OAuth client in Helm values:** Helm deletes the `operator-oauth` Secret it created when the values no longer include the credentials. Before the first `helm upgrade` with this repo's values, tell Helm to keep it:

  ```bash
  kubectl -n tailscale annotate secret operator-oauth helm.sh/resource-policy=keep
  ```
