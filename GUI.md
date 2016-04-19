Neovim-qt includes a GUI for Neovim, just run **nvim-qt**, it expects to find the **nvim** command in your path.

## FAQ

### How to change the font

Add the following to your **ginit.vim**

    Guifont DejaVu Sans Mono:h13

### Commands/functions GuiFont, GuiForeground() don't exist

Likely means the neovim-gui-shim plugin is not being loaded, check your &runtimepath it should include a nvim-qt folder in there. If you are running a remote Neovim instance or a debug build that can't find it you either set the &runtimepath yourself or add the plugin manually to your init.vim e.g. with vim-plug

    Plug 'equalsraf/neovim-gui-shim'


### How do I connect to a running Neovim instance?

To connect to a running Neovim instance via TCP, or using a local socket (also works for named pipes in Windows)

    nvim-qt --server 127.0.0.1:7777
    nvim-qt --server /tmp/nvimhPPvuYo/0
