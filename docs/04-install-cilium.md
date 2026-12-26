# 4. Install Cilium

Cilium is the cluster's network (CNI). It also replaces kube-proxy, which was skipped at bootstrap.

| Setting | Value |
| :-- | :-- |
| Chart | `oci://quay.io/cilium/charts/cilium` |
| Version | 1.20.6 |
| Values | [`cilium/values.yaml`](../cilium/values.yaml) |
| LoadBalancer IPs | `10.78.32.25`–`10.78.32.75`, from [`cilium/lb-ipam.yaml`](../cilium/lb-ipam.yaml) |
| Gateway API | v1.6.3 CRDs (standard channel) |

## What the values set

- `kubeProxyReplacement: true`: Cilium handles Service traffic instead of kube-proxy.
- `k8sServiceHost` / `k8sServicePort`: Cilium connects to the API through the VIP (`10.78.32.3:8443`). This uses the IP, not the hostname, because cluster DNS isn't running until Cilium is. The VIP is in the API server certificate because of `certSANs` in the [kubeadm config](../kubeadm/config.yaml).
- `ipam.mode: kubernetes`: each node's pods get addresses from the range Kubernetes gave that node, out of the `10.244.0.0/16` pod CIDR.
- `l2announcements.enabled: true`: LoadBalancer IPs are announced over ARP on the node network, so they're reachable from outside the cluster. One node at a time answers for each IP, and another takes over if it goes down.
- `k8sClientRateLimit`: raises the agent's API limits to 20 requests a second, with bursts of 40. L2 announcements use Kubernetes leases, which need more than the defaults (5 and 10).
- `gatewayAPI.enabled: true`: Cilium handles Gateway API resources, and creates the `cilium` GatewayClass.

[`cilium/lb-ipam.yaml`](../cilium/lb-ipam.yaml) sets which IPs and which interface are used:

- **IP pool:** `10.78.32.25`–`10.78.32.75`. These are outside the libvirt network's DHCP range (`.100`–`.254`), and clear of the gateway (`.1`), the API VIP (`.3`) and the nodes (`.4`–`.6`).
- **L2 announcement policy:** announces LoadBalancer IPs on `enp1s0`, from any node.

## Install the Gateway API CRDs (node 1)

Cilium only turns on Gateway API support if these CRDs exist when it starts, so install them first:

```bash
for crd in gatewayclasses gateways httproutes referencegrants grpcroutes backendtlspolicies tlsroutes; do
    kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_${crd}.yaml
done
```

## Install it (node 1)

```bash
helm install cilium oci://quay.io/cilium/charts/cilium \
    --version 1.20.6 \
    --namespace kube-system \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/cilium/values.yaml
```

Once the Cilium pods are running, add the IP pool and L2 announcement policy:

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/cilium/lb-ipam.yaml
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

Once all three nodes are `Ready`, restart CoreDNS so its pods spread out, one per node. They were all scheduled on node 1, because it was the only node ready at the time:

```bash
kubectl -n kube-system rollout restart deployment coredns
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
```

Run the same restart if the DNS pods ever end up bunched on one node, for example after a node has been down for more than 5 minutes.

Each node should have its own pod range:

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR
```

The IP pool should show addresses available, and the `cilium` GatewayClass should be `Accepted`:

```bash
kubectl get ciliumloadbalancerippools
kubectl get gatewayclass
```

## Upgrade it later

Change the version and run `helm upgrade` with the same values file:

```bash
helm upgrade cilium oci://quay.io/cilium/charts/cilium \
    --version <new version> \
    --namespace kube-system \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/cilium/values.yaml
```

Read the Cilium upgrade notes first, and upgrade one minor version at a time. They also say which Gateway API version the new Cilium needs, so update the CRDs first if it has changed.
