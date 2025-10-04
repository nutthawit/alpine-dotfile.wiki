Clone dotfile repository

```sh
DF="${HOME}/.dotfile"
git clone https://github.com/nutthawit/alpine-dotfile.git $DF
```

Apply configure for shell, sway and foot

```sh
mv ~/.ashrc ~/.ashrc-old
mv ~/.profile ~/.profile-old
stow -v sh

mkdir ~/.config/sway
stow -v sway

mkdir ~/.config/foot
stow -v foot
```