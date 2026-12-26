# Cluster audit: 2026-12-26

> **This audit was carried out by an AI.** It was done by Claude (model Claude Opus 5.5), Anthropic's AI model, working in Claude Code. The cluster's owner asked for it. Claude ran read-only commands against the live cluster, its Ceph cluster and the Cloudflare R2 bucket, then wrote this report. Nothing was changed during the audit. The findings and recommendations are Claude's own: check them before acting on them.

## Scope

| | |
| :-- | :-- |
| Date | 2026-12-26 |
| Cluster | 3 nodes, all control plane and worker, on Fedora CoreOS 45 (KVM/libvirt VMs, 8 vCPU and 24 GiB each) |
| Kubernetes | v1.37.4 (kubeadm), CRI-O 1.37.4 |
| Components | Cilium 1.20.6, Rook-Ceph v1.21.5 (Ceph 20.2.4), Veeam Kasten 9.0.13, cert-manager v1.22.0 |
| Looked at | Resource use and reservations, workload health, leftover objects, Ceph, etcd, API server and kubelet settings, Pod Security, network policies, RBAC, certificates, backups |
| Standard | What a production deployment would need, scaled to a three-node homelab |

## Summary

The cluster is healthy: every pod is running, Ceph and etcd are healthy, and the first etcd backup to R2 completed. The weaknesses are in data protection, monitoring and resource sizing, not in anything currently broken.

The cluster is over-reserved, not over-used. Pods reserve up to 78% of each node's CPU and 71% of its memory, but use about 4% of the CPU and 10% of the memory. Most of the reservation is Rook-Ceph's defaults.

## Highest percentages

| What | Highest | Actually used |
| :-- | :-- | :-- |
| CPU reserved (requests) | 78% (node-02) | about 4% (0.3 of 8 cores) |
| Memory reserved (requests) | 71% (node-02) | about 10% (2.6 of 24 GiB) |
| Memory limits | 99% (node-02 and node-03) | n/a |
| Ceph usable space promised to PVCs | 73% (70 of 96 GiB) | 0.3% |
| Root disk | 13% | n/a |
| etcd database | 36 MB of a 2.1 GB quota | n/a |

Because the scheduler goes by requests, only about 1.8 cores and 7 GiB are left for apps on each node.

### Reserved and used, by namespace

| Namespace | CPU requested | CPU used | Memory requested | Memory used |
| :-- | --: | --: | --: | --: |
| rook-ceph | 15.66 | 0.25 | 42.4 GiB | 2.1 GiB |
| kasten-io | 0.50 | 0.04 | 3.9 GiB | 1.1 GiB |
| kube-system | 2.15 | 0.56 | 0.4 GiB | 3.6 GiB |
| cert-manager | 0 | 0 | 0 | 68 MiB |

## High priority

### 1. The etcd backups in R2 contain every Secret in plain text

Encryption at rest isn't configured (`--encryption-provider-config` isn't set on the API server). Each nightly etcd snapshot therefore holds every Secret in plain text, readable by anyone with access to the bucket:

- the R2 access keys
- the Cloudflare API token
- Kasten's `k10-cluster-passphrase`
- every service account token

**Recommendation:** turn on Secret encryption with an `EncryptionConfiguration` (`secretbox` or `aescbc`), then rewrite the existing Secrets so they're stored encrypted. Keep the encryption key outside the cluster, for example in a password manager, because restoring etcd needs it.

### 2. Backups can be deleted from inside the cluster

The R2 keys Kasten uses can delete objects, and the bucket doesn't have Object Lock. Ransomware or a mistake inside the cluster could remove every backup.

**Recommendation:** create a new bucket with Object Lock and set Kasten's immutability period on the location profile. Object Lock can only be turned on when a bucket is created. A cheaper alternative is an R2 lifecycle rule plus a second, read-only copy.

### 3. Kasten can't recover itself

