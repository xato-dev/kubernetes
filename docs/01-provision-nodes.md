# 1. Provision the nodes

Each node installs Fedora CoreOS with its own Ignition file from this repo. Ignition runs once, at first boot, and sets up the node.

## What the Ignition files set up

- `core` user with SSH key login
- Hostname, UK keyboard, en_GB locale, Europe/London time zone
- Static IP address (IPv6 left on automatic)
- `/etc/hosts` entries for the API endpoint and all three nodes
- Time from Cloudflare's NTP servers
- Swap (zram) turned off, because the kubelet expects no swap
- IP forwarding and the `overlay` and `br_netfilter` kernel modules
- Automatic OS updates on a different day per node: node 1 Monday, node 2 Wednesday, node 3 Friday, 02:00–03:00

## Install each node

1. Boot the VM from the Fedora CoreOS live ISO.
2. Install to disk with the node's Ignition file. For nodes 2 and 3, change `kube-node-01` in the URL.

   ```bash
   sudo coreos-installer install /dev/vda \
       --ignition-url https://raw.githubusercontent.com/xato-dev/kubernetes/refs/heads/main/butane/kube-node-01.ign \
       && sudo systemctl reboot
   ```

3. After the reboot, log in over SSH:

   ```bash
   ssh core@10.78.32.4
   ```

Repeat for all three nodes.
