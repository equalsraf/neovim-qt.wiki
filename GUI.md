Neovim-qt includes a GUI for Neovim, just run **nvim-qt**, it expects to find the **nvim** command in your path.

## FAQ

### How to change the font

Add the following to your **ginit.vim**

    Guifont DejaVu Sans Mono:h13

### GuiFont/GuiForeground()/etc don't exist

Likely means the neovim-gui-shim plugin is not being loaded, check your &runtimepath it should include a nvim-qt folder in there. If you are running off an installed nvim-qt then this might be bug, please report it in the issue tracker - and include the value of &rtp and the location the nvim-qt installed files.

There are a couple things you can do to work around the issue

- set the environment variable `NVIM_QT_RUNTIME_PATH` to the location of the runtime folder (in UNIX this is usually /usr/share/nvim-qt/runtime)
- set &rtp to include the runtime folder

If you are running a remote Neovim instance in a different machine then its natural it can't find the runtime folder, you can add it as a regular plugin in init.vim (for example with vim-plug)

    Plug 'equalsraf/neovim-gui-shim'

### How do I connect to a running Neovim instance?

To connect to a running Neovim instance via TCP, or using a local socket (also works for named pipes in Windows)

    nvim-qt --server 127.0.0.1:7777
    nvim-qt --server /tmp/nvimhPPvuYo/0

### Calling `nvim-qt <filename>` does not open the file

Check `nvim-qt --help`, nvim-qt accepts command line arguments in the form `nvim-qt [options...] -- [neovim-args]`. Everything before `--` is treated as a nvim-qt option and everything after `--` is passed directly to Neovim. So if you want to open a file call `nvim-qt -- filename`.

NOTE: This does not work when using `--server` because all arguments after `--` are ignored.
