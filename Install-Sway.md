By default Alpine Linux uses [Busybox](https://wiki.alpinelinux.org/wiki/Busybox) Ash shell for its default shell. It is a standard POSIX shell derived from Debian Ash variant.

Setting alias

For non-login shells, Busybox Ash and other POSIX shells do NOT automatically read a startup file like ~/.ashrc. To ensure that both login and non-login shells work consistently, use ENV environment variable in ~/.profile to refer ~/.ashrc file.

1. Edit the `~/.profile` as follows:

```sh
export ENV="$HOME/.ashrc"
```

2. Now aliases can be added in the startup file `~/.ashrc` as follows:

```sh
alias sudo=doas
alias ss=doas
```

3. Activate new alias by:

```sh
source ~/.ashrc
```

Make capslock to be additional esc key

```sh
sudo apk add kbd

sudo mkdir /etc/kbd
echo 'keycode 58 = Escape' | sudo tee /etc/kbd/keymap && \
echo '#!/bin/sh\nloadkeys /etc/kbd/keymap' | sudo tee /etc/local.d/keymap.start && \
sudo chmod +x /etc/local.d/keymap.start && \
sudo rc-update add local default && \
sudo loadkeys /etc/kbd/keymap
```

Install man-doc

```sh
sudo apk add mandoc mandoc-apropos
```

Setup `eudev` as device manager

```sh
sudo setup-devd udev
```

> [!WARNING]
> If you forget this step, you can also start Sway by using `WLR_LIBINPUT_NO_DEVICES=1 sway -d 2> sway.log`. However, after Sway starts, you will not be able to use your keyboard and mouse.

Install sway

```sh
sudo apk add font-dejavu foot grim i3status sway swaybg swayidle swaylock swaylockd wl-clipboard wmenu
```

Install `seatd`

```sh
YOUR_USER="tie"

sudo apk add seatd dbus
sudo rc-update add seatd
sudo rc-service seatd start
sudo adduser $YOUR_USER seat
```

Create a wrapper script to run Sway.

```sh
cat << 'EOF' | sudo tee /usr/local/bin/run-sway > /dev/null
#!/bin/sh
# Session
export XDG_SESSION_TYPE=wayland
export XDG_SESSION_DESKTOP=sway
export XDG_CURRENT_DESKTOP=sway
export XDG_RUNTIME_DIR=/run/user/"$(id -u $USER)"
export XDG_RUNTIME_CONFIG="${HOME}/.config"

# Wayland stuff
export MOZ_ENABLE_WAYLAND=1
export QT_QPA_PLATFORM=wayland
export SDL_VIDEODRIVER=wayland
export _JAVA_AWT_WM_NONREPARENTING=1

# Launch Sway with a D-Bus server
dbus-run-session -- sway "$@"
EOF
sudo chmod +x /usr/local/bin/run-sway
```

Read more [Using_a_Wrapper_Script_to_Launch_Sway](https://wiki.alpinelinux.org/wiki/Sway#Using_a_Wrapper_Script_to_Launch_Sway)

Create a `.start` file to create the `XDG_RUNTIME_DIR` directory at system startup.

```sh
YOUR_GROUP="tie"
XDG_RUNTIME_DIR=/run/user/`id -u $YOUR_USER`

cat << EOF | sudo tee /etc/local.d/create-xdg-runtime-dir.start > /dev/null

#!/bin/sh -eu

# Delete existing directory, create a new one and set permissions
rm -rf $XDG_RUNTIME_DIR
mkdir -p $XDG_RUNTIME_DIR
chown $YOUR_USER:$YOUR_GROUP $XDG_RUNTIME_DIR
chmod 700 $XDG_RUNTIME_DIR
EOF
sudo chmod +x /etc/local.d/create-xdg-runtime-dir.start
sudo rc-update add local default
```

> Read more on [https://wiki.gentoo.org/wiki//etc/local.d](https://wiki.gentoo.org/wiki//etc/local.d)

Auto start sway when login tty 1

```sh
cat << 'EOF' >> ~/.profile

# Autostart sway when login tty 1
if [ "$(tty)" = "/dev/tty1" ]; then
     run-sway -d 2> ~/sway.log
fi
EOF
```

> [!TIP]
> If you encounter a problem use `sway -d 2> ~/sway.log` to view log

Reboot a linux machine

When your machine is back online, login with your *normal user*. Sway should run immediately

Install firefox and Thai font

```sh
doas apk add firefox font-noto font-noto-thai
doas fc-cache -fv
```

Install required software

```sh
doas apk add btop curl git lazygit stow
```

Clone dotfile repository

```sh
DF="${HOME}/.dotfile"
git clone https://github.com/nutthawit/alpine-dotfile.git $DF
```

[Install IBMPlexMono font](https://github.com/nutthawit/alpine-dotfile/wiki/Install-font)

Apply configure for shell, sway, foot and git

```sh
mv ~/.ashrc ~/.ashrc-old
mv ~/.profile ~/.profile-old
stow -v sh

mkdir ~/.config/sway
stow -v sway

mkdir ~/.config/foot
stow -v foot

stow -v git
```

Apply shell configure for root

```sh
doas cp "${DF}/etc/ashrc" /etc/ashrc
doas cp "${DF}/root/.ashrc" /root/.ashrc
doas cp "${DF}/root/.profile" /root/.profile

# Verify
echo $EDITOR
# Output should be
vi
```


