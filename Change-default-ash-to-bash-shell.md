By default Alpine Linux uses [Busybox](https://wiki.alpinelinux.org/wiki/Busybox) Ash shell for its default shell. It is a standard POSIX shell derived from Debian Ash variant.

But I will use `bash` shell for smooth integration in future

```sh
doas apk add bash bash-completion
```

For who want to use other shell [Read more](https://wiki.alpinelinux.org/wiki/Shell_management#Ash_shell)

sss

Read more on [https://unix.stackexchange.com](https://unix.stackexchange.com/a/439069)

Change default shell by edit `/etc/passwd` manually using an editor of your choice. An example line for a user named `tie` is:

```sh
user:x:1000:1000:tie:/home/user:/bin/bash
```

Logout and login again
