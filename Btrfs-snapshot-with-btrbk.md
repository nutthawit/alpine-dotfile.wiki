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

> 💡 subvolid=5 is known as the fs_tree. The fs_tree is automatically created when you create a Btrfs filesystem using mkfs.btrfs.

As of now, my subvolume scheme is the following:

| Name | Path | Mount |
|------|------|-------|
| @    | /    | /     |
| home | /home| /home |
| var  | /var | /var  |

All subvolumes are children of the top-level (ID 5). This is the output of the command `btrfs subvolume list /`.

```sh
# Output of `btrfs subvolume list /`

ID 256 gen 176 top level 5 path @
ID 257 gen 10 top level 5 path home
ID 258 gen 173 top level 5 path var
```


