Install `btrbk`

```sh
apk add btrbk btrbk-doc
```
> [!CAUTION]
> Mounting `subvolid=5` is ***mandatory*** if you want to backup your root filesystem `/`

Mount root partition to `/mnt/btr_pool` and add entry to `/etc/fstab`

```
ROOT=/dev/nvme0n1p2
BTR_POOL=/mnt/btr_pool

echo "${ROOT} ${BTR_POOL} btrfs subvolid=5,noatime 0 0" | tee -a /etc/fstab
mkdir ${BTR_POOL}
mount -a
mount
```

> [!NOTE]
> subvolid=5 is known as the fs_tree. The fs_tree is automatically created when you create a Btrfs filesystem using `mkfs.btrfs`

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

[Prevent accidental actions by saving the startup machine state](https://github.com/nutthawit/alpine-dotfile/wiki/Prevent-accidental-actions-by-saving-the-startup-machine-state)

---

**Local Regular Snapshots (time-machine)**

Let's assume you need regular snapshots of your `/` directory (root fs), which is located in the subvolume named `@` of the volume `/mnt/btr_pool`. The snapshots are to be stored in `btrbk_snapshots` directory.

First create `btrbk_snapshots` directory

```sh
mkdir /mnt/btr_pool/btrbk_snapshots
```

And create `/etc/btrbk/btrbk.conf` with following content:

```sh
# Local snapshot

compat busybox

timestamp_format long
snapshot_preserve_min 8h
snapshot_preserve 16h

snapshot_dir /mnt/btr_pool/btrbk_snapshots
subvolume /mnt/btr_pool/@
```

> [!CAUTION]
> The ***compat busybox*** is required, to tell `btrbk` use `readlink` from `busybox` instead of `coreutils`. [Read more](https://wiki.alpinelinux.org/wiki/Btrfs#Btrbk)

`snapshot_dir` is directory in which the btrfs snapshots are created. For more options that `btrbk.conf` support look at [https://digint.ch/btrbk/doc/btrbk.conf.5.html](https://digint.ch/btrbk/doc/btrbk.conf.5.html)

Start a dry run (-n, --dry-run):

```sh
btrbk run -n
```

If you see output like the one below, it means it is working correctly.

```sh
/mnt/btr_pool/@
+++ /mnt/btr_pool/btrbk_snapshots/@.20251003T0753
```

If it works as expected, configure a busybox `crond` to run `btrbk` hourly:

```sh
mkdir /etc/periodic/30min
touch /etc/periodic/30min/btrbk && chmod +x /etc/periodic/30min/btrbk
vi /etc/periodic/30min/btrbk
```

Add following content to `/etc/periodic/30min/btrbk`:

```sh
#!/bin/sh
exec /usr/bin/btrbk -q run
```

Add 30min entry to `/etc/crontabs/root`:

```sh
# do daily/weekly/monthly maintenance
# min   hour    day     month   weekday command
*/15    *       *       *       *       run-parts /etc/periodic/15min
*/30    *       *       *       *       run-parts /etc/periodic/30min
0       *       *       *       *       run-parts /etc/periodic/hourly
0       2       *       *       *       run-parts /etc/periodic/daily
0       3       *       *       6       run-parts /etc/periodic/weekly
0       5       1       *       *       run-parts /etc/periodic/monthly
```

Start `crond` service

```sh
rc-service crond start
rc-update add crond
rc-service crond restart
```

Snapshots will now be created every 30 min. All snapshots are preserved for at least 8 hours (`snapshot_preserve_min`), whether they are created by the cron job or manually by calling `sudo btrbk run` on the command line. Additionally, 16 hourly snapshots are preserved (`snapshot_preserve`).

> [!TIP]
> If you want to start root_fs snapshot immediately run: `btrbk snapshot @` [Read more](https://github.com/digint/btrbk/blob/master/doc/btrbk.1.asciidoc)

You can read more on [https://github.com/digint/btrbk?tab=readme-ov-file#example-local-regular-snapshots-time-machine](https://github.com/digint/btrbk?tab=readme-ov-file#example-local-regular-snapshots-time-machine)

---

**Automatically make incremental Btrfs snapshots to the thumb drive for external backup**

In this section, we will create `udev` rules to automatically make incremental Btrfs snapshots to the thumb drive when it is plugged in.

Format the thump drive to btrfs (assume you thumb drive mount on `/dev/sda`)

```sh
DISK=/dev/sda
USB=/dev/sda1

alias p="parted -sa optimal ${DISK}"
p mklabel gpt
p mkpart p 0G 100%
mkfs.btrfs -f -L btr_backup -n 32k ${USB}
```

The `-L` option is just a label, which you are free to change.

Prepare directory for store snapshots. We will use `/mnt/btr_backup` as the path to mount the thumb drive when it is plugged in.

```sh
BACKUP=/mnt/btr_backup

mkdir ${BACKUP}
mount ${USB} ${BACKUP} -t btrfs -o rw,subvolid=5
mkdir "${BACKUP}/x509fa"
mkdir "${BACKUP}/lat3430"
```

> [!NOTE]
> I created two separate directories inside the thumb drive to separate the backups for my Asus and Dell laptops.

Create btrbk configure file that `target` to usb

```sh
cat << EOF > /etc/btrbk/btrbk-usb.conf
# Snapshot to usb

compat busybox

timestamp_format long

snapshot_dir /mnt/btr_pool/btrbk_snapshots
subvolume /mnt/btr_pool/@
target /mnt/btr_backup/x509fa
EOF
```

`target` is directory where the backup subvolumes are to be created. read more on `man 5 btrbk.conf`

Install eudev

```sh
apk add eudev eudev-doc
```

Create `udev` rule

```sh
cat << EOF > /etc/udev/rules.d/10-usb-automount.rules
SUBSYSTEM=="block", ATTRS{idVendor}=="0951", ACTION=="add", RUN+="/usr/local/bin/btrbk-create-incremental-backup-to-usb"
EOF
```

If you never create a `udev` rule before, you can start by [this article](https://github.com/nutthawit/alpine-dotfile/wiki/Auto-mount-usb-with-eudev)

> [!NOTE]
> `0951` is Kingston vendor ID

Create a dependencies script named `get-kingston-usb-node`. This script will return `/dev/sdXY` when I plug in the *Kingston USB drive* that I use to store the backup.

```sh
cat << EOF > /usr/local/bin/get-kingston-usb-node
#!/bin/ash

# This should be return: sdXY
KINGSTON_SDA_CMD=$(ls -l /dev/disk/by-label/ | awk '{print $NF}' | grep sda | sed 's|^../../||')

echo /dev/${KINGSTON_SDA_CMD}

# Exit with the status of the last executed command (optional, but good practice)
exit $?
EOF
chmod +x /usr/local/bin/get-kingston-usb-node
```

Lastly, create a script that called by `udev` rule

```sh
cat << EOF > /usr/local/bin/btrbk-create-incremental-backup-to-usb
#!/bin/ash

# Mount Kingston usb to backup path
mount $(/usr/local/bin/get-kingston-usb-node) /mnt/btr_backup -t btrfs -o rw,subvolid=5

# Create incremental backup to usb
exec /usr/bin/btrbk -c /etc/btrbk/btrbk-usb.conf -q run
EOF
chmod +x /usr/local/bin/btrbk-create-incremental-backup-to-usb
```

Restart `udev` and test rule by:

```sh
udevadm control --reload
udevadm test /dev/sda1


calling: test
version 3.2.14
This program is for debugging only, it does not run any program
specified by a RUN key. It may show incorrect results, because
some values may be different, or not available at a simulation run.

 does not exist, please run udevadm hwdb --update
Load module index
timestamp of '/etc/udev/rules.d' changed
Reading rules file: /etc/udev/rules.d/10-usb-automount.rules
Reading rules file: /usr/lib/udev/rules.d/50-udev-default.rules
Reading rules file: /usr/lib/udev/rules.d/60-autosuspend.rules
Reading rules file: /usr/lib/udev/rules.d/60-block.rules
```

Counting backward from the end of the output to line 4, you will see that your rule is being read without error.

Now unplug your thumb drive, and reboot a Linux machine.

When your system is back online, plug in your thumb drive and run following command:

```sh
lsblk

NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    1 115.2G  0 disk
└─sda1        8:1    1 115.2G  0 part /mnt/btr_backup
```

You should see `/dev/sda1` mounted at `/mnt/btr_backup`.

Now if you look at `/mnt/btr_backup/x509fa` you will see the same number of snapshots as in `/mnt/btr_pool/btrbk_snapshots`.

```sh
ls /mnt/btr_backup/x509fa/

@.20250928T2345    @.20250929T0830    @.20250929T1000    @.20250929T1130    @.20250929T1300    @.20250929T1430    @.20250929T1445_1  @.20250929T1454    @.20250929T2035
@.20250929T0000    @.20250929T0900    @.20250929T1030    @.20250929T1200    @.20250929T1330    @.20250929T1441    @.20250929T1446    @.20250929T1454_1  @.20250929T2035_1
@.20250929T0800    @.20250929T0930    @.20250929T1100    @.20250929T1230    @.20250929T1400    @.20250929T1445    @.20250929T1447    @.20250929T1454_2


ls /mnt/btr_pool/btrbk_snapshots/

@.20250929T0800    @.20250929T1000    @.20250929T1200    @.20250929T1330    @.20250929T1430    @.20250929T1445    @.20250929T1446    @.20250929T1454    @.20250929T1454_2  @.20250929T2035_1
@.20250929T0900    @.20250929T1100    @.20250929T1300    @.20250929T1400    @.20250929T1441    @.20250929T1445_1  @.20250929T1447    @.20250929T1454_1  @.20250929T2035    @.20250929T2100
```

> [!IMPORTANT]
> This **incremental** process may take time, depending on the number of your snapshots. You should wait until the last snapshot is received, which you can notice when the name of the last snapshot in the backup directory is the same as the one in the local snapshot directory.

Notice that my backup (`/mnt/btr_backup/x509fa`) has more snapshots than the local snapshots because my local snapshots are cleaned according to the configuration in `/etc/btrbk/btrbk.conf`.

---

Backup both local and USB while USB is plugged

Currently, when you plug in the USB drive, udev executes only once. This means that snapshots are taken to both local storage and the USB drive only one time when the drive is plugged in. If you wish to take snapshots to both local storage and the USB drive repeatedly while the USB is connected, you need to update the btrbk cron job (`/etc/periodic/30min/btrbk`) like this:

```sh
#!/bin/sh

# If /mnt/btr_backup is mounted do backup to local and usb
if mountpoint -q /mnt/btr_backup; then
    exec /usr/bin/btrbk -c /etc/btrbk/btrbk-usb.conf -q run
else
    exec /usr/bin/btrbk -q run
fi
```

Restart crond

```sh
rc-service crond restart
```

---

**Restore backup**

Btrbk does not provide any mechanism to restore your backups, this has to be done manually. In the instructions below, we assume that you have a btrfs volume mounted at `/mnt/btr_pool`, and the subvolume you want to restore is at `/mnt/btr_pool/@`.

Identify Subvolume

```sh
# list snapshots managed by btrbk
btrbk list snapshots

# alternative: list all subvolumes
btrbk ls /
btrbk ls -L /
```

Restore Backup

```sh
# copy snapshots from local mounted backup drive
btrfs send /mnt/btr_backup/x509fa/@.20250928T2345 | btrfs receive /mnt/btr_pool/

# move (don't remove) current root subvolume away
mv /mnt/btr_pool/@ /mnt/btr_pool/@.CURRENT

# create read-write subvolume
btrfs subvolume snapshot /mnt/btr_pool/@.20250928T2345 /mnt/btr_pool/@
```

Reboot a machine

---

TODO

1. When USB is plugged, create dialog with 2 options, 1 for snapshot immediately with take name as argument, 2 select local snapshot that you want to send to usb
