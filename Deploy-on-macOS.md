# Bash

macOS comes with a Bash version with GPLv2 license, it is a version back in 2007:

```console
$ /bin/bash --version
GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin18)
Copyright (C) 2007 Free Software Foundation, Inc.
```

To use newer version,

1. Install from brew:

    ```console
    $ brew install bash
    ```

1. Whitelist it:

    ```console
    $ sudo vim /etc/shells
    ```

    And add `/usr/local/bin/bash` to `/etc/shells`.

1. Finally set default shell:

    ```console
    $ chsh -s /usr/local/bin/bash
    $ echo $BASH_VERSION
    $ sudo chsh -s /usr/local/bin/bash
    ```

# tmux-256color

Do not set `$TERM` in `bashrc`! It should be set by terminal emulator. However, to make prompt `$PS1` display properly (italics) in tmux, it's best to use `tmux-256color` as tmux default-terminal, as in [`tmux.conf`](https://github.com/g6ai/dotfiles/blob/master/tmux/tmux.conf). And `ncurses` in macOS does not provide the right terminfo out-of-box, which creates problem for using Vim in tmux session. To enable `tmux-256color` terminfo support in macOS:

1. Install ncurses:

    ```console
    $ brew install ncurses
    ```

1. Get terminfo database:

    ```console
    $ /usr/local/opt/ncurses/bin/infocmp tmux-256color > ~/tmux-256color.info
    ```

1. Compile `tmux-256color` terminfo:

    ```console
    $ tic -xe tmux-256color tmux-256color.info
    ```

    This creates a compiled entry in `~/.terminfo`.

    To use `tmux-256color` for all users:

    ```console
    $ sudo tic -xe tmux-256color tmux-256color.info
    ```

    The result is placed into `/usr/share/terminfo`.

1. Check to make sure you can use the compiled description:

    ```console
    $ infocmp -x tmux-256color
    ```

Ref:

* https://github.com/tmux/tmux/issues/1257#issuecomment-581378716
* https://gist.github.com/bbqtd/a4ac060d6f6b9ea6fe3aabe735aa9d95
* https://jdhao.github.io/2018/10/19/tmux_nvim_true_color/

# Vim

## Python

When installing using brew, use the cask version, because it has `python/dyn` and `python3/dyn` enabled. Otherwise you need to compile Vim.

I use a Python 3.8.6 version installed by pyenv. Its dynamic library (called framework in macOS) is linked in `vimrc`. To build CPython with framework support on macOS:

1. Uninstall `binutils` with brew temporarily. Usually instead of uninstalling we can do

    ```console
    $ AR=/usr/bin/ar pyenv install ...
    ```

    but with option in next step this won't work. So we need to uninstall `binutils` and install it back afterwards.

1. Run following in Bash:

    ```console
    $ PYTHON_CONFIGURE_OPTS="--enable-framework" pyenv install 3.8.6
    ```

I tried this with pyenv-virtualenv but no luck.

## Colour scheme

### Set colour scheme on Vim startup

This command queries system appearance:

```console
$ defaults read -g AppleInterfaceStyle
```

In my [vimrc](https://github.com/g6ai/dotfiles/blob/master/vim/vimrc), function `MacBackground()` utilises it.

### Change gVim colour theme with system appearance

Per [this pull](https://github.com/macvim-dev/macvim/pull/929) of MacVim:

* An event `OSAppearanceChanged` is added. This event is emitted when MacVim changes its appearance.
* A vim variable `v:os_appearance` is added. This variable reflects the appearance setting.

In my [vimrc](https://github.com/g6ai/dotfiles/blob/master/vim/vimrc), function `MacGUIBackground()` utilises it.
