Install IBMPlexMono font

```sh
mkdir /tmp/ibm-font
wget https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/IBMPlexMono.zip -O /tmp/ibm-font/IBMPlexMono.zip
cd /tmp/ibm-font
unzip -q IBMPlexMono.zip
cp *.ttf ~/.local/share/fonts/
fc-cache -f
```

```sh
mkdir /tmp/gomono-font
wget https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/Go-Mono.zip /tmp/gomono-font/Go-Mono.zip
cd /tmp/gomono-font
unzip -q Go-Mono.zip
cp *.ttf ~/.local/share/fonts/
fc-cache -f
```
