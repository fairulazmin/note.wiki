### Add plugin

open the `~/.config/nvim/vim-plug/plugins.vim` file via nvim and add the following code:

```
call plug#begin('~/.vim/autoload/plugged')
  ...
  ...
  ...
  Plug Plug 'neoclide/coc.nvim'
call plug#end()
```
### Install plug

#### Neovim

Open Neovim

```
nvim
```

Install all the plugins

```
:PlugInstall
```

### Source the plugins

#### Neovim
Add the following line to `init.vim`
```
source $HOME/.config/nvim/vim-plug/coc.vim
```

