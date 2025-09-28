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

> 💡 subvolid=5 is known as the fs_tree. The fs_tree is automatically created when you create a Btrfs filesystem using `mkfs.btrfs`

As of now, my subvolume scheme is the following:

| Name | Path | Mount |
|------|------|-------|
| @    | /    | /     |
| home | /home| /home |
| var  | /var | /var  |

All subvolumes are children of the top-level (ID 5). This is the output of my `btrfs subvolume list /` command.

```sh
ID 256 gen 176 top level 5 path @
ID 257 gen 10 top level 5 path home
ID 258 gen 173 top level 5 path var
```

And this is my `/etc/fstab`. Focus on the first three lines.

```sh
UUID=f6cfb7d1-dbcf-4680-830c-2f6aa89d8c50       /       btrfs   rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvolid=256,subvol=/@ 0 1
UUID=f6cfb7d1-dbcf-4680-830c-2f6aa89d8c50       /home   btrfs   rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvolid=257,subvol=/home 0 2
UUID=f6cfb7d1-dbcf-4680-830c-2f6aa89d8c50       /var    btrfs   rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvolid=258,subvol=/var 0 2
UUID=68D7-7AE4  /boot   vfat    rw,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=utf8,shortname=mixed,errors=remount-ro 0 2
/dev/cdrom      /media/cdrom    iso9660 noauto,ro 0 0
/dev/usbdisk    /media/usb      vfat    noauto  0 0
tmpfs   /tmp    tmpfs   nosuid,nodev    0       0
/dev/nvme0n1p2 /mnt/btr_pool btrfs subvolid=5,noatime 0 0
```

---

Case: Local Regular Snapshots (time-machine)

Let's assume you need regular snapshots of your / directory, which is located in the subvolume `/` of the volume `/mnt/btr_pool`. The snapshots are to be stored in `btrbk_snapshots` directory.

First create `btrbk_snapshots` directory

```sh
mkdir /mnt/btr_pool/btrbk_snapshots
```

And create `/etc/btrbk/btrbk.conf` with following content:

```sh
compat busybox

timestamp_format long
snapshot_preserve_min 18h
snapshot_preserve 48h

snapshot_dir /mnt/btr_pool/btrbk_snapshots
subvolume /mnt/btr_pool/@
```

> 🚧 The ***compat busybox*** is required, to tell `btrbk` use `readlink` from `busybox` instead of `coreutils`. [reference](https://wiki.alpinelinux.org/wiki/Btrfs#Btrbk)

> For more options that btrbk.conf support look at [https://digint.ch/btrbk/doc/btrbk.conf.5.html](https://digint.ch/btrbk/doc/btrbk.conf.5.html)

Start a dry run (-n, --dry-run):

```sh
btrbk run -n
```

If it works as expected, configure a busybox `crond` to run `btrbk` hourly:

```sh
touch /etc/periodic/hourly/btrbk && chmod +x /etc/periodic/hourly/btrbk
vi /etc/periodic/hourly/btrbk
```

Add following content to `/etc/periodic/hourly/btrbk`:

```sh
#!/bin/sh
exec /usr/bin/btrbk -q run
```

Start `crond` service

```sh
rc-service crond start
rc-update add crond
```

Snapshots will now be created every hour. All snapshots are preserved for at least 18 hours (`snapshot_preserve_min`), whether they are created by the cron job or manually by calling `sudo btrbk run` on the command line. Additionally, 48 hourly snapshots are preserved (`snapshot_preserve`).

You can read more on [https://github.com/digint/btrbk?tab=readme-ov-file#example-local-regular-snapshots-time-machine](https://github.com/digint/btrbk?tab=readme-ov-file#example-local-regular-snapshots-time-machine)

---

Case: Backups to USB Disk

In this example, we assume you have a laptop with:
- a disk having a btrfs root subvolume (subvolid=5) mounted on `/mnt/btr_pool`, containing a subvolume `@` for the root filesystem (i.e. mounted on /) and a subvolume `home` for the user data,
- ***a directory or subvolume*** `/mnt/btr_pool/btrbk_snapshots` which will hold the btrbk snapshots (for my case it's direcotry),
- a backup disk having a btrfs volume mounted as `/mnt/btr_backup`, ***containing a subvolume or directory*** `x509fa` for the incremental backups.

> 📢 I named the directories inside /mnt/btr_backup after my laptop names: `x509fa` and `lat3430`, to keep the backups for each system separate.

You can read more on [https://github.com/digint/btrbk?tab=readme-ov-file#example-backups-to-usb-disk](https://github.com/digint/btrbk?tab=readme-ov-file#example-backups-to-usb-disk)

