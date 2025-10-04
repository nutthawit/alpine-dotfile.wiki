Install required software

```sh
apk add btop curl git lazygit stow
```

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

Apply shell configure for root

```sh
doas cp "${DF}/etc/ashrc" /etc/ashrc
doas cp "${DF}/root/.ashrc" /root/.ashrc
doas cp "${DF}/root/.profile" /root/.profile
```

Install Rust compiler

```sh
doas apk add mold

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- --profile default --no-modify-path -y

# Add ${HOME}/.cargo/bin into PATH
source ~/.ashrc

# Verify
echo $PATH
# Output should have /home/$USER/.cargo/bin
/home/tie/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```