There's no Kasten disaster recovery policy. Kasten's restore points are stored on Ceph inside the cluster, so if the cluster is lost, a new Kasten install doesn't know what's in R2. The etcd snapshot can still be restored by hand, but app backups would be hard to use.

**Recommendation:** turn on Kasten DR (Settings → Disaster Recovery), pointing at `cloudflare-r2`. Store its passphrase outside the cluster.

### 4. There's no monitoring or alerting

There's no metrics-server, Prometheus or alerting. The current Ceph `HEALTH_WARN`, a failed nightly backup or a full disk would all go unnoticed.

**Recommendation, sized for this cluster:**

- metrics-server
- kube-prometheus-stack with 7-day retention on a 10 GiB volume
- Rook's Ceph metrics turned on (`monitoring.enabled`)
- Alertmanager sending to email or ntfy, with alerts for:
  - Ceph health
  - a backup not completing within 26 hours
  - certificate expiry
  - node pressure

### 5. Rook reserves far more than it uses

Rook-Ceph reserves 15.7 cores and 42 GiB, and uses 0.25 cores and 2.2 GiB. Its defaults are sized for physical storage servers:

| Pod | Reserves | Uses |
| :-- | :-- | :-- |
| OSD (9 of them) | 1.1 cores, 4.1 GiB each | about 0.01 cores, 110 MiB each |
| mon (3) | 1.1 cores, 1.1 GiB each | about 0.01 cores, 130 MiB each |
| mgr (2) | 0.7 cores, 652 MiB each | about 0.03 cores, 190 MiB each |

**Recommendation, in `rook/cluster-values.yaml`:**

| Pod | Request | Limit |
| :-- | :-- | :-- |
| OSD | 250m CPU, 1.5 GiB | 3 GiB |
| mon | 100m CPU, 512 MiB | 1 GiB |
| mgr | 100m CPU, 512 MiB | n/a |

That frees about 12 cores and 25 GiB across the cluster. Rook then sets each OSD's memory target from its limit (it's 4 GiB now).

## Medium priority

### 6. No memory is kept back for the OS or the kubelet

`systemReserved` and `kubeReserved` aren't set, and eviction starts at only 100 MiB free. The API servers use about 850 MiB each and reserve nothing, and memory limits are 99% committed. Under memory pressure, the kernel could kill etcd or the API server rather than an app.

**Recommendation:** in the kubelet configuration (through kubeadm), set:

- `systemReserved`: 500m CPU, 1 GiB
- `kubeReserved`: 500m CPU, 1 GiB
- `evictionHard`: `memory.available: 500Mi`

### 7. Both CoreDNS pods are on node-01

If node-01 goes down, DNS stops for the whole cluster until the pods are rescheduled.

**Recommendation:** add a `topologySpreadConstraint` across nodes to the CoreDNS deployment. A `rollout restart` spreads them for now.

### 8. No Pod Security levels are set

No namespace has a Pod Security label, so any pod can run privileged, with host access, in any namespace.

**Recommendation:**

- Set `baseline` as the cluster default, with an admission configuration on the API server.
- Use `restricted` for app namespaces.
- Label `kube-system`, `rook-ceph` and `kasten-io` as `privileged` on purpose. They need it: 25 Rook pods are privileged, and Kasten's etcd backup pod uses the host network.

### 9. There's no API audit log

There's no record of who changed or read what in the cluster.

**Recommendation:** an audit policy that logs metadata for every request, and request bodies for Secrets and RBAC changes. Rotate the log at 100 MB, keeping 5 files.

### 10. Nodes reboot without stopping pods first

The staggered Zincati update windows (Monday, Wednesday and Friday at 02:00) stop nodes rebooting together. But `shutdownGracePeriod` is 0, and nothing drains a node first. Ceph OSDs, etcd and the API server are killed abruptly on every OS update.

**Recommendation:**

- Set `shutdownGracePeriod: 60s` and `shutdownGracePeriodCriticalPods: 20s` in the kubelet configuration.
- Later, drain each node before it reboots, with Zincati's fleet_lock or a tool such as kured. Rook's PodDisruptionBudgets only take effect when a node is drained.

