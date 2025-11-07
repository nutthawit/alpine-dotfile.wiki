## Prerequisite

[Install and setup the LXC privileged container](https://github.com/nutthawit/alpine-dotfile/wiki/Lxc-privileged-container-setup)

## Create the container

```sh
ct_name=cosmic
lxc-create --name $ct_name --template download -- --dist archlinux --release current --arch amd64
```

Start the container

```sh
lxc-start --name $ct_name --logfile "/tmp/${ct_name}.log" --logpriority debug
```

Attach to container and set the root password

```sh
lxc-attach --name $ct_name

passwd
```

Now you can login to the container

```sh
lxc-console --name $ct_name
```

## Inside the container

Allowed members of wheel group execute privilege commands

```sh
visudo
```

Create normal user

```sh
username=tie
useradd -m -G wheel -s /usr/bin/bash $username
passwd $username
su $username
```

Install a packages required for build

```sh
sudo pacman -Syu clang lld make pkgconf just
```

Install rustc

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Set rustflags to use clang linker

```sh
cat << 'EOF' > ~/.cargo/config.toml
rustflags = [
  "-C", "linker=clang",
  "-C", "link-arg=-fuse-ld=lld"
]
EOF
```

## On host

Mount host path to the container

```sh
sudo -s
ct_name=cosmic
h_path=/home/tie/wayland-rs
ct_path=home/tie/wayland-rs
echo "lxc.mount.entry = /home/tie/wayland-rs home/tie/wayland-rs none bind,create=dir 0 0" | tee -a "/var/lib/lxc/${ct_name}/config"
```

> [!WARNING]
> The `ct_path` must be **relative path**.

```sh
lxc-stop -n $ct_name
lxc-start -n $ct_name
```



