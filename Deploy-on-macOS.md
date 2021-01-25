Something to keep in mind for macOS:

# Bash

macOS comes with a Bash version with GPLv2 license, it is a version back in 2007:

```sh
$ /bin/bash --version
GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin18)
Copyright (C) 2007 Free Software Foundation, Inc.
```

To use newer version, install from brew:

```sh
$ brew install bash
```

Whitelist it:

```sh
$ sudo vim /etc/shells
```

And add `/usr/local/bin/bash` to `/etc/shells`. Finally set default shell:

```shell
$ chsh -s /usr/local/bin/bash
$ echo $BASH_VERSION
$ sudo chsh -s /usr/local/bin/bash
```

# Vim

When installing using brew, use the cask version, because it has `python/dyn` and `python3/dyn` enabled. Otherwise you need to compile Vim.

I use a Python 3.8.6 version installed by pyenv. Its dynamic library (called framework in macOS) is linked in `vimrc`. To build CPython with framework support on macOS:

1. Uninstall `binutils` with brew temporarily. Usually instead of uninstalling we can do

    ```sh
    $ AR=/usr/bin/ar pyenv install ...
    ```

    but with option in next step this won't work. So we need to uninstall `binutils` and install it back afterwards.

1. Run following in Bash:

    ```sh
    $ PYTHON_CONFIGURE_OPTS="--enable-framework" pyenv install 3.8.6
    ```

I tried this with pyenv-virtualenv but no luck.