## Installation

### Install neovim

```sh
sudo yay -S neovim-git lua luarocks wl-clipboard lazygit
```

### Install tmux

```sh
sudo pacman -S tmux
stow -v tmux
```

### Install rustc

```sh
# install rustc via rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- --profile default --no-modify-path -y
stow -v sh-arch
source ~/.bashrc
echo $PATH

# install llvm
sudo pacman -S clang lld
stow -v cargo
```

### Install btrbk

```sh
sudo yay -S btrbk
```

## Configuration

### Enable tmux navigate inside vim sessions

1. If you are using lazy.nvim. Add the following plugin to your configuration (`~/.config/nvim/init.lua`).

```lua
{
  "christoomey/vim-tmux-navigator",
  cmd = {
    "TmuxNavigateLeft",
    "TmuxNavigateDown",
    "TmuxNavigateUp",
    "TmuxNavigateRight",
    "TmuxNavigatePrevious",
    "TmuxNavigatorProcessList",
  },
  keys = {
    { "<c-h>", "<cmd><C-U>TmuxNavigateLeft<cr>" },
    { "<c-j>", "<cmd><C-U>TmuxNavigateDown<cr>" },
    { "<c-k>", "<cmd><C-U>TmuxNavigateUp<cr>" },
    { "<c-l>", "<cmd><C-U>TmuxNavigateRight<cr>" },
    { "<c-\\>", "<cmd><C-U>TmuxNavigatePrevious<cr>" },
  },
}
```

2. Add the following to your `~/.tmux.conf` file:

```sh
# Smart pane switching with awareness of Vim splits.
# See: https://github.com/christoomey/vim-tmux-navigator
vim_pattern='(\S+/)?g?\.?(view|l?n?vim?x?|fzf)(diff)?(-wrapped)?'
is_vim="ps -o state= -o comm= -t '#{pane_tty}' \
    | grep -iqE '^[^TXZ ]+ +${vim_pattern}$'"
bind-key -n 'C-h' if-shell "$is_vim" 'send-keys C-h'  'select-pane -L'
bind-key -n 'C-j' if-shell "$is_vim" 'send-keys C-j'  'select-pane -D'
bind-key -n 'C-k' if-shell "$is_vim" 'send-keys C-k'  'select-pane -U'
bind-key -n 'C-l' if-shell "$is_vim" 'send-keys C-l'  'select-pane -R'
tmux_version='$(tmux -V | sed -En "s/^tmux ([0-9]+(.[0-9]+)?).*/\1/p")'
if-shell -b '[ "$(echo "$tmux_version < 3.0" | bc)" = 1 ]' \
    "bind-key -n 'C-\\' if-shell \"$is_vim\" 'send-keys C-\\'  'select-pane -l'"
if-shell -b '[ "$(echo "$tmux_version >= 3.0" | bc)" = 1 ]' \
    "bind-key -n 'C-\\' if-shell \"$is_vim\" 'send-keys C-\\\\'  'select-pane -l'"

bind-key -T copy-mode-vi 'C-h' select-pane -L
bind-key -T copy-mode-vi 'C-j' select-pane -D
bind-key -T copy-mode-vi 'C-k' select-pane -U
bind-key -T copy-mode-vi 'C-l' select-pane -R
bind-key -T copy-mode-vi 'C-\' select-pane -l
```

Then, restart Neovim and lazy.nvim will automatically install the plugin and configure the keybindings.

### Enable rust-analyzer

To enable rust-analyzer, search for `rust_analyzer = {}` in the file `~/.config/nvim/init.lua`, uncomment it, and update it with the following content:

```lua
local servers = {
  -- clangd = {},
  -- gopls = {},
  -- pyright = {},
  rust_analyzer = {
    settings = {
      ['rust-analyzer'] = {
        diagnostics = {
          enable = false,
        },
        imports = {
          granularity = {
            group = 'module',
          },
          prefix = 'self',
        },
        cargo = {
          buildScripts = {
            enable = true,
          },
        },
        procMacro = {
          enable = true,
        },
      },
    },
  },
--
-- ...
```

### Create machine startup snapshot with btrbk

*Run the following commands as root `sudo -s`*

1. Create systemd service

```sh
cat << 'EOF' > /etc/systemd/system/create-machine-startup-snapshot.service
[Unit]
Description=Create Btrfs machine startup snapshots
DefaultDependencies=no
After=local-fs.target
Before=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/create-machine-startup-snapshot
RemainAfterExit=no

[Install]
WantedBy=multi-user.target
EOF
systemctl enable create-machine-startup-snapshot
```

2. Create a startup script

