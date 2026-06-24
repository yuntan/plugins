---
description: Control Neovim integration for this Claude Code session — connect/disconnect, plus diagnostic and display helpers over the --listen socket.
argument-hint: connect <socket> | disconnect
allowed-tools: Bash
---

引数 `$ARGUMENTS` の最初のトークンをサブコマンドとして動作を分岐する（`connect` / `disconnect`）。
サブコマンドが無い場合は、現在の接続状態（状態ファイルの有無）を確認して報告する。

## 接続状態の管理

接続先ソケットは **セッション単位** の状態ファイルに保存される。

```
~/.claude/nvim-sockets/$CLAUDE_CODE_SESSION_ID
```

- このコマンドが自身の `$CLAUDE_CODE_SESSION_ID` でファイルを作成・削除する。
- ターンごとのバッファ同期（UserPromptSubmit）と編集後のファイル表示更新（PostToolUse on Write|Edit）は
  プラグイン同梱のフック（`hooks/hooks.json`）が自動で行う。状態ファイルが無ければフックは no-op になる。
- これにより、複数の neovim を別々の Claude Code セッションに接続しても衝突しない。

### connect <socket>

ユーザーが `nvim --listen <socket>` で起動したソケットに、このセッションを接続する。

1. 到達確認:

   ```sh
   nvim --server <socket> --remote-expr "1" >/dev/null 2>&1 && echo OK || echo NG
   ```

2. OK の場合のみ、このセッションの状態ファイルに保存する。

   ```sh
   mkdir -p ~/.claude/nvim-sockets
   printf '%s' "<socket>" > ~/.claude/nvim-sockets/$CLAUDE_CODE_SESSION_ID
   ```

3. 接続できたことを Neovim 側にも知らせる。

   ```sh
   nvim --server <socket> --remote-send ':echo "Connected to Claude Code!"<CR>'
   ```

   NG の場合は接続せず、その旨をユーザーに伝える。

接続後は、状態ファイルが存在する間だけプラグイン同梱のフックが自動で動く:

- **UserPromptSubmit**（毎ターン）— アクティブバッファの情報をコンテキストに注入する。
  ファイルパス・カーソル行・モードを取得し、Visual モード選択中は選択範囲（`lines: 開始-終了 (selected)`）を渡す。
- **PostToolUse**（matcher `Write|Edit`）— Claude が編集したファイルを Neovim 側で開き、
  `:checktime` で外部変更を再読み込みし、編集箇所の行へジャンプ（`zz` で中央表示）する。

いずれのフックも、毎回ソケットへの到達確認を行い、応答が無ければ何もしない（自動的に no-op）。

### disconnect

このセッションの状態ファイルを削除する。以降フックは no-op になる（＝切断）。

```sh
rm -f ~/.claude/nvim-sockets/$CLAUDE_CODE_SESSION_ID
```

## 診断・表示連携（接続済みのとき）

ソケットはこのセッションの状態ファイルから取得する。

```sh
socket=$(cat ~/.claude/nvim-sockets/$CLAUDE_CODE_SESSION_ID)
```

### 診断情報の詳細取得

```sh
nvim --server "$socket" --remote-expr "luaeval('vim.inspect(vim.diagnostic.get(0))')"
```

### コードをユーザーに表示

`--remote` 以降の引数はすべてファイル名として解釈されるため、`file:line` や `+line` を混ぜず、
ファイルを開いてから行ジャンプする。

```sh
nvim --server "$socket" --remote $filepath
nvim --server "$socket" --remote-send ':$line<CR>'
```
