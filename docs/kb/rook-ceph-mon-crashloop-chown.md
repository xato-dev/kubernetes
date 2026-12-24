# Rook-Ceph mon pods in CrashLoopBackOff on the `chown-container-data-dir` init container

## Environment

- Fedora CoreOS 45 (SELinux enforcing)
- Kubernetes 1.37 with CRI-O 1.37
- Rook v1.21.5 (`rook-ceph` and `rook-ceph-cluster` Helm charts)
- Rook operator installed without `hostpathRequiresPrivileged: true`

## Issue

- After installing the `rook-ceph-cluster` chart, the mon pods (`rook-ceph-mon-a`, `-b`, `-c`) never start and go into `CrashLoopBackOff`.
- The failing container is the init container `chown-container-data-dir`, which fails with `Permission denied`.
- No OSDs or managers are created, because the mons never form quorum.
- Setting `hostpathRequiresPrivileged: true` on the operator afterwards does not fix the existing mon pods on its own.

## Resolution

1. Set `hostpathRequiresPrivileged: true` on the operator, keeping its other settings:

   ```bash
   helm upgrade rook-ceph rook-release/rook-ceph \
       --version v1.21.5 \
       --namespace rook-ceph \
       --reuse-values \
       --set hostpathRequiresPrivileged=true
   ```

2. Check that the operator now has the setting:

   ```bash
   kubectl -n rook-ceph get deploy rook-ceph-operator -o yaml | grep -A1 ROOK_HOSTPATH_REQUIRES_PRIVILEGED
   ```

   Expected output:

   ```
   - name: ROOK_HOSTPATH_REQUIRES_PRIVILEGED
     value: "true"
   ```

3. Delete the existing mon deployments so the operator recreates them with the new setting:

   ```bash
   kubectl -n rook-ceph delete deployment -l app=rook-ceph-mon
   ```

   **Note:** only do this when the mons have never formed quorum, as in this issue. On a working cluster, never delete all mon deployments at once.

4. Watch the mons come up. They should reach `Running`, followed by the managers and OSDs:

   ```bash
   kubectl -n rook-ceph get pods -l app=rook-ceph-mon -w
   ```

To avoid the issue on new installs, the operator's values file sets this from the start: [`rook/operator-values.yaml`](../../rook/operator-values.yaml).

## Root Cause

- The mons store their data on the host, in `/var/lib/rook` (the cluster's `dataDirHostPath`), mounted into the pod as a `hostPath` volume.
- Before the mon starts, the `chown-container-data-dir` init container changes the ownership of that directory to the `ceph` user.
- Fedora CoreOS runs SELinux in enforcing mode. An unprivileged container isn't allowed to change files in that host directory, so the `chown` fails and the pod restarts in a loop.
- `hostpathRequiresPrivileged: true` makes the operator run the Ceph pods as privileged, which allows them to write to their `hostPath` directories.
- The setting only applies to deployments the operator creates after the change. The mon deployments already existed, and the operator was still waiting for them to form quorum, so they kept the old, unprivileged settings until they were deleted and recreated.

## Diagnostic Steps

1. Check the mon pods' status:

   ```bash
   kubectl -n rook-ceph get pods -l app=rook-ceph-mon
   ```

   The pods show `Init:CrashLoopBackOff` or `CrashLoopBackOff`.

2. Find which container is failing:

   ```bash
   kubectl -n rook-ceph describe pod -l app=rook-ceph-mon
   ```

   Under `Init Containers`, `chown-container-data-dir` shows `State: Waiting` with `Reason: CrashLoopBackOff`, and its last state as `Terminated` with a non-zero exit code.

3. Check the init container's logs:

   ```bash
   kubectl -n rook-ceph logs deploy/rook-ceph-mon-a -c chown-container-data-dir
   ```

   The `chown` fails with `Permission denied`.

4. Check whether the operator has the setting:

   ```bash
   helm get values rook-ceph --namespace rook-ceph
   ```

   If `hostpathRequiresPrivileged: true` isn't listed, this issue applies.

5. Optionally, confirm that SELinux is blocking the `chown` on one of the nodes:

   ```bash
   sudo ausearch -m avc -ts recent | grep chown
   ```