```sh
cat << 'EOF' > /usr/local/bin/create-machine-startup-snapshot 
#!/usr/bin/bash

set -eu

TARGET_DIR="${1:-/mnt/btr_pool/btrbk_snapshots}"

# Delete old machine start snapshots
find "$TARGET_DIR" -maxdepth 1 -name "*machine_start*" -type d -print -exec btrfs subvolume delete {} \;

# Create new snapshots
snap @ machine_start
snap home machine_start
EOF
chmod +x /usr/local/bin/create-machine-startup-snapshot 
```

3. Create the `snap` command (a wrapper script)

```sh
cat << 'EOF' > /usr/local/bin/snap 
#!/usr/bin/bash
#
# snap

show_example() {
        echo "Usage: $0 <subvol_name> <description>"
    echo "Example: $0 @ firefox_installed"
}

if [ $# -eq 0 ]; then
    show_example
        exit 1
fi

if [ "$(id -u)" -ne 0 ]; then
  echo "This script must be run with 'sudo' or as the 'root' user."
  exit 1
fi

subvol_name="$1"
description="$2"

if [ "$subvol_name" == "@" ]; then
        btrbk snapshot -c /etc/btrbk/btrbk-@.conf @ | rename-snapshot "$description"
elif [ "$subvol_name" == "home" ]; then
        btrbk snapshot -c /etc/btrbk/btrbk-home.conf @home | rename-snapshot "$description"
else
        show_example
    exit 1
fi
EOF
chmod +x /usr/local/bin/snap
```

4. Create the `rename-snapshot` command

```sh
cat << 'EOF' > /usr/local/bin/rename-snapshot
#!/usr/bin/bash
#
# rename-snapshot

# Check if description parameter is provided
if [ $# -eq 0 ]; then
    echo "Usage: $0 <description>"
    echo "Example: btrbk snapshot -c /etc/btrbk/btrbk-@.conf @ | $0 firefox_installed"
    exit 1
fi

description="$1"

# Read from stdin if piped, otherwise use first argument
if [ ! -t 0 ]; then
    # Reading from pipe
    input=$(cat)
fi

# Extract just the snapshot name (home.20251006T0809 or @.20251006T0809)
snapshot_name=$(echo "$input" | grep -oE '(@home|@)\.[0-9]{8}T[0-9]{4}')

if [ -z "$snapshot_name" ]; then
    echo "Error: Could not extract snapshot name from input"
    exit 1
fi

subvol="${snapshot_name%.*}"      # Everything before the last dot
timestamp="${snapshot_name#*.}"   # Everything after the first dot

# New name format with custom description
new_name=${subvol}.${description}.${timestamp}

# Rename the snapshot
mv "/mnt/btr_pool/btrbk_snapshots/$snapshot_name" "/mnt/btr_pool/btrbk_snapshots/$new_name"
echo "Renamed: $snapshot_name -> $new_name"
EOF
chmod +x /usr/local/bin/rename-snapshot
```

Then, restart a machine and snapshot will automatically create when the machine startup.

### Compile ripgrep and fd-find for used in neovim

```sh
cargo install -q --locked ripgrep
cargo install -q --locked fd-find
```

### Custom prompt with starship

```sh
cargo install -q --locked starship
```

If you don't have these lines in `~/.bashrc`, add them.

```sh
# If startship is installed do:
if command -v starship > /dev/null; then
    eval "$(starship init bash)"
fi
```

### History search with fzf

```sh
sudo pacman -S fzf
```

If you don't have these lines in `~/.bashrc`, add them.

```sh
# If fzf is installed do:
if command -v fzf > /dev/null; then
    eval "$(fzf --bash)"
fi
```

### Smarter cd command

```sh
cargo install zoxide --locked -q
```

If you don't have these lines in `~/.bashrc`, add them.

```sh
# If zoxide is installed do:
if command -v zoxide > /dev/null; then
    eval "$(zoxide init bash)"
fi
```

### Manage password with KeePassXC

```sh
sudo pacman -S keepassxc
```

Install Dropbox Headless

```sh
cd ~ && wget -O - "https://www.dropbox.com/download?plat=lnx.x86_64" | tar xzf -
```

Make su

```sh
sudo -s
```

Create systemd service

```sh
cat << 'EOF' >> /etc/systemd/system/dropbox-headless.service
[Unit]
Description=Dropbox Headless

[Service]
ExecStart=/home/tie/.dropbox-dist/dropboxd
Restart=on-failure

[Install]
WantedBy=default.target
EOF
chmod +x /etc/systemd/system/dropbox-headless.service
systemctl enable --now dropbox-headless.service
```

### Create unprivileged containers with LXC

