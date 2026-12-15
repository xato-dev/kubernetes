# Ignition files

## What they are
(Butane = readable YAML you edit; Ignition = JSON CoreOS reads at first boot. Only runs once.)

## Where they live
(butane/kube-node-0X.bu → butane/kube-node-0X.ign, one pair per node)

## Change a node's config

1. Edit `butane/kube-node-0X.bu`.
2. Check it for errors:

   ```bash
   butane -c butane/kube-node-01.bu
   ```

3. Regenerate the Ignition file:

   ```bash
   butane -s -p butane/kube-node-01.bu > butane/kube-node-01.ign
   ```

4. Commit the `.bu` and `.ign` together and push.

To change a node's config, see docs/guides/cluster/01-coreos-provision.md.

## Regenerate all nodes at once
```bash
for f in butane/*.bu; do butane -c "$f" && butane -s -p "$f" > "${f%.bu}.ign" || echo "FAILED: $f"; done
```

## Pin the install URL to a release
(why: main changes; a tag never does)
