# yuntan-plugins

Claude Code plugin marketplace.

## Install

```
/plugin marketplace add yuntan/plugins
/plugin install neovim@yuntan-plugins
```

## Plugins

### neovim

Connect Claude Code sessions to a running Neovim instance via `--listen` sockets:
buffer sync, cursor/selection tracking, and edit-location jumping.

```sh
nvim --listen /tmp/nvim.sock
```

```
/neovim:nvim connect /tmp/nvim.sock   # connect this session
/neovim:nvim disconnect               # disconnect
/neovim:nvim                          # show connection state
```

Once connected, bundled hooks inject the active buffer into each turn and follow
Claude's edits in Neovim automatically. Requires `jq`.
