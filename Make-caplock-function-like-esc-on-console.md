Configure the Caps Lock key to function as an additional Escape key.

```sh
sudo apk add kbd

sudo mkdir /etc/kbd
echo 'keycode 58 = Escape' | sudo tee /etc/kbd/keymap && \
echo '#!/bin/sh\nloadkeys /etc/kbd/keymap' | sudo tee /etc/local.d/keymap.start && \
sudo chmod +x /etc/local.d/keymap.start && \
sudo rc-update add local default && \
sudo loadkeys /etc/kbd/keymap
```
