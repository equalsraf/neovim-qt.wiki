Neovim-qt includes a GUI for Neovim, just run **nvim-qt**, it expects to find the **nvim** command in your path.

## FAQ

### How to change the font

Add the following to your init.vim

    " Neovim-qt Guifont command
    command -nargs=? Guifont call rpcnotify(0, 'Gui', 'SetFont', "<args>") | let g:Guifont="<args>"
    " Set the font to DejaVu Sans Mono:h13
    Guifont DejaVu Sans Mono:h13

### How do I connect to a running Neovim instance?

To connect to a running Neovim instance via TCP, or using a local socket (also works for named pipes in Windows)

    nvim-qt --server 127.0.0.1:7777
    nvim-qt --server /tmp/nvimhPPvuYo/0
