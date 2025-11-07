## Prerequisite

[Create the privileged container](https://github.com/nutthawit/alpine-dotfile/wiki/Lxc-cosmic-builder-setup)

## On host

```sh
ct_name=cosmic
lxc-login -n $ct_name
```

## Inside the contianer

Enable extra-testing

```sh
sudo sed -i '/^#\[extra-testing\]/,/^#Include = \/etc\/pacman\.d\/mirrorlist/s/^#//' /etc/pacman.conf
```

Update package database

```sh
sudo pacman -Syu
```

Install shared libraries

```sh
sudo pacman -S extra/seatd
```

Install required header files

```sh
sudo pacman -S \
extra/libdisplay-info \
extra/libinput \
extra/pixman \
extra-testing/libxkbcommon \
extra/mesa
```

```sh
cd ~/wayland-rs/cosmic-epoch/cosmic-comp
make all
```
