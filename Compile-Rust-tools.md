Install Rust compiler

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- --profile default --no-modify-path -y

# Add ${HOME}/.cargo/bin into PATH
source ~/.ashrc

# Verify
echo $PATH
# Output should have /home/$USER/.cargo/bin
/home/tie/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Install C complier and set Rust compile flags

```sh
ss apk add build-base
stow -v cargo
```

> [!NOTE]
> To use `build-next-overlay` after installing it, you must call `stow -v --overwrite=.cargo/config.toml cargo-build-next`

---

Build Helix

```sh
git clone https://github.com/helix-editor/helix ~/helix
mkdir -p ~/.config/helix/runtime
export HELIX_RUNTIME=~/.config/helix/runtime
cargo install --path ~/helix/helix-term --locked --quiet
mv -v ~/helix/runtime/* ~/.config/helix/runtime/

# Bringing environment variables, EDITOR, and aliases into scope
source /etc/ashrc

# Verify 1
echo $EDITOR
# Output should be
hx

# Verify 2
vi --version
# Output should print
helix 25.07.1 (bfcbef10)

# Verify 3
echo $HELIX_RUNTIME
# Output should be
~/.config/helix/runtime
```

Apply Helix configurations

```sh
stow -v helix
```

Replacing the Default System Editor (`vi`) with Helix (`hx`)

This set of commands reconfigures the system to use the modern Helix editor (`hx`) whenever the user invokes the traditional `vi` command.

```sh
# Symlink the original vi to vi-old
doas ln -sf /bin/busybox /usr/bin/vi-old

# Make hx accessible to the root user
doas ln -sf /home/tie/.cargo/bin/hx /usr/local/bin/hx

# Allow hx to be used with doas
doas ln -sf /usr/local/bin/hx /usr/bin/vi
```

---

Impala is TUI for managing wifi. It's required `iwd`

Install `iwd`

```sh
doas apk add iwd openresolv
```

To have `iwd` do all network management on its own upon connecting to a wi-fi network, requires `openresolve` package

Then edit the configuration file `/etc/iwd/main.conf` as follows:

```sh
[General]
EnableNetworkConfiguration=True

[Network]
NameResolvingService=resolvconf
```

To test `openresolv` package, issue the command `doas resolveconf -u` to update
the name server in `/etc/resolv.conf`

iwd can delegate the responsibility dealing with IP address assignment (either static or DHCP)
to `ifupdown-ng`. To do this edit the `/etc/network/interfaces` file.

```sh
auto lo
iface lo inet loopback

auto wlan0
iface wlan0 inet dhcp
```

Disable `networking` and `wpa_supplicant` service, and enable `iwd` service

```sh
doas rc-service del networking boot
doas rc-service wpa_supplicant stop
doas rc-service add iwd boot
doas rc-service iwd start
```

[Read more on wiki.alpinelinux.org](https://wiki.alpinelinux.org/wiki/Iwd)

Build Impala

```sh
git clone https://github.com/pythops/impala ~/impala
cd ~/impala
cargo install --path ~/impala
```

<!-- --- -->

<!-- Build bat -->

<!-- ```sh -->
<!-- doas apk add oniguruma-dev -->
<!-- RUSTONIG_SYSTEM_LIBONIG=1 cargo install bat --locked --quiet -->
<!-- ``` -->

<!-- Make `doas` can use `bat` -->

<!-- ```sh -->
<!-- doas ln -sf /home/tie/.cargo/bin/bat /usr/local/bin/bat -->
<!-- ``` -->

<!-- To make `foot` display `bat` output properly [Read more](https://github.com/nutthawit/alpine-dotfile/wiki/Set-foot-font) -->

<!-- --- -->

<!-- Build zoxide -->
