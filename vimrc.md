This page explains some settings in [`vimrc`](https://github.com/g6ai/dotfiles/blob/master/vim/vimrc).

# Cursor setting

gVim handles cursor automatically: blinking block in normal (command) mode, blinking bar in insert mode. To mimic this behavior for command-line Vim, I configure variables `t_SI` (INSERT mode), `t_SR` (REPLACE mode), and `t_EI (NORMAL mode), respectively:

```vim
let &t_SI .= "\e[5 q" " SI = INSERT mode
let &t_SR .= "\e[4 q" " SR = REPLACE mode
let &t_EI .= "\e[1 q" " EI = NORMAL mode (ELSE)
```

Similar to [`inputrc`](https://github.com/g6ai/dotfiles/wiki/inputrc), these configs need to modify for tmux:

```vim
let &t_SI .= "\ePtmux;\e\e[5 q\e\\"
let &t_SR .= "\ePtmux;\e\e[4 q\e\\"
let &t_EI .= "\ePtmux;\e\e[1 q\e\\"
```

To intialise cursor shape on startup:

```vim
augroup ResetCursorShape
  au!
  "autocmd VimEnter * startinsert | stopinsert
  autocmd VimEnter * normal! :startinsert :stopinsert
  "autocmd VimEnter * :normal :startinsert :stopinsert
augroup END
```

This works for ordinary Bash session and tmux session. `silent !echo` approach breaks cursor position when Vim exits, see this [GitHub issue comment](https://github.com/vim/vim/issues/1630#issuecomment-293058227).

And to reset cursor to blinking bar when Vim exits:

```vim
autocmd VimLeave * silent !echo -ne "\e[5 q"
```