```sh
sudo pacman -S lxc arch-install-scripts
```

Make su

```sh
sudo -s
```

Mapping to the containerized uid/gid pairs for each user who shall be able to run the containers. The example below is simply for the root user (and systemd system unit):

```sh
echo "lxc.idmap = u 0 100000 65536" >> /etc/lxc/default.conf
echo "lxc.idmap = g 0 100000 65536" >> /etc/lxc/default.conf
echo "root:100000:65536" >> /etc/subuid
echo "root:100000:65536" >> /etc/subgid
```

Delegate unprivileged cgroups by creating a systemd unit

```sh
mkdir /etc/systemd/system/user@.service.d
cat << 'EOF' > /etc/systemd/system/user@.service.d/delegate.conf
[Service]
Delegate=cpu cpuset io memory pids
EOF
systemctl daemon-reload
```

The changes take effect when the `user@.service` is started or restarted. Since this service manages your entire user session, you must generally **log out and log back in** for the new configuration to apply fully.

You can then verify the configuration by checking the full unit file, including the drop-in:

```sh
systemctl cat user@$(id -u).service
```

Make su

```sh
sudo -s
```

Enable lxc-net.service

```sh
cat << 'EOF' > /etc/default/lxc-net
USE_LXC_BRIDGE="true"
LXC_BRIDGE="lxcbr0"
LXC_ADDR="10.0.3.1"
LXC_NETMASK="255.255.255.0"
LXC_NETWORK="10.0.3.0/24"
LXC_DHCP_RANGE="10.0.3.2,10.0.3.254"
LXC_DHCP_MAX="253"
EOF
systemctl disable --now firewalld.service
systemctl enable --now lxc-net.service
```

Now the default Bridge lxcbr0 should appear

```sh
ip a
```

Create unprivileged user network administration file.

```sh
cat << 'EOF' > /etc/lxc/lxc-usernet
tie veth lxcbr0 10
EOF
```

Configure the file with the user needing to create containers. The bridge will be the same as defined in `/etc/default/lxc-net`

A copy of the `/etc/lxc/default.conf` is needed in the non-root user's home directory, e.g. `~/.config/lxc/default.conf` (create the directory if needed).

*Now if you are root, exit to normal user before continue!* 

```sh
mkdir ~/.config/lxc
sudo cp /etc/lxc/default.conf ~/.config/lxc/default.conf
sudo chown tie:tie ~/.config/lxc/default.conf
```

Create the container

```sh
ct_name=CHANGEME
lxc-create --name $ct_name --template download -- --dist archlinux --release current --arch amd64
```

Start the container

```sh
lxc-start --name $ct_name --logfile "/tmp/${ct_name}.log" --logpriority debug
```

Attach to container and set the root password

```sh
lxc-attach --name $ct_name

passwd
```

Now you can login to the container

```sh
lxc-console --name $ct_name
```

**Error 1**

If you encounter the error like:

```sh
147 lxc-start cosmic 20251106032411.188 ERROR    start - ../src/lxc/start.c:print_top_failing_dir:100 - Permission denied - Could not access /home/tie. Please grant it x access, or add an ACL for the container root
```

The log entry indicates that the container cosmic (running as its own unprivileged user/ID-mapped user) is attempting to access the directory /home/tie on the host system, and it is being blocked with a "Permission denied" error at the kernel level.

The critical requirement is the "execute" (x) permission on the directory path. The x permission on a directory allows a user to traverse it (i.e., pass through it to access contents in subdirectories). Without x access to /home/tie, the container cannot access any deeper path it may need.

Method 1: Change Directory Permissions (Simplest)

```sh
chmod o+x /home/tie
```

Method 2: Use Access Control Lists (ACLs) (Recommended for Security)

TODO

**Error 2**

If you encounter the error like:

```sh
200 lxc-start cosmic 20251106033553.476 ERROR network - ../src/lxc/network.c:lxc_create_network_unpriv_exec:3029 - lxc-user-nic failed to configure requested network: ../src/lxc/cmd/lxc_user_nic.c: 1211: main: Quota reac hed
```

Each unprivileged user (non-root) running LXC containers can only create a limited number of veth pairs (virtual Ethernet interfaces).
This limit is defined in `/etc/lxc/lxc-usernet` with lines like:

```sh
<username> veth <bridge> <limit>
```

Example:

```sh
myuser veth lxcbr0 10
```

Fix by incresed the `<limit>`

**Mount dir to container**

.local/share/lxc


## See also

> [https://github.com/christoomey/vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator
)

> [https://wiki.archlinux.org/title/Linux_Containers#Setup](https://wiki.archlinux.org/title/Linux_Containers#Setup)





