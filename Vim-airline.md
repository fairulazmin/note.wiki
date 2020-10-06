## Install vim airline

### Add plugin

open the `~/.config/nvim/vim-plug/plugins.vim` and `~/.vim/vim-plug/plugins.vim` file via nvim/vim and add the following code:

```
call plug#begin('~/.vim/autoload/plugged')
  ...
  ...
  ...
  " Plugin for vim-airline
  Plug 'vim-airline/vim-airline'
  Plug 'vim-airline/vim-airline-themes'
call plug#end()
```

### Create theme directory

#### Vim

Make directory for theme

```
mkdir ~/.vim/theme
```

Create airline.vim file

```
touch ~/.vim/theme/airline.vim
```

#### Neovim

Make directory for theme

```
mkdir ~/.config/nvim/theme
```

Create a airline.vim file

```
touch ~/.config/nvim/theme/airline.vim
```

### Source the plugins

#### Vim
Add the following line to `.vimrc`
```
source $HOME/.vim/theme/airline.vim
```

#### Neovim
Add the following line to `init.vim`
```
source $HOME/.config/nvim/theme/airline.vim
```