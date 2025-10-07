## Prequisite

[Pipewire install](https://github.com/nutthawit/alpine-dotfile/wiki/Pipewire-install)

## Installation

Install bluethooth

```sh
ss apk add bluez bluez-openrc pipewire-spa-bluez bluetuith
```

Enable bluetuith

```sh
doas rc-update add bluetooth
doas rc-service bluetooth start
```

## Usage

Connect

```sh
bluetuith
```

