Install `btrbk`

```sh
apk add btrbk
```

Mounting `subvolid=5` is ***mandatory*** if you want to backup your root filesystem `/`

```
ROOT=/dev/nvme0n1p2
BTR_POOL=/mnt/btr_pool

echo "${ROOT} ${BTR_POOL} btrfs subvolid=5,noatime 0 0" | tee -a /etc/fstab
mount
```