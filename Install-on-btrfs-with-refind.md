Partitioning

Under a UEFI setup, you need to use GPT with an ESP partition. It must be FAT32 formatted, and can be used as your boot partition. Here is a partitioning scheme:

| Num | Start | End | Mount | Flags |
|-----|-------|-----|-------|-------|
| 1   | 0G    | 1G  | /boot | esp   |
| 2   | 1G    | -0G | /     |       |

```sh
DISK=/dev/nvme0n1
ROOT=/dev/nvme0n1p2
ESP=/dev/nvme0n1p1

apk add btrfs-progs

alias p="parted -sa optimal ${DISK}"
p mklabel gpt
p mkpart p 0G 1G
p mkpart p 1G 100%
p set 1 esp
mkfs.vfat -F32 ${ESP} 
mkfs.btrfs -L ALPINE -n 32k ${ROOT_PART}
```

> [Ref: https://docs.alpinelinux.org/user-handbook/0.1a/Installing/manual.html#_uefi_gpt](https://docs.alpinelinux.org/user-handbook/0.1a/Installing/manual.html#_uefi_gpt)

> [If you want to know about option `mkfs.btrfs -n 32k`](https://wiki.archlinux.org/title/Btrfs#File_system_creation)

Create btrfs subvolume

```sh
CHROOT=/mnt

mount ${ROOT} ${CHROOT}
btrfs subvolume create ${CHROOT}/@
btrfs subvolume create ${CHROOT}/home
btrfs subvolume create ${CHROOT}/var
umount ${CHROOT}
```

> [Why we separate @, /home, /var](https://sysguides.com/install-fedora-42-with-snapshot-and-rollback-support#1-partitions-and-subvolumes-layout)

Install the base system

```sh
mount -o compress=zstd,subvol=@ ${ROOT} ${CHROOT}
mkdir -p ${CHROOT}/home
mount -o compress=zstd,subvol=home ${ROOT_PART} ${CHROOT}/home
mkdir -p ${CHROOT}/var
mount -o compress=zstd,subvol=var ${ROOT_PART} ${CHROOT}/var
mkdir -p ${CHROOT}/boot
mount ${ESP_PART} ${CHROOT}/boot

BOOTLOADER=none setup-disk -m sys ${CHROOT}
```

> [Available environment variables for `setup-disk`](https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts#setup-disk)