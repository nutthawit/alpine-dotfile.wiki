# Install Alpine Linux (GPT+UEFI+BTRFS+Syslinux)

Define variables for use throughout this document.

```sh
DISK_DRIVE=/dev/nvme0n1
ESP_PART=${DISK_DRIVE}p1
ROOT_PART=${DISK_DRIVE}p2
CHROOT_DIR=/alpine
SYSLINUX_PART=${CHROOT_DIR}/EFI/syslinux
TIMEZONE=Asia/Bangkok
```

## Install `alpine-chroot-install` on build machine (LiveCD machine)

```sh
mkdir ~/alpine-build && cd ~/alpine-build
git clone https://github.com/alpinelinux/alpine-chroot-install.git
sudo make install
```

## Create BTRFS partition on target machine (Host machine)

```sh
#apk add parted
alias p="parted -sa optimal ${DISK_DRIVE}"
p mklabel gpt
p mkpart p 0G 1G
p mkpart p 1G 100%
p set 1 bios_grub
mkfs.vfat -F32 ${ESP_PART}
mkfs.btrfs -L ALPINE -n 32k ${ROOT_PART}
```

> NOTE: The Btrfs default nodesize for metadata is 16 KiB, while the default sectorsize for data is equal to page size and autodetected. To use a larger nodesize for metadata (must be a multiple of sectorsize, up to 64 KiB is allowed), specify a value for the nodesize via the -n switch. According to [mkfs.btrfs(8) § OPTIONS,](https://man.archlinux.org/man/mkfs.btrfs.8#OPTIONS) "a smaller node size increases fragmentation but leads to taller b-trees which in turn leads to lower locking contention. Higher node sizes give better packing and less fragmentation at the cost of more expensive memory operations while updating the metadata blocks".

Create subvolumes

```sh
su

mkdir ${CHROOT_DIR}
mount ${ROOT_PART} ${CHROOT_DIR}
btrfs subvolume create ${CHROOT_DIR}/@
btrfs subvolume create ${CHROOT_DIR}/home
btrfs subvolume create ${CHROOT_DIR}/var
umount ${CHROOT_DIR}
```

Mount

```sh
mount -o compress=zstd,subvol=@ ${ROOT_PART} ${CHROOT_DIR}
mkdir -p ${CHROOT_DIR}/home
mkdir -p ${CHROOT_DIR}/var
mkdir -p ${CHROOT_DIR}/boot
mount -o compress=zstd,subvol=@home ${ROOT_PART} ${CHROOT_DIR}/home
mount -o compress=zstd,subvol=@var ${ROOT_PART} ${CHROOT_DIR}/var
mkdir -p ${CHROOT_DIR}/boot/EFI/syslinux
mount ${ESP_PART} ${CHROOT_DIR}/boot/EFI
```

Install *alpine base system* on chroot directory

```sh
sudo alpine-chroot-install
```

Enter the chroot directory

```sh
${CHROOT_DIR}/enter-chroot
```

## On chroot environment

Re-define variables

```sh
DISK_DRIVE=/dev/nvme0n1
ESP_PART=${DISK_DRIVE}p1
ROOT_PART=${DISK_DRIVE}p2
CHROOT_DIR=/alpine
TIMEZONE=Asia/Bangkok
SYSLINUX_PART=${CHROOT_DIR}/EFI/syslinux
```

Preparing init services [reference](https://wiki.alpinelinux.org/wiki/Alpine_Linux_in_a_chroot#Using_chroot_for_other_purposes)

```sh
rc-update add devfs sysinit
rc-update add dmesg sysinit
rc-update add mdev sysinit

rc-update add hwclock boot
rc-update add modules boot
rc-update add sysctl boot
rc-update add hostname boot
rc-update add bootmisc boot
rc-update add syslog boot

rc-update add mount-ro shutdown
rc-update add killprocs shutdown
rc-update add savecache shutdown
```

> NOTE: If btrfs is used for root filesystem, ensure that the initramfs is generated with the btrfs module, otherwise the system may fail to boot.

Edit the /etc/mkinitfs/mkinitfs.conf and ensure that "btrfs" is in the list of features

```sh
features="ata base cdrom ext4 keymap kms mmc nvme raid scsi usb virtio btrfs"
```

Regenerate the initramfs

```sh
mkinitfs
```

Load the btrfs kernel module

```sh
modprobe btrfs
echo btrfs >> /etc/modules
rc-update add btrfs-scan boot
```

## Install bootloader (Using EFI with syslinux)

[Reference: https://wiki.alpinelinux.org/wiki/Bootloaders#Syslinux](https://wiki.alpinelinux.org/wiki/Bootloaders#Syslinux)

1. Install the *GPT MBR* onto the drive that you want to install the bootloader on

[Reference: https://wiki.archlinux.org/title/Syslinux#GUID_partition_table](https://wiki.archlinux.org/title/Syslinux#GUID_partition_table)

```sh
apk add syslinux
dd bs=440 count=1 conv=notrunc if=/usr/share/syslinux/gptmbr.bin of=$DISK_DRIVE
```

```sh
cp -r /usr/lib/syslinux/efi64/* /boot/EFI/syslinux
```

2. Install required Syslinux binaries

```sh
extlinux --install /boot/syslinux
```

3. Change name from *extlinux.conf* to *syslinux.cfg*

```sh
mv ${SYSLINUX_PART}/extlinux.conf ${SYSLINUX_PART}/syslinux.cfg
```

4. Update content of `/mnt/EFI/syslinux/syslinux.cfg`

```sh
# Contents of /mnt/EFI/syslinux/syslinux.cfg

...
DEFAULT menu.c32
PROMPT 0
MENU TITLE Alpine/Linux Boot Menu
MENU HIDDEN
MENU AUTOBOOT Alpine will be booted automatically in # seconds
TIMEOUT 10
LABEL lts
  MENU DEFAULT
  MENU LABEL Linux lts
  LINUX /boot/vmlinuz-lts
  INITRD /boot/initrd-lts
  APPEND root=/dev/nvme0n1p2 modules=sd-load,usb-storage,btrfs quiet
```

4. Add `syslinux` to the EFI boot menu

```sh
apk add efibootmgr
efibootmgr -c -d $DISK_DRIVE -p 1 -l /EFI/syslinux/syslinux.efi -L "ALPINE-SYSLINUX" --unicode
```

5. Set root password

```sh
passwd
```


<!-- ## Set keymap and hostname -->

<!-- ```sh -->
<!-- setup-keymap us us -->
<!-- setup-hostname x509 -->
<!-- ``` -->

<!-- ## Set network and ssh -->

<!-- Manual edit `/etc/network/interfaces` -->

<!-- ```sh -->
<!-- # Content of /etc/network/interfaces -->

<!-- auto lo -->
<!-- iface lo inet loopback -->

<!-- auto wlan0 -->
<!-- iface wlan0 inet dhcp -->
<!-- ``` -->

<!-- Applying Configuration -->

<!-- ```sh -->
<!-- rc-service networking start -->
<!-- rc-service networking restart -->
<!-- rc-update add networking boot -->
<!-- ``` -->

<!-- ## Set timezone, repository mirror, ntp, ssh and root password -->

<!-- ```sh -->
<!-- install -Dm 0644 /usr/share/zoneinfo/${TIMEZONE} /etc/zoneinfo/${TIMEZONE} -->
<!-- rc-service openntpd start -->
<!-- rc-update add openntpd -->
<!-- rc-service dropbear start -->
<!-- rc-update add dropbear -->
<!-- setup-apkrepos -r -->
<!-- passwd -->
<!-- ``` -->

