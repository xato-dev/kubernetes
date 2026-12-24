# 5. Install Rook-Ceph

Rook runs Ceph inside the cluster to give it replicated block storage. Every node stores a copy of the data, so volumes survive losing one node.

| Setting | Value |
| :-- | :-- |
| Charts | `rook-ceph` (operator) and `rook-ceph-cluster`, from `https://charts.rook.io/release` |
| Version | v1.21.5 |
| Operator values | [`rook/operator-values.yaml`](../rook/operator-values.yaml) |
| Cluster values | [`rook/cluster-values.yaml`](../rook/cluster-values.yaml) |
| Ceph disks | `/dev/vdb`, `/dev/vdc` and `/dev/vdd` on each node (9 OSDs in total) |
| StorageClass | `ceph-block` (the default) |

## What the values set

Operator:

- **Privileged Ceph pods:** Fedora CoreOS enforces SELinux, which stops the Ceph pods from changing ownership of their data in `/var/lib/rook` on the host. Without this, the mons crash-loop on their `chown` init container.

Cluster:

- **Disks:** Ceph uses only `/dev/vdb`, `/dev/vdc` and `/dev/vdd` on each node, with one OSD per disk. The OS disk (`/dev/vda`) is never touched.
- **Block storage only:** one pool that keeps 3 copies of the data, one on each node, with the `ceph-block` StorageClass. The chart's shared filesystem and object store are turned off.
- **Toolbox:** a pod with the `ceph` command, for checking the cluster's health.

## Before you start

Each node needs three blank disks attached as `/dev/vdb`, `/dev/vdc` and `/dev/vdd`, for Ceph to store data on.

On each node, check that the disks are there and blank (no partitions or filesystem):

```bash
lsblk -f /dev/vdb /dev/vdc /dev/vdd
```

## Install the operator (node 1)

```bash
helm repo add rook-release https://charts.rook.io/release
helm repo update
helm install rook-ceph rook-release/rook-ceph \
    --version v1.21.5 \
    --namespace rook-ceph \
    --create-namespace \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/rook/operator-values.yaml
```

Wait for the operator to be `Running`:

```bash
kubectl -n rook-ceph get pods -l app=rook-ceph-operator
```

## Create the Ceph cluster (node 1)

```bash
helm install rook-ceph-cluster rook-release/rook-ceph-cluster \
    --version v1.21.5 \
    --namespace rook-ceph \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/rook/cluster-values.yaml
```

This takes a few minutes. Watch the pods come up: 3 mons, 2 mgrs, and 3 OSDs per node.

```bash
kubectl -n rook-ceph get pods -w
```

## Check it

The cluster should report `HEALTH_OK` with 9 OSDs `up` and `in`, 3 under each node:

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd tree
```

`ceph-block` should be listed as the default StorageClass:

```bash
kubectl get storageclass
```

Test it with a small volume:

```bash
kubectl create -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ceph-test
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
EOF
kubectl get pvc ceph-test
kubectl delete pvc ceph-test
```

The claim should show `Bound`.

## Upgrade it later

Upgrade the operator first, then the cluster chart, using the same version for both:

```bash
helm repo update
helm upgrade rook-ceph rook-release/rook-ceph --version <new version> \
    --namespace rook-ceph \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/rook/operator-values.yaml
helm upgrade rook-ceph-cluster rook-release/rook-ceph-cluster --version <new version> \
    --namespace rook-ceph \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/rook/cluster-values.yaml
```

Read the Rook upgrade guide first, and upgrade one minor version at a time.