### 11. Ceph warns about outdated client keys

Ceph reports `HEALTH_WARN`: the four CSI client keys use an outdated cipher (`aes`), and the mons still allow it.

**Recommendation:** rotate the keys to the newer key type, then stop the mons allowing the old one. Check the exact steps against Rook 1.21's documentation first.

### 12. Kasten's volumes are oversized

Kasten's default volumes promise 70 GiB (73% of Ceph's 96 GiB of usable space), for an install using a few hundred MB. They're thin-provisioned, so nothing is used yet, but Ceph would fill up before they did.

**Recommendation:** set Kasten's `catalog`, `jobs` and `logging` volumes to 5 GiB each in `kasten/values.yaml` at the next rebuild. Volumes can't be shrunk in place.

## Low priority

- **Node ports are reachable from the host network.** etcd (2379 and 2380), the kubelet (10250) and Cilium's health and metrics ports answer from the libvirt network. They all require mTLS or are read-only. Cilium's host firewall, or nftables rules in Butane, could limit them to the node subnet.
- **`seccompDefault` is off.** Turning it on in the kubelet configuration gives every container the runtime's default seccomp profile, with no app changes needed.
- **Ceph treats the virtual disks as HDDs.** virtio disks report themselves as spinning disks, so Ceph tunes for HDDs. If the host's disks are SSD or NVMe, set the device class to `ssd` in Rook.
- **Ceph replication shares the one network.** It runs on the same network card as everything else. The host already has a `vnet-storage` network (10.0.2.0/24) the VMs don't use. A second network card on each VM, and Rook's `network.addressRanges`, would move it there.
- **Cilium uses VXLAN tunnelling.** All nodes are on one layer 2 network, so `routingMode: native` with `autoDirectNodeRoutes` and `bpf.masquerade` would be simpler and faster. This is best changed at a rebuild.
- **Hubble is on, but you can't see it.** The relay and UI aren't installed. Turning them on gives network flow visibility, which helps when writing NetworkPolicies.
- **Certificates expire on 2027-12-24.** kubeadm renews them on every upgrade, so upgrading Kubernetes at least once a year is enough.

## Leftover resources

Almost nothing is left over:

- **Test namespaces:** none remain.
- **Kasten pre-flight leftovers:** none.
- **Orphaned storage:** no released volumes or old volume snapshots.

What remains is normal:

- 23 old ReplicaSets, kept by Kubernetes as rollout history (10 per Deployment by default)
- 3 completed `osd-prepare` jobs, which Rook keeps on purpose
- the `cilium-secrets` namespace, which belongs to Cilium

The kube-apiserver restarts (2 to 5 per node) all happened at boot on 2026-12-25, while etcd was starting. They aren't ongoing.

## Limits of a single-host homelab

All three nodes run on one physical host, and Ceph's virtual disks are on the same physical storage. Ceph's three-way replication protects against a VM failing, not the hardware. A production deployment would use at least three physical hosts. Here, the off-site backups to R2 are what cover a hardware failure, which is why items 1 to 3 matter most.

## Already production-grade

- Highly available control plane, with a virtual IP that any node can hold
- Staggered OS updates
- Pinned chart and image versions, with no `:latest` image tags
- An admin certificate that isn't in `system:masters`
- Anonymous access refused, and kubelet webhook authentication and authorization on
- Trusted TLS from Let's Encrypt, with a hostname-limited dashboard route
- Off-site etcd backups, with a tested Blueprint

## Suggested order

1. Encryption at rest and Kasten DR. These close the biggest risk, and should be in place before backups build up.
2. Right-size Rook and add kubelet reservations. This frees about 12 cores and 25 GiB, and protects the control plane.
3. Monitoring and alerting, so the remaining issues, and new ones, get noticed.
4. Pod Security labels and the API audit log.
