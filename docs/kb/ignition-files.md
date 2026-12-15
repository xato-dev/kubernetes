# Ignition files

## What they are

Butane files are readable YAML that I edit. Butane converts them to Ignition, the JSON that Fedora CoreOS reads once, at first boot, to configure the node.

## Where they live

Each node has a pair in `butane/`: `kube-node-0X.bu` (the source) and `kube-node-0X.ign` (the generated file the installer fetches).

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

## Regenerate all nodes at once
```bash
for f in butane/*.bu; do butane -c "$f" && butane -s -p "$f" > "${f%.bu}.ign" || echo "FAILED: $f"; done
```
