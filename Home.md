- Vim
  - [Installation](https://github.com/fairulazmin/note/wiki/Installation)
  - [Vim airline](https://github.com/fairulazmin/note/wiki/Vim-airline)
  - [Dracula](https://github.com/fairulazmin/note/wiki/Dracula)
  - [Coc](https://github.com/fairulazmin/note/wiki/Coc)
  - [Vim sneak](https://github.com/fairulazmin/note/wiki/Vim-sneak)
  - [More plugins](https://github.com/fairulazmin/note/wiki/More-plugins)
- [Git](https://github.com/fairulazmin/note/wiki/Git)
- [React](https://github.com/fairulazmin/note/wiki/React)

---

# Commands / Shortcuts
## [Vim](https://gist.github.com/tuxfight3r/0dca25825d9f2608714b)
### NORMAL MODE -> INSERT MODE
```
cc             -   Delete current line and enter insert mode (unlike dd which leaves you in normal mode)
C              -   Delete (change) from cursor to end of line, and enter insert mode
```
### DELETION
```
D              -   Delete until end of line
```
### VISUAL MODE
```
~              -   Swap case under selection
```
### BUFFERS
```
:ls            -   list / show available buffers
:e filename    -   Edit a file in a new buffer
:bn            -   go to next buffer
:bp            -   go to previous buffer
:bd            -   unload a buffer (close a file)
:bw            -   unload a buffer and deletes it
```
### TAB
```
:tabe filename -   opens the file in newtab
:tabe          -   open an empty tab
gt             -   go to next tab
gT             -   go to previous tab
CTRL+W T       -   Break out current window into a new tabview
CTRL+W o       -   Close every window in the current tabview but the current one
CTRL+W n       -   create a new window in the current tabview
CTRL+W c       -   Close current window in the current tabview
```
### WINDOW
```
CTRL+w s       -   Split current window horizontally
CTRL+w v       -   Split current window vertically
CTRL+w c       -   Close current window
CTRL+W r       -   Swap bottom/top if split horizontally
CTRL+W R       -   Swap top/bottom if split horizontally
CTRL+w CTRL+w  -   switch between windows
CTRL+w UP      -   Move to the top window from current window
CTRL+w DOWN    -   Move to the bottom window from current window
CTRL+w LEFT    -   Move to the left window from current window
CTRL+w RIGHT   -   Move to the right window from current window
CTRL+w >       -   Incrementally increase the window to the right.
CTRL+w <       -   Incrementally increase the window to the left.
CTRL+w -       -   Incrementally decrease the window's height.
CTRL+w +       -   Incrementally increase the window's height.
```
## Neovim
```
:term          -   open terminal
```

## [Coc explorer](https://github.com/weirongxu/coc-explorer) (Neovim only)
```
<space>e       -   open explorer
<space>f       -   open explorer (floating window)
s              -   open and split current window horizontally
E              -   open and split current window vertically
t              -   open in new tab
.              -   toggleHidden
gf             -   gotoSource:file
gb             -   gotoSource:buffer

```

## [Vim surround](https://github.com/tpope/vim-surround)

**you surround inner word**, `ysiw'`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/ysiw.gif)

**delete surround**, `ds'`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/ds.gif)

**you surround inner Word**, `ysiW"`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/ysi_W.gif)

**VISUAL - surround**, `veeeS{`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/v_eee_S_.gif)

**change surround**, `cs"[`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/cs__.gif)

**you surround line word** with spaces, `yss{`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/yss_oc.gif)

**you surround line word** without spaces, `yss}`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/yss_cc.gif)

**you surround two around words**, `ys2aW<h1>`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/ys2aW_tag.gif)

**delete surround tag**, `dst`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/dst.gif)

**change inside (**, `ci(`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/ci\(.gif)

**change inside tag**, `cit`

![img](https://github.com/fairulazmin/note/blob/main/readme_img/cit.gif)

## [Sneak](Plug 'justinmk/vim-sneak')
```
s{char}{char}  -   search forward
S{char}{char}  -   search backward
;              -   to go to the next match
```

## [Commentary](https://vimawesome.com/plugin/commentary-vim)
```
gcc            -   comment out a line
gcap           -   comment out a paragraph
gc             -   comment out the selection in visual mode
```

## [Coc-Prettier](https://github.com/neoclide/coc-prettier)
```
:Prettier      -   format current buffer
```