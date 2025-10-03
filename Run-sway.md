Alpine Linux uses [Busybox](https://wiki.alpinelinux.org/wiki/Busybox) Ash shell for its default shell. It is a standard POSIX shell derived from Debian Ash variant.

Setting alias

For non-login shells, Busybox Ash and other POSIX shells do NOT automatically read a startup file like ~/.ashrc. To ensure that both login and non-login shells work consistently, use ENV environment variable in ~/.profile to refer ~/.ashrc file.

Edit file `~/.profile`

```sh
export ENV="$HOME/.ashrc" 
```

Edit file `~/.ashrc`

```sh
alias ss=doas
alias sudo=doas
```

Make capslock to be additional esc key

```sh
apk add kdb

echo 'keycode 58 = Escape' | sudo tee /etc/kbd/keymap && \
echo '#!/bin/sh\nloadkeys /etc/kbd/keymap' | sudo tee /etc/local.d/keymap.start && \
sudo chmod +x /etc/local.d/keymap.start && \
sudo rc-update add local default && \
sudo loadkeys /etc/kbd/keymap
```

Install man-doc

```sh
apk add mandoc mandoc-apropos
```

Setup `eudev` as device manager

```sh
setup-devd udev
```

> [!WARNING]
> If you forget this step, you can also start Sway by using `WLR_LIBINPUT_NO_DEVICES=1 sway -d 2> sway.log`. However, after Sway starts, you will not be able to use your keyboard and mouse.

Install sway

```sh
apk add font-dejavu foot grim i3status sway swayidle swaylockd util-linux-login wl-clipboard wmenu
```

Because we not using *Authentication agents* like `xfce-polkit`, `mate-polkit`, `polkit-gnome` or `polkit-kde-agent`, I will remove the `polkit-elogind` package

```sh
rc-update del polkit
rc-service polkit stop
apk del polkit-elogind
```

And we will switch from the more complex `elogind` to `seatd`.

```sh
YOUR_USER="tie"

rc-update del elogind
rc-service elogind stop
apk del elogind

apk add seatd dbus
rc-update add seatd
rc-service seatd start
adduser $YOUR_USER seat
```

We also remove Xwayland

```sh
apk del xwayland
```

Create a wrapper script to run Sway.

```sh
cat << EOF > /usr/local/bin/run-sway
#!/bin/sh
# Session
export XDG_SESSION_TYPE=wayland
export XDG_SESSION_DESKTOP=sway
export XDG_CURRENT_DESKTOP=sway
export XDG_RUNTIME_DIR=/run/user/`id -u $YOUR_USER`

# Wayland stuff
export MOZ_ENABLE_WAYLAND=1
export QT_QPA_PLATFORM=wayland
export SDL_VIDEODRIVER=wayland
export _JAVA_AWT_WM_NONREPARENTING=1

# Launch Sway with a D-Bus server
exec dbus-run-session sway "$@"
EOF
chmod +x /usr/local/bin/run-sway
```

> Reference: [Using_a_Wrapper_Script_to_Launch_Sway](https://wiki.alpinelinux.org/wiki/Sway#Using_a_Wrapper_Script_to_Launch_Sway)

Create a `.start` file to prepare the `XDG_RUNTIME_DIR` directory.

```sh
YOUR_GROUP="tie"
XDG_RUNTIME_DIR=/run/user/`id -u $YOUR_USER`

cat << EOF > /etc/local.d/create-xdg-runtime-dir.start
#!/bin/sh -eu

# Delete existing directory, create a new one and set permissions
rm -rf $XDG_RUNTIME_DIR
mkdir -p $XDG_RUNTIME_DIR
chown $YOUR_USER:$YOUR_GROUP $XDG_RUNTIME_DIR
chmod 700 $XDG_RUNTIME_DIR
EOF
chmod +x /etc/local.d/create-xdg-runtime-dir.start
rc-update add local default
```

> Read more about [/etc/local.d](https://wiki.gentoo.org/wiki//etc/local.d)

Reboot a linux machine

When your machine is back online, login with your *normal user*. Sway should run immediately

Install firefox and Thai font

```sh
doas apk add firefox font-noto font-noto-thai
doas fc-cache -fv
```



