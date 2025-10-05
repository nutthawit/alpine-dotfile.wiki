[PipeWire](https://pipewire.org/) is a multimedia processing engine that aims to improve audio and video handling on Linux. Pipewire can act as a replacement for both [PulseAudio](https://wiki.alpinelinux.org/wiki/PulseAudio) and [ALSA](https://wiki.alpinelinux.org/wiki/ALSA) servers.

The following packages i.e [pipewire](https://pkgs.alpinelinux.org/packages?name=pipewire&branch=edge&repo=&arch=x86_64&maintainer=) and [wireplumber](https://pkgs.alpinelinux.org/packages?name=wireplumber&branch=edge&repo=&arch=x86_64&maintainer=) a session manager are the minimum required packages for getting pipewire to work.

```sh
doas apk add pipewire wireplumber
```

The package [pipewire-pulse](https://pkgs.alpinelinux.org/packages?name=pipewire-pulse&branch=edge&repo=&arch=x86_64&maintainer=) allows pulseaudio applications to use PipeWire as audio server in the backend.

```sh
doas apk add pipewire-pulse
```

ncpamixer is ncurses mixer for PulseAudio inspired by pavucontrol

```sh
apk add ncpamixer
```

```sh
# Install the Sound Open Firmware files
sudo apk add sof-firmware
sudo modprobe snd_hda_intel
sudo apk add alsa-utils
```
