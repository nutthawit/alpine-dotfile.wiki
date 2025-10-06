First you need a network connection

```sh
setup-interfaces
```

If your **interface** can't automatically get a DHCP address, try to restart the `networking` service by running: `rc-service networking restart`

Then start sshd server and set root password

```sh
setup-sshd
passwd
```

> [!IMPORTANT]
> Make sure you select `openssh` because it's pre-installed on the LiveCD. If you select `dropbear`, you'll need a network connection to install it, but your repositories won't be set up yet, meaning you can't install anything from the internet.

When prompt ask about: `Allow root ssh login? ('?' for help) [prohibit-password]` answer ***Yes***

Quick setup basic configuration with *answer file*

```sh
wget -O answerfile https://raw.githubusercontent.com/nutthawit/alpine-dotfile/refs/heads/main/answerfile
```

> [!WARNING]
> Change content inside *answerfile* before apply

Apply the answerfile

```sh
setup-alpine -f answerfile
```

---

Partitioning

Under a UEFI setup, you need to use GPT with an ESP partition. It must be FAT32 formatted, and can be used as your boot partition. [Read more](https://docs.alpinelinux.org/user-handbook/0.1a/Installing/manual.html#_uefi_gpt)

Here is a partitioning scheme:

| Num | Start | End | Mount | Flags |
|-----|-------|-----|-------|-------|
| 1   | 0G    | 1G  | /boot | esp   |
| 2   | 1G    | 100%| /     |       |

```sh
DISK=/dev/nvme0n1
ROOT=/dev/nvme0n1p2
ESP=/dev/nvme0n1p1

apk add btrfs-progs btrfs-progs-doc parted

alias p="parted -sa optimal ${DISK}"
p mklabel gpt
p mkpart p 0G 1G
p mkpart p 1G 100%
p set 1 esp
mkfs.vfat -F32 ${ESP}
mkfs.btrfs -f -L ALPINE -n 32k ${ROOT}
```

For more information about the `mkfs.btrfs -n 32k` option, see [the documentation](https://wiki.archlinux.org/title/Btrfs#File_system_creation).

Create btrfs subvolume

```sh
CHROOT=/mnt

mount ${ROOT} ${CHROOT} -t btrfs
btrfs subvolume create ${CHROOT}/@
btrfs subvolume create ${CHROOT}/home
btrfs subvolume create ${CHROOT}/var
chattr +C ${CHROOT}/var
umount ${CHROOT}
```

> [!TIP]
> [The reason behind why we separate @, /home, /var](https://sysguides.com/install-fedora-42-with-snapshot-and-rollback-support#1-partitions-and-subvolumes-layout)

The command `chattr +C ${CHROOT}/var` disables copy-on-write for the `/var` directory to improve the performance of any databases and VM images stored within it. [Read more](https://rootco.de/2018-01-19-opensuse-btrfs-subvolumes/)

Install the base system

```sh
mount -o compress=zstd,subvol=@ ${ROOT} ${CHROOT}
mkdir -p ${CHROOT}/home
mount -o compress=zstd,subvol=home ${ROOT} ${CHROOT}/home
mkdir -p ${CHROOT}/var
mount -o compress=zstd,subvol=var ${ROOT} ${CHROOT}/var
mkdir -p ${CHROOT}/boot
mount ${ESP} ${CHROOT}/boot

BOOTLOADER=none setup-disk -m sys ${CHROOT}

mount -o bind /dev ${CHROOT}/dev
mount -t proc none ${CHROOT}/proc
mount -o bind /sys ${CHROOT}/sys

chroot ${CHROOT} /bin/ash -l
DISK=/dev/nvme0n1
ROOT=/dev/nvme0n1p2
ESP=/dev/nvme0n1p1
ESP_MOUNT=/boot
```

Here is a list of available environment variables for `setup-disk`](https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts#setup-disk

As of now, [refind](https://pkgs.alpinelinux.org/package/edge/testing/x86_64/refind) is available in the [testing](https://wiki.alpinelinux.org/wiki/Repositories#Testing) repository. You need to enable the *testing* repository by editing the file `/etc/apk/repositories`. I also recommend that you upgrade to the *edge* release if you want to install a desktop environment later.

Edit the file `/etc/apk/repositories` with below contents:

```ini
http://<KEEP_YOUR_MIRROR_URL_HERE>/alpine/edge/main
http://<KEEP_YOUR_MIRROR_URL_HERE>/alpine/edge/community
@testing http://<KEEP_YOUR_MIRROR_URL_HERE>/alpine/edge/testing
```

After making changes to `/etc/apk/repositories` you should update the package index using:

```sh
apk update
```

Read more about *Managing repository* topic [here](https://wiki.alpinelinux.org/wiki/Repositories#Managing_repositories)

> [!TIP]
> For users who want to make the Caps Lock key function like the Escape key. [Read more](https://github.com/nutthawit/alpine-dotfile/wiki/Make-caplock-function-like-esc-on-console)

The `man` command and [man-pages](https://pkgs.alpinelinux.org/packages?name=man-pages&branch=edge&repo=&arch=x86_64&maintainer=), the system's core manual pages are not installed by default. Since binary packages are thinned out and split, documentation sub-packages in the format packagename-doc are not installed by default.

Install the `man` command:

```sh
sudo apk add mandoc mandoc-apropos
```

Once mandoc is installed,add documentation for the package where you need it. For example, say you installed nftables and you now require its man pages: `apk add nftables-doc` [Read more](https://wiki.alpinelinux.org/wiki/Alpine_Linux:FAQ#Why_don't_I_have_man_pages_or_where_is_the_'man'_command?)

Manual install rEFInd

```sh
apk add refind@testing refind-doc@testing

mkdir -p "${ESP_MOUNT}/EFI/BOOT"
cp /usr/share/refind/refind_x64.efi "${ESP_MOUNT}/EFI/BOOT/bootx64.efi"
cp /usr/share/refind/refind.conf-sample "${ESP_MOUNT}/EFI/BOOT/refind.conf"
cp -r /usr/share/refind/icons "${ESP_MOUNT}/EFI/BOOT"
wget -O "Alpine_Linux_Logo.png" "https://upload.wikimedia.org/wikipedia/commons/thumb/6/60/New_Logo_Alpine_Linux.svg/436px-New_Logo_Alpine_Linux.svg.png?20240116052102"
mv Alpine_Linux_Logo.png "${ESP_MOUNT}/EFI/BOOT/icons/"
```

For more detail look at [**REFInd#Manual_installation** on wiki.archlinux.org](https://wiki.archlinux.org/title/REFInd#Manual_installation)

Append boot entry to `"${ESP_MOUNT}/EFI/BOOT/refind.conf`

```sh
BTRFS_UUID=$(blkid -o export ${ROOT} | grep UUID | awk -F'=' '{print $3}' | awk '{print $1}' | sed 's/"//g')
tee -a "${ESP_MOUNT}/EFI/BOOT/refind.conf" << EOF

# Alpine Linux
menuentry "Alpine Linux" {
    icon      /EFI/BOOT/icons/Alpine_Linux_Logo.png
    volume    ROOT
    loader    /vmlinuz-lts
    initrd    /initramfs-lts
    options   "root=UUID=$BTRFS_UUID rw rootflags=subvol=@ rootfstype=btrfs"
}
EOF
```

> [!WARNING]
> Warning: loader and initrd paths are relative to the root of volume. If /boot is a separate partition (e.g. the ESP), the paths would be /vmlinuz-linux and /initramfs-linux.img, respectively.

For more detail look at [https://wiki.archlinux.org/title/REFInd#For_manual_boot_stanzas](https://wiki.archlinux.org/title/REFInd#For_manual_boot_stanzas)

***Exit chroot*** and use [efibootmgr](https://wiki.archlinux.org/title/Efibootmgr) to create a boot entry in the UEFI NVRAM

```sh
apk add efibootmgr efibootmgr-doc
efibootmgr --create --disk ${DISK} --part 1 --loader /EFI/BOOT/bootx64.efi --label "rEFInd Boot Manager" --unicode
```

After reboot a machine you should see refind boot menu with Alpine Linux logo.

---

This article was inspired by ***[Install Alpine on a btrfs filesystem with refind as boot manager](https://wiki.alpinelinux.org/wiki/Install_Alpine_on_a_btrfs_filesystem_with_refind_as_boot_manager)***
