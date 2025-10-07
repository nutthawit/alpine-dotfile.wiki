By default Alpine Linux uses [Busybox](https://wiki.alpinelinux.org/wiki/Busybox) Ash shell for its default shell. It is a standard POSIX shell derived from Debian Ash variant.

For non-login shells, Busybox Ash and other POSIX shells do NOT automatically read a startup file like ~/.ashrc. To ensure that both login and non-login shells work consistently, use ENV environment variable in `~/.profile` to refer `~/.ashrc` file. [Read more about Login vs Non-login shell](https://github.com/nutthawit/alpine-dotfile/wiki/Login-vs-Non-login-shell)

## Configuration

1. Edit the `~/.profile` as follows:

```sh
export ENV="$HOME/.ashrc"
```

2. Now aliases can be added in the startup file `~/.ashrc` as follows:

```sh
alias sudo=doas
alias ss=doas
```

3. Activate new alias by:

```sh
source ~/.ashrc
```

## See also

[https://wiki.alpinelinux.org/wiki/Shell_management](https://wiki.alpinelinux.org/wiki/Shell_management)
