Install `btrbk`

```sh
apk add btrbk
```

Mounting `subvolid=5` is ***mandatory*** if you want to backup your root filesystem `/`

> 💡 subvolid=5 is known as the fs_tree. The fs_tree is automatically created when you create a Btrfs filesystem using mkfs.btrfs.

```
ROOT=/dev/nvme0n1p2
BTR_POOL=/mnt/btr_pool

echo "${ROOT} ${BTR_POOL} btrfs subvolid=5,noatime 0 0" | tee -a /etc/fstab
mount
```