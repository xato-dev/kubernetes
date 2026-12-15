# Ignition files

## What they are
(Butane = readable YAML you edit; Ignition = JSON CoreOS reads at first boot. Only runs once.)

## Where they live
(butane/kube-node-0X.bu → butane/kube-node-0X.ign, one pair per node)

## Change a node's config
1. Edit the .bu
2. Check it:        butane -c butane/kube-node-01.bu
3. Regenerate it:   butane -s -p butane/kube-node-01.bu > butane/kube-node-01.ign
4. Commit both together and push

## Regenerate all nodes at once
for f in butane/*.bu; do butane -c "$f" && butane -s -p "$f" > "${f%.bu}.ign" || echo "FAILED: $f"; done

## Pin the install URL to a release
(why: main changes; a tag never does)
