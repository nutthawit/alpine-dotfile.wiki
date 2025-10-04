Install Rust compiler

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- --profile default --no-modify-path -y

# Add ${HOME}/.cargo/bin into PATH
source ~/.ashrc

# Verify
echo $PATH
# Output should have /home/$USER/.cargo/bin
/home/tie/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Install C complier and set Rust compile flags

```sh
ss apk add build-base
stow -v cargo
```

> [!NOTE]
> To use `build-next-overlay` after installing it, you must call `stow -v --overwrite=.cargo/config.toml cargo-build-next`

Build Helix

```sh
git clone https://github.com/helix-editor/helix ~/helix
mkdir -p ~/.config/helix/runtime
export HELIX_RUNTIME=~/.config/helix/runtime
cargo install --path ~/helix/helix-term --locked --quiet
mv -v ~/helix/runtime/* ~/.config/helix/runtime/

# Bringing environment variables, EDITOR, and aliases into scope
source /etc/ashrc

# Verify 1
echo $EDITOR
# Output should be
hx

# Verify 2
vi --version
# Output should print
helix 25.07.1 (bfcbef10)

# Verify 3
echo $HELIX_RUNTIME
# Output should be
~/.config/helix/runtime
```