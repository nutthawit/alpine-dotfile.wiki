Typically, most users will encounter a **login shell** only if either:
* they logged in from a tty, not through a GUI
* they logged in remotely, such as through ssh.

If the shell was started any other way—such as through GNOME’s `gnome-terminal`, KDE’s `konsole`, or even `foot` or `alacritty`—then it is typically not a login shell. [Reference](https://medium.com/@rajsek/zsh-bash-startup-files-loading-order-bashrc-zshrc-etc-e30045652f2e)

Case: **Login shell**—From the bash man page:

> When bash is invoked as an interactive login shell, or as a non-interactive shell with the --login option, it first reads and executes commands from the file /etc/profile, if that file exists. After reading that file, it looks for ~/.bash_profile, ~/.bash_login, and ~/.profile, in that order, and reads and executes commands from the first one that exists and is readable. The --noprofile option may be used when the shell is started to inhibit this behavior.

Case: **Non login shell**—From the bash man page:

> When an interactive shell that is not a login shell is started, bash reads and executes commands from ~/.bashrc, if that file exists. This may be inhibited by using the --norc option. The --rcfile file option will force bash to read and execute commands from file instead of ~/.bashrc.

> [!TIP]
> it's possible that the terminal will give you a non-login interactive shell. Terminals are a blurry area (since you log in into the GUI), many of them offer to configure whether to open a login shell or not. Also commands have that distinction too (`su -` gives you a login shell while plain `su` doesn't, `sudo -i` gives you a login shell while `sudo -s` gives you a non-interactive login shell.) In general, best you can do is ignore that difference, have your `.profile` source `.bashrc` (which is usually done by the distro) and configure everything in `.bashrc`
