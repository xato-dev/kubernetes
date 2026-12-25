# PVCs on Rook-Ceph stay Pending: pods fail with "pod has unbound immediate PersistentVolumeClaims"

## Environment

- Fedora CoreOS 45
- Kubernetes 1.37 with CRI-O 1.37
- Rook v1.21.5, installed with only the `rook-ceph` and `rook-ceph-cluster` Helm charts
- StorageClass `ceph-block` (provisioner `rook-ceph.rbd.csi.ceph.com`)

## Issue

- Pods that use a PersistentVolumeClaim (PVC) on `ceph-block` never start. Their events show:

  ```
  Warning  FailedScheduling  default-scheduler  0/3 nodes are available: pod has unbound immediate PersistentVolumeClaims. not found
  ```

- The PVCs stay `Pending`, with this event:

  ```
  Normal  ExternalProvisioning  Waiting for a volume to be created either by the external provisioner 'rook-ceph.rbd.csi.ceph.com' or manually by the system administrator. If volume creation is delayed, please verify that the provisioner is running and correctly registered.
  ```

- The Ceph cluster itself looks healthy: the CephCluster is `Ready`, and all mon, mgr and OSD pods are running.
- First seen when installing Veeam Kasten, whose five PVCs all stayed `Pending`, but it affects every PVC on `ceph-block`.

## Resolution

1. Install the `ceph-csi-drivers` chart with Rook's recommended values file for the same Rook version. Use the chart version that matches the `ceph-csi-operator` chart Rook installs (1.1.1 for Rook v1.21.5):

   ```bash
   helm repo add ceph-csi-operator https://ceph.github.io/ceph-csi-operator
   helm repo update
   helm install ceph-csi-drivers ceph-csi-operator/ceph-csi-drivers \
       --version 1.1.1 \
       --namespace rook-ceph \
       --values https://raw.githubusercontent.com/rook/rook/v1.21.5/deploy/charts/ceph-csi-drivers/values.yaml
   ```

2. Check that both drivers are registered. This took about 40 seconds:

   ```bash
   kubectl get csidriver
   ```

   Expected output:

   ```
   NAME                            ATTACHREQUIRED   PODINFOONMOUNT   ...
   rook-ceph.cephfs.csi.ceph.com   true             true             ...
   rook-ceph.rbd.csi.ceph.com      true             true             ...
   ```

3. Check that the driver pods are running: one `ctrlplugin` pod per driver, and a `nodeplugin` pod per driver on every node:

   ```bash
   kubectl -n rook-ceph get pods -o wide | grep -E "ctrlplugin|nodeplugin"
   ```

4. The waiting PVCs bind on their own within seconds, and their pods are scheduled. Nothing needs to be reinstalled:

   ```bash
   kubectl get pvc -A
   ```

To avoid the issue on new installs, the Rook guide now installs this chart straight after the operator: [5. Install Rook-Ceph](../05-install-rook-ceph.md).

## Root Cause

- From Rook v1.21, the Ceph CSI drivers are managed by the ceph-csi-operator, not by Rook itself.
- The `rook-ceph` chart installs the ceph-csi-operator (`ceph-csi-controller-manager`), and Rook creates its `CephConnection` and `ClientProfile` resources. That's only part of what the drivers need.
- The `OperatorConfig` and `Driver` resources, which tell the ceph-csi-operator to deploy the drivers, come from a separate chart, `ceph-csi-drivers`. It has to be installed with Rook's recommended values file, because the drivers fail with the chart's defaults.
- Without that chart, the ceph-csi-operator runs but has nothing to deploy. No driver pods are created, no `CSIDriver` is registered, and nothing acts on PVCs for `rook-ceph.rbd.csi.ceph.com`.

## Diagnostic Steps

1. Check the PVCs and their StorageClass:

   ```bash
   kubectl -n <namespace> get pvc
   ```

   The PVCs are `Pending`, with `STORAGECLASS` set to `ceph-block`.

2. Check the PVC events:

   ```bash
   kubectl -n <namespace> get events --field-selector involvedObject.kind=PersistentVolumeClaim
   ```

   The events show `Waiting for a volume to be created either by the external provisioner 'rook-ceph.rbd.csi.ceph.com'`.

3. Check whether the CSI drivers are registered:

   ```bash
   kubectl get csidriver
   ```

   If it returns `No resources found`, this issue applies.

4. Check for CSI driver pods:

   ```bash
   kubectl -n rook-ceph get pods | grep -E "csi|ctrlplugin|nodeplugin"
   ```

   Only `ceph-csi-controller-manager` is listed, with no `ctrlplugin` or `nodeplugin` pods.

5. Check the ceph-csi-operator's resources:

   ```bash
   kubectl -n rook-ceph get drivers.csi.ceph.io,operatorconfigs.csi.ceph.io,cephconnections.csi.ceph.io
   ```

   Only the `CephConnection` is listed. There's no `OperatorConfig` or `Driver`.

6. Check whether the drivers chart is installed:

   ```bash
   helm -n rook-ceph list
   ```

   `ceph-csi-drivers` isn't listed.
