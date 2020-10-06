## Install [vim canoline](https://vimawesome.com/plugin/conoline-vim)

### Add plugin

open the `~/.config/nvim/vim-plug/plugins.vim` and `~/.vim/vim-plug/plugins.vim` file via nvim/vim and add the following code:

```
call plug#begin('~/.vim/autoload/plugged')
  ...
  ...
  ...
  " Plugin for vim canoline
  Plug 'miyakogi/conoline.vim'
call plug#end()
```

### Install the plugin

#### Vim / Neovim

Open Vim

```
vim
```

Open Neovim

```
nvim
```

Install the plugins

```
:PlugInstall
```