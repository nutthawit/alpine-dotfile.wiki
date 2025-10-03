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

I will use `bash` shell for smooth integration in future

```sh
doas apk add bash bash-completion
```

For who want to use other shell [Read more](https://wiki.alpinelinux.org/wiki/Shell_management#Ash_shell)

Typically, most users will encounter a **login shell** only if either:
* they logged in from a tty, not through a GUI
* they logged in remotely, such as through ssh.

If the shell was started any other way, such as through GNOME’s gnome-terminal or KDE’s konsole or event foot or alacritty, then it is typically **not a login shell** [Read more](https://medium.com/@rajsek/zsh-bash-startup-files-loading-order-bashrc-zshrc-etc-e30045652f2e)

Case: **Login shell** -> From the bash man page:

> When bash is invoked as an interactive login shell, or as a non-interactive shell with the --login option, it first reads and executes commands from the file /etc/profile, if that file exists. After reading that file, it looks for ~/.bash_profile, ~/.bash_login, and ~/.profile, in that order, and reads and executes commands from the first one that exists and is readable. The --noprofile option may be used when the shell is started to inhibit this behavior.

Case: **Non login shell** -> From the bash man page:

> When an interactive shell that is not a login shell is started, bash reads and executes commands from ~/.bashrc, if that file exists. This may be inhibited by using the --norc option. The --rcfile file option will force bash to read and execute commands from file instead of ~/.bashrc.

> [!TIP]
> it's possible that the terminal will give you a non-login interactive shell. Terminals are a blurry area (since you log in into the GUI), many of them offer to configure whether to open a login shell or not. Also commands have that distinction too (`su -` gives you a login shell while plain `su` doesn't, `sudo -i` gives you a login shell while `sudo -s` gives you a non-interactive login shell.) In general, best you can do is ignore that difference, have your `.profile` source `.bashrc` (which is usually done by the distro) and configure everything in `.bashrc` 

Read more on [https://unix.stackexchange.com](https://unix.stackexchange.com/a/439069)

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

Install `seatd`

```sh
YOUR_USER="tie"

apk add seatd dbus
rc-update add seatd
rc-service seatd start
adduser $YOUR_USER seat
```

Create a wrapper script to run Sway.

```sh
cat << 'EOF' > /usr/local/bin/run-sway
#!/bin/sh
# Session
export XDG_SESSION_TYPE=wayland
export XDG_SESSION_DESKTOP=sway
export XDG_CURRENT_DESKTOP=sway
export XDG_RUNTIME_DIR=/run/user/"$(id -u $USER)"

# Wayland stuff
export MOZ_ENABLE_WAYLAND=1
export QT_QPA_PLATFORM=wayland
export SDL_VIDEODRIVER=wayland
export _JAVA_AWT_WM_NONREPARENTING=1

# Launch Sway with a D-Bus server
dbus-run-session -- sway "$@"
EOF
chmod +x /usr/local/bin/run-sway
```

Read more [Using_a_Wrapper_Script_to_Launch_Sway](https://wiki.alpinelinux.org/wiki/Sway#Using_a_Wrapper_Script_to_Launch_Sway)

Create a `.start` file to create the `XDG_RUNTIME_DIR` directory at system startup.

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

> Read more on [https://wiki.gentoo.org/wiki//etc/local.d](https://wiki.gentoo.org/wiki//etc/local.d)

Auto start sway when login tty 1

```sh
cat << 'EOF' >> ~/.profile

# Autostart sway when login tty 1
if [ "$(tty)" = "/dev/tty1" ]; then
     run-sway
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



