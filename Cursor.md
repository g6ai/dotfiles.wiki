Cursor settings for

* Bash, Zsh
* tmux
* Vim, Neovim

in different terminal emulators.

# Bash

See [inputrc](https://github.com/g6ai/dotfiles/wiki/inputrc), the [vi mode string](https://github.com/g6ai/dotfiles/wiki/inputrc#vi-mode-string) section. Both cursor settings in normal Bash session and tmux session are discussed there.

# Zsh

Cursor in Zsh are managed by a Zsh plugin [Zsh Vi Mode](https://github.com/jeffreytse/zsh-vi-mode). The Zsh plugins are managed by [Oh My Zsh](https://ohmyz.sh/).

# tmux

From tmux manual, [TERMINFO_EXTENSIONS](https://man7.org/linux/man-pages/man1/tmux.1.html#TERMINFO_EXTENSIONS) section:

> *Ss, Se*  Set or reset the cursor style.  If set, a sequence such as
> this may be used to change the cursor to an underline:
>
>       $ printf '\033[4 q'
>
> If Se is not set, Ss with argument 0 will be used to reset
> the cursor style instead.

So this line is usually added to `tmux.conf`:

```tmux
set -ga terminal-overrides '*:Ss=\E[%p1%d q:Se=\E[5 q'
```

*n.b.* per this [tmux issue comment](https://github.com/tmux/tmux/issues/1416#issuecomment-408641936):

> Try \033 or \E instead of \e in terminal-overrides, I don't think we support \e.

Relevant tmux issues: https://github.com/tmux/tmux/issues/1557 and https://github.com/tmux/tmux/issues/1416.

# Vim

See [vimrc](https://github.com/g6ai/dotfiles/wiki/vimrc), the [Cursor setting](https://github.com/g6ai/dotfiles/wiki/vimrc#cursor-setting) section.

# Neovim

## Official [FAQ](https://github.com/neovim/neovim/wiki/FAQ) in Neovim GitHub repo

Most cursor-relevant issues have already been discussed in the FAQ, here are a selection of most imperative ones:

* [Cursor style isn't restored after exiting or suspending and resuming Nvim](https://github.com/neovim/neovim/wiki/FAQ#cursor-style-isnt-restored-after-exiting-or-suspending-and-resuming-nvim)
* [Cursor shape doesn't change in tmux](https://github.com/neovim/neovim/wiki/FAQ#cursor-shape-doesnt-change-in-tmux)

## Sections in [Neovim doc](https://neovim.io/doc/user/index.html) relevant to cursor

* [guicursor](https://neovim.io/doc/user/options.html#'guicursor')
* [tui-cursor-shape](https://neovim.io/doc/user/term.html#tui-cursor-shape)
* [tui-cursor-tmux](https://neovim.io/doc/user/term.html#tui-cursor-tmux)
