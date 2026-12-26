# 7. Install Veeam Kasten

Veeam Kasten backs up the cluster to a Cloudflare R2 bucket: the apps, their Ceph volumes, and etcd.

| Setting | Value |
| :-- | :-- |
| Chart | `kasten/k10` from `https://charts.kasten.io/` |
| Version | 9.0.13 |
| Namespace | `kasten-io` |
| Backup location | Cloudflare R2, through [`kasten/setup/r2-profile.yaml`](../kasten/setup/r2-profile.yaml) |
| etcd Blueprint | [`kasten/setup/etcd-blueprint.yaml`](../kasten/setup/etcd-blueprint.yaml) |
| Values | [`kasten/values.yaml`](../kasten/values.yaml): token login |
| Dashboard | `https://kasten.home.xato.dev/`, through the shared Gateway |
| Policies | [`kasten/policies/`](../kasten/policies/) |

## Before you start

- An R2 bucket, and an R2 API token with **Object Read & Write** access to it. Note the token's **Access Key ID** and **Secret Access Key**, and your Cloudflare **account ID**.
- Fill in the bucket name and account ID in [`kasten/setup/r2-profile.yaml`](../kasten/setup/r2-profile.yaml), and push the change.

## Install the CSI snapshot support (node 1)

Kasten snapshots Ceph volumes through Kubernetes' volume snapshot API, which isn't installed by default. Install its CRDs and controller:

```bash
kubectl apply -k "https://github.com/kubernetes-csi/external-snapshotter//client/config/crd?ref=v8.7.1"
kubectl apply -k "https://github.com/kubernetes-csi/external-snapshotter//deploy/kubernetes/snapshot-controller?ref=v8.7.1"
kubectl -n kube-system get pods -l app.kubernetes.io/name=snapshot-controller
```

Then update the Rook cluster, so it creates the `ceph-block` VolumeSnapshotClass with Kasten's annotation:

```bash
helm upgrade rook-ceph-cluster rook-release/rook-ceph-cluster \
    --version v1.21.5 \
    --namespace rook-ceph \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/rook/cluster-values.yaml
kubectl get volumesnapshotclass
```

## Run Kasten's pre-flight checks (node 1)

These check that the cluster meets Kasten's requirements, then test a snapshot and restore on `ceph-block`:

```bash
curl -s https://docs.kasten.io/downloads/9.0.13/tools/k10_primer.sh | bash
curl -s https://docs.kasten.io/downloads/9.0.13/tools/k10_primer.sh | bash /dev/stdin csi -s ceph-block
```

## Install Kasten (node 1)

```bash
helm repo add kasten https://charts.kasten.io/
helm repo update
helm install k10 kasten/k10 \
    --version 9.0.13 \
    --namespace kasten-io \
    --create-namespace \
    --values https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kasten/values.yaml
kubectl -n kasten-io get pods --watch
```

Wait for all the pods to be `Running`.

The values turn on token login. The dashboard is reachable from the network through the Gateway, so without a login anyone who can reach it could change or delete backups.

## Add the R2 location profile (node 1)

Store the R2 credentials in a Secret. This is created from the command line so the credentials are never in git:

```bash
kubectl -n kasten-io create secret generic k10-r2-secret \
    --type secrets.kanister.io/aws \
    --from-literal=aws_access_key_id=<access-key-id> \
    --from-literal=aws_secret_access_key=<secret-access-key>
```

Add the profile, and check it shows as valid:

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kasten/setup/r2-profile.yaml
kubectl -n kasten-io get profiles.config.kio.kasten.io
```

## Add the etcd Blueprint (node 1)

Kasten's own etcd Blueprint for kubeadm doesn't work on this cluster. It runs `sh`, `tar` and `rm` inside the etcd pod, and the etcd image for Kubernetes 1.37 (`registry.k8s.io/etcd:3.7.0-0`) has none of them. This repo's Blueprint runs nothing inside the etcd pod. Instead, a separate pod on a control-plane node takes the snapshot with `etcdctl` over the host network, then uploads it to R2.

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kasten/setup/etcd-blueprint.yaml
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kasten/setup/etcd-details.yaml
```

The second file creates the `etcd-backup` namespace and the `etcd-details` Secret in it. The Secret only holds etcd's address and certificate paths on the nodes, not the certificates themselves.

