# 4. Install Cilium

Cilium is the cluster's network (CNI). It also replaces kube-proxy, which was skipped at bootstrap.

| Setting | Value |
| :-- | :-- |
| Chart | `oci://quay.io/cilium/charts/cilium` |
| Version | 1.20.6 |
| Values | [`cilium/values.yaml`](../cilium/values.yaml) |

## What the values set

- `kubeProxyReplacement: true`: Cilium handles Service traffic instead of kube-proxy.
- `k8sServiceHost` / `k8sServicePort`: Cilium connects to the API through the VIP (`10.78.32.3:8443`). This uses the IP, not the hostname, because cluster DNS isn't running until Cilium is. The VIP is in the API server certificate because of `--apiserver-cert-extra-sans` at bootstrap.
- `ipam.mode: kubernetes`: each node's pods get addresses from the range Kubernetes gave that node, out of the `10.244.0.0/16` pod CIDR.

## Install it (node 1)

Download the values file:

```bash
curl -fsSL -o cilium-values.yaml \
    https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/cilium/values.yaml
```

Install the chart:

```bash
helm install cilium oci://quay.io/cilium/charts/cilium \
    --version 1.20.6 \
    --namespace kube-system \
    --values cilium-values.yaml
```

## Check it

Wait for the Cilium pods to be `Running`, one agent per node:

```bash
kubectl -n kube-system get pods -l app.kubernetes.io/part-of=cilium -o wide
```

The nodes should change to `Ready`, and CoreDNS should start:

```bash
kubectl get nodes
kubectl -n kube-system get pods -l k8s-app=kube-dns
```

Each node should have its own pod range:

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR
```

## Upgrade it later

Change the version and run `helm upgrade` with the same values file:

```bash
helm upgrade cilium oci://quay.io/cilium/charts/cilium \
    --version <new version> \
    --namespace kube-system \
    --values cilium-values.yaml
```

Read the Cilium upgrade notes first, and upgrade one minor version at a time.
