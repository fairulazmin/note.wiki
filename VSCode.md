Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> and select **Preferences: Open Settings (JSON)**

Add code below
```
{
  "workbench.colorTheme": "Ayu Mirage",
  "liveServer.settings.donotShowInfoMsg": true,
  "editor.fontFamily": "Monaco, Consolas, 'Courier New', monospace",
  "emmet.includeLanguages": { "javascript": "html" },
  "vim.easymotion": true,
  "vim.surround": true,
  "vim.incsearch": true,
  "vim.sneak": true,
  "vim.useSystemClipboard": true,
  "vim.useCtrlKeys": true,
  "vim.hlsearch": true,
  "vim.insertModeKeyBindings": [
    {
      "before": ["k", "j"],
      "after": ["<Esc>"]
    }
  ],
  "vim.visualModeKeyBindings": [
    {
      "before": ["k", "j"],
      "after": ["<Esc>"]
    }
  ],
  "vim.normalModeKeyBindings": [
    {
      "before": ["<tab>"],
      "commands": ["workbench.action.nextEditor"]
    },
    {
      "before": ["<S-tab>"],
      "commands": ["workbench.action.previousEditor"]
    }
  ],
  "vim.normalModeKeyBindingsNonRecursive": [
    {
      "before": ["<leader>", "d"],
      "after": ["d", "d"]
    },
    {
      "before": ["<C-n>"],
      "commands": [":nohl"]
    },
    {
      "before": ["<leader>", "w"],
      "commands": ["workbench.action.splitEditor"]
    },
    {
      "before": ["<leader>", "e"],
      "commands": ["workbench.view.explorer"]
    },
    {
      "before": ["<leader>", "e", "e"],
      "commands": ["workbench.action.toggleSidebarVisibility"]
    }
  ],
  "vim.leader": "<space>",
  "vim.handleKeys": {
    "<C-a>": false,
    "<C-f>": false
  },
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

## VSCode Extensions
[Ayu](https://marketplace.visualstudio.com/items?itemName=teabyii.ayu)

[Remote - WSL](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl)

[VSCodeVim](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim)

[LiveServer](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

[Prettier - Code Formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

[PrintCode](https://marketplace.visualstudio.com/items?itemName=nobuhito.printcode)