Why etcd needs its own namespace:

- **Kasten backs up namespaces,** and etcd isn't in one it can use. It's a static pod with its data in a folder on each control-plane node, not a volume Kasten can snapshot.
- **A Blueprint runs when Kasten backs up a resource that names it.** The Secret's `kanister.kasten.io/blueprint: etcd-blueprint` annotation is that link, and the Blueprint reads etcd's address and certificate paths from the Secret.
- **A namespace holding only the Secret** gives etcd its own policy, schedule and retention, and restoring it can't touch anything else. Putting the Secret in `kube-system` would mean backing up, and restoring, Cilium, CoreDNS and the rest of `kube-system` with it.

The backup pod itself runs in `kasten-io`, not in `etcd-backup`.

## Open the dashboard

Add the dashboard's route on the shared Gateway, and an account to sign in with:

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kasten/setup/dashboard.yaml
```

- **Route:** the HTTPRoute sends `https://kasten.home.xato.dev/k10/` to Kasten's dashboard Service, and redirects `/` to `/k10/`. That Service is called `gateway`, which is only Kasten's name for it, and unrelated to Gateway API's `Gateway`.
- **Account:** `k10-dashboard-admin` has the `k10-admin` ClusterRole and the `k10-ns-admin` Role in `kasten-io`, which together give full access to Kasten.

Check the route is attached. It should be `Accepted` and `ResolvedRefs`:

```bash
kubectl -n kasten-io describe httproute k10-dashboard
```

Make sure `kasten.home.xato.dev` resolves to the Gateway (see [step 6](06-install-cert-manager.md#point-each-apps-name-at-the-gateway)).

Create a sign-in token. It's valid for 24 hours, after which you create a new one:

```bash
kubectl -n kasten-io create token k10-dashboard-admin --duration=24h
```

Open `https://kasten.home.xato.dev/` and paste the token.

The dashboard has to be on HTTPS. Kasten's login cookie is marked `Secure`, so over plain HTTP the browser throws it away, and the login page keeps coming back.

## Add the backup policies (node 1)

The etcd policy backs up the `etcd-backup` namespace every day, using `cloudflare-r2` as the Blueprint's location profile. It keeps 7 daily, 4 weekly, 12 monthly and 7 yearly backups:

```bash
kubectl apply -f https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/kasten/policies/etcd-backup.yaml
kubectl -n kasten-io get policies.config.kio.kasten.io
```

The policy should show `validation` `Success`.

Create policies for your apps in the dashboard, selecting their namespaces, and turn on export to `cloudflare-r2`. Ceph snapshots stay inside the cluster, so the export is what puts the app data in R2.

To keep a policy made in the dashboard in git, save it to `kasten/policies/`, without the fields the server sets:

```bash
kubectl -n kasten-io get policies.config.kio.kasten.io <name> -o yaml
```

Remove `status`, and these from `metadata`: `uid`, `resourceVersion`, `generation`, `creationTimestamp` and `annotations`. Also remove `createdBy` and `lastModifyHash` from `spec`. A file with a `resourceVersion` can't be applied to a new cluster.

## Check it

Run the etcd policy once from the dashboard (**Run Once**), then check that:

- the run completes in the dashboard
- the backup is in the bucket, under `k10/<cluster-id>/migration/etcd_backups/etcd-backup/<date>/etcd-backup.db.gz`. Kasten adds the `k10/<cluster-id>/migration/` prefix to the Blueprint's path.

The backup pod is called `kanister-job-<random>`, in `kasten-io`, on one of the control-plane nodes. It's deleted when the run finishes. To read its logs, watch for it while the run is going:

```bash
kubectl -n kasten-io get pods -w | grep kanister-job
kubectl -n kasten-io logs <pod> -c background   # etcdctl takes the snapshot
kubectl -n kasten-io logs <pod> -c output       # gzip, then the upload to R2
```

## Notes

- **Immutable backups aren't set up.** Kasten's immutable backups need S3 Object Lock turned on when the bucket is created.
- **etcd backups contain every Secret in the cluster.** Keep access to the R2 bucket as tight as access to `admin.conf`.
- **When Kubernetes moves to a new minor version,** update `backgroundImage` in the Blueprint to the etcd image the new kubeadm uses. Check it with `kubeadm config images list | grep etcd`.
