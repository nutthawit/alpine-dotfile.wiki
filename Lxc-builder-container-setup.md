## On host

```sh
ct_name=CHANGEME
echo "lxc.mount.entry = /home/tie/wayland-rs home/tie/wayland-rs none bind,create=dir 0 0" | tee -a "${HOME}/.local/share/lxc/${ct_name}/config"
```

> [!WARNING]
> The destination must be **relative path**.

```sh
lxc-stop -n $ct_name
lxc-start -n $ct_name
```

## Inside container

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

Install necessary packages

```sh
sudo pacman -Syu clang lld
sudo pacman -S git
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



