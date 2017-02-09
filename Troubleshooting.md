
## GUI logs

You can set the NVIM_QT_LOG environment variable to write a log file. Debug messages are only available in debug builds. This is more useful in Windows where log messages are not available in the console output, in UNIX systems these messages are already printed to stderr.

## Neovim fatal error "API methods mismatch: Cannot connect to this instance of Neovim, its version is likely too old, or the API has changed"

It means you are either running Neovim version which is not supported, because it is too old. Or the Neovim API had a breaking change.

## How to work with a dev build of nvim ?

You can point nvim-qt to a specific Neovim executable

```
nvim-qt --nvim ~/bin/nvim
```

or connect to a Neovim socket using `--server` e.g.

```
NVIM_LISTEN_ADDRESS=nvim-socket nvim --headless &
nvim-qt --server nvim-socket
```


