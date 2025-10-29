```sh
doas apk add  lxc lxc-templates lxc-download
```

Add line to `/etc/fstab`

```sh
echo "none /sys/fs/cgroup cgroup2 defaults 0 0" | doas tee -a /etc/fstab
doas mount -a
mount
```

Enable NAT network

```sh
doas apk add iptables dnsmasq lxc-bridge

doas ip link add name lxcbr0 type bridge
doas ip addr add 10.0.3.1/24 dev lxcbr0
doas ip link set lxcbr0 up

# Enable NAT for containers to access internet
doas iptables -t nat -A POSTROUTING -s 10.0.3.0/24 ! -d 10.0.3.0/24 -j MASQUERADE

doas sysctl -w net.ipv4.ip_forward=1

echo "net.ipv4.ip_forward=1" | doas tee -a /etc/sysctl.conf

# Enable the dnsmasq OpenRC service at boot and start it
rc-update add dnsmasq.lxcbr0 boot
service dnsmasq.lxcbr0 start

echo "dhcp-host=wayland-rs-builder,10.0.3.4" | doas tee -a /etc/lxc/dnsmasq.conf

service dnsmasq.lxcbr0 restart
```

Create a privileged container

```sh
doas lxc-create --name wayland-rs-builder --template download -- --dist debian --release trixie --arch amd64
```

Attach to container

```sh
doas lxc-attach -n wayland-rs-builder
```

Then inside the container set root password with

```sh
passwd
```

Then restart the container network service

```sh
systemctl stop systemd-networkd
systemctl start systemd-networkd
reboot
```

After container is back online, show ip should get 10.0.3.4

```sh
doas lxc-attach -n wayland-rs-builder

ip a
```

Mount host path

```sh
doas mkdir /var/lib/lxc/wayland-rs-builder/rootfs/smithay

echo "lxc.mount.entry = /home/tie/smithay smithay none bind 0 0" | doas tee -a /var/lib/lxc/wayland-rs-builder/config

doas lxc-stop --name wayland-rs-builder
doas lxc-start --name wayland-rs-builder
doas lxc-attach --name wayland-rs-builder
```

Create user

```sh
# run as root user

useradd -m -U -s /bin/bash -G sudo tie
passwd tie
```

## See also

- [https://linuxcontainers.org/lxc/getting-started/](https://linuxcontainers.org/lxc/getting-started/)
- [https://wiki.alpinelinux.org/wiki/LXC](https://wiki.alpinelinux.org/wiki/LXC)
