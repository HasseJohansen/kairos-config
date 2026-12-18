# Upgrading nodes

_Current fleet channel: Hadron v4.9.3, k3s v1.37.3+k3s1 (see auroraboot-config.yaml
and kairos-channel.yaml in fleet-infra; nodes upgraded to v4.9.3 on 2026-12-18 via kairos-operator
NodeOps). Rolling upgrades must step through every intermediate k3s minor, one node at
a time, starting with minis-32c6._

## Via kairos-operator NodeOp (used for v4.5.0 -> v4.5.2 -> v4.7.0 -> v4.8.0 -> v4.9.1 -> v4.9.3)

One `NodeOp` per node in the `kairos-operator` namespace (`concurrency: 1`, cordon +
drain, `rebootOnSuccess: true`, `stopOnFailure: true`), e.g.:

```yaml
spec:
  image: quay.io/kairos/hadron:v0.6.3-standard-amd64-generic-v4.9.3-k3s-v1.37.3-k3s1
  nodeSelector:
    matchLabels:
      kubernetes.io/hostname: minis-32c6
  command:
    - /bin/sh
    - -c
    - set -e; mount --rbind /host/dev /dev; mount --rbind /host/run /run; mkdir -p /tmp/empty; mount --bind /tmp/empty /sys/module/realtek; kairos-agent upgrade --source dir:/ --exclude-path /etc/hostname --exclude-path /etc/hosts --exclude-path /etc/resolv.conf --exclude-path /sys --exclude-path /proc --exclude-path /dev --exclude-path /run --exclude-path /host
```

**IMPORTANT: always pass `--exclude-path /etc/resolv.conf` in the upgrade command.**
The OS image ships `/etc/resolv.conf` with `nameserver 10.43.0.10` (cluster DNS),
which makes CoreDNS's `forward . /etc/resolv.conf` loop and crashloop (OOM), taking
down cluster AND node DNS — on 2026-11-26 this stalled Longhorn replica rebuilds for
~1h until resolv.conf was restored to `192.168.0.1`/`1.1.1.1` on all nodes. The pin
lives in `cloud-config.yaml` (`write_files` + `stages.boot` + `after-upgrade-chroot`),
but the nodes' persisted `/oem/90_custom.yaml` predates the pin — after editing
cloud-config, re-apply it to the nodes (AuroraBoot redeploy / config re-apply) so the
boot-stage pin takes effect.

Wait for the NodeOp to reach `phase: Completed`, the node to return `Ready`, and
Longhorn volumes to be back to `attached/healthy` before starting the next node.

## Manual command

- Drain the node
- Replace the source parameter as needed, it can be to a custom image as well
  `kairos-agent upgrade --source oci://quay.io/kairos/hadron:v0.6.3-standard-amd64-generic-v4.9.3-k3s-v1.37.3-k3s1`
  (add `--exclude-path /etc/resolv.conf` here too when using `--source dir:/`)

_The node will reboot_

- Uncordon the node once it is `Ready`
- Rerun the previous command but with `--recovery` if everything you test on
  the node looks good. The node will not reboot.

## Recovery partition

Run after the active partition is settled:

`kairos-agent upgrade --recovery --source oci://quay.io/kairos/hadron:v0.6.3-standard-amd64-generic-v4.9.3-k3s-v1.37.3-k3s1`

All three nodes had their recovery partitions refreshed to the v4.9.3 Hadron image
on 2026-12-18 (NodeOps hadron-v493-rec-*, --recovery, no reboot) (NodeOps hadron-v491-rec-*, --recovery, no reboot) (NodeOps hadron-v480-rec-*, --recovery, no reboot). The kairos-operator's NodeOpUpgrade jobs currently crash on these
nodes (the job uses `--source dir:/` and the agent's size walk dies on the
kernel's `/sys/module/realtek/drivers` readdir EIO) — use the manual command
until that is fixed upstream.
