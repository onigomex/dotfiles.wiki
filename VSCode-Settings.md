## settings
1. Open command palette(Cmd + Shift + P)
1. settings

<details>
<summary>.vscode/settings.json</summary>

```
/**
# TODO
- URL コードジャンプ（vim と同じキーで）
*/
{
    // カラースキーマ: Nord
    "workbench.colorTheme": "Nord",
    // プレビューモードで開かない
    "workbench.editor.enablePreview": false,
    
    // minimap(右上に表示されるテキスト全体の縮小表示画面): OFF
    "editor.minimap.enabled": false,
    // 半角スペースを可視化する
    "editor.renderWhitespace": "all",

    // Vim
    // クリップボード共有: ON
    "vim.useSystemClipboard": true,
    // 検索結果をハイライトする
    "vim.hlsearch": true,
    // Leader 設定
    "vim.leader": "<space>",
    // EasyMotion: ON (Leader x 2 + jkhl, w, s(検索したい文字列) で実行) ※ keybindings.json で leader とかぶるキーを設定していると効かなくなるので注意
    "vim.easymotion": true,
    // vim Ctrl + Key 操作が有効
    "vim.useCtrlKeys": true,

    // LeetCode
    "leetcode.workspaceFolder": "/Users/h20220530/src/github.com/onigomex/sandbox/go/leetcode",
    "leetcode.defaultLanguage": "golang",
    "leetcode.hint.configWebviewMarkdown": false,
    "leetcode.showDescription": "Both",
    "leetcode.hint.commandShortcut": false,

    "diffEditor.ignoreTrimWhitespace": false,
    "go.toolsManagement.autoUpdate": true,

    // 拡張子ごとの設定
    "[csv]": {
        // 行の折り返し表示
        "editor.wordWrap": "off"
    },
    "[python]": {
        "editor.formatOnType": true
    },
}
```

</details>



## keybinding
1. Open command palette(Cmd + Shift + P)
1. keyboard

<details>
<summary>.vscode/keybinding.json</summary>

```
/**
# NOTE
- settging.json に定義している vim.leader とかぶるキーを設定すると vim.leader が効かなくなるので注意。

# KEYBIND（※デフォルト設定は大文字で記載）
- サイドバーを閉じる: CMD+B
- 次のエディターを開く: ctrl+w n, CMD+OPTION+→
- 前のエディタを開く: ctrl+w p, CMD+OPTION+←
- エディタ（エクスプローラー以外） -> エクスプローラー: cmd+e, CMD+SHIFT+E
- エクスプローラー -> 直近のエディタ: cmd+e, CMD+SHIFT+E
- エディタ（ターミナル以外） -> ターミナル: cmd+t, ctrl+b o,
- ターミナル -> エディタ（最後にフォーカスしたエディタ）: cmd+t
- 任意のウィンドウ -> findInFiles: cmd+f, CMD+SHIFT+F
- findInFiles -> エディタ（最後にフォーカスしたエディタ）: cmd+f
- カレントエディタ -> 左のエディタ: ctrl+w h
- カレントエディタ -> 右のエディタ: ctrl+w l
- カレントエディタ -> 下のエディタ: ctrl+w j
- カレントエディタ -> 上のエディタ: ctrl+w k
- リポジトリ単位の切り替え（repo => `code -r .` で開いたリポジトリ）: cmd+r
- シンボルで検索する: cmd+o
*/
[
    // エディタ（エクスプローラー以外） -> エクスプローラー（cmd+shift+e）
    {
        "key": "cmd+e",
        "command": "workbench.view.explorer",
        "when": "!explorerViewletFocus && vim.mode == 'Normal'"
    },
    // エクスプローラー -> 直近のエディタ（cmd+shift+e）
    {
        "key": "cmd+e",
        "command": "workbench.action.focusActiveEditorGroup",
        "when": "explorerViewletFocus"
    },
    // エディタ（ターミナル以外） -> ターミナル
    {
        "key": "cmd+t",
        "command": "workbench.action.terminal.toggleTerminal",
        "when": "!terminalFocus && vim.mode == 'Normal'"
    },
    // エディタ（ターミナル以外） -> ターミナル（tmux キーバインド）
    {
        "key": "ctrl+b o",
        "command": "workbench.action.terminal.toggleTerminal",
        "when": "!terminalFocus && vim.mode == 'Normal'"
    },
    // ターミナル -> エディタ（最後にフォーカスしたエディタ）
    {
        "key": "cmd+t",
        "command": "workbench.action.focusActiveEditorGroup",
        "when": "terminalFocus"
    },
    // 任意のウィンドウ -> findInFiles（cmd+shift+f）
    {
        "key": "cmd+f",
        "command": "workbench.action.findInFiles",
        "when": "vim.mode == 'Normal'"
    },
    // findInFiles -> エディタ（最後にフォーカスしたエディタ）
    {
        "key": "cmd+f",
        "command": "workbench.action.focusActiveEditorGroup",
        "when": "searchInputBoxFocus"
    },
    // カレントエディタ -> 左のエディタ
    {
        "key": "ctrl+w h",
        "command": "workbench.action.navigateLeft",
        "when": "!editorReadonly && !compareEditorActive && !inZenMode && !remoteExplorerEnabled && vim.mode == 'Normal'"
    },
    // カレントエディタ -> 右のエディタ
    {
        "key": "ctrl+w l",
        "command": "workbench.action.navigateRight",
        "when": "!editorReadonly && !compareEditorActive && !inZenMode && !remoteExplorerEnabled && vim.mode == 'Normal'"
    },
    // カレントエディタ -> 下のエディタ
    {
        "key": "ctrl+w j",
        "command": "workbench.action.navigateDown",
        "when": "!editorReadonly && !compareEditorActive && !inZenMode && !remoteExplorerEnabled && vim.mode == 'Normal'"
    },
    // カレントエディタ -> 上のエディタ
    {
        "key": "ctrl+w k",
        "command": "workbench.action.navigateUp",
        "when": "!editorReadonly && !compareEditorActive && !inZenMode && !remoteExplorerEnabled && vim.mode == 'Normal'"
    },
    // 次のエディタを開く（cmd+option+→）
    {
        "key": "ctrl+w n",
        "command": "workbench.action.nextEditor",
        "when": "!editorReadonly && !compareEditorActive && !inZenMode && !remoteExplorerEnabled && vim.mode == 'Normal'"
    },
    // 前のエディタを開く（cmd+option+←）
    {
        "key": "ctrl+w p",
        "command": "workbench.action.previousEditor",
        "when": "!editorReadonly && !compareEditorActive && !inZenMode && !remoteExplorerEnabled && vim.mode == 'Normal'"
    },
    // リポジトリ単位の切り替え（repo -> code -r . で開いたリポジトリ）
    {
        "key": "cmd+r",
        "command": "workbench.action.openRecent"
    },
    {
        "key": "ctrl+r",
        "command": "-workbench.action.openRecent"
    },
    // シンボルで検索する
    {
        "key": "cmd+o",
        "command": "workbench.action.gotoSymbol"
    }
]
```

</details>



## extensions
1. Extensions メニュー
1. 歯車 > Copy Extension ID

<details>
<summary>.vscode/extensions.json</summary>

```
echo '{\n  "recommendations": [';
code --list-extensions | while read line; do echo '    '\"$line\",; done;
echo '  ]\n}';
{
  "recommendations": [
    "AntonReshetov.masscode-assistant",
    "arcticicestudio.nord-visual-studio-code",
    "EasyCodeAI.chatgpt-gpt4-gpt3-vscode",
    "genieai.chatgpt-vscode",
    "GitHub.codespaces",
    "GitHub.copilot",
    "github.vscode-github-actions",
    "GitHub.vscode-pull-request-github",
    "golang.go",
    "LeetCode.vscode-leetcode",
    "ms-python.isort",
    "ms-python.python",
    "ms-python.vscode-pylance",
    "ms-toolsai.jupyter",
    "ms-toolsai.jupyter-keymap",
    "ms-toolsai.jupyter-renderers",
    "ms-toolsai.vscode-jupyter-cell-tags",
    "ms-toolsai.vscode-jupyter-slideshow",
    "ms-vscode-remote.remote-containers",
    "asvetliakov.vscode-neovim",
  ]
}
```

- CLI Install: `code --install-extension ms-vscode-remote.remote-containers`

</details>



## References
- [割と突き詰めてやったvim→vscode移行 - Qiita](https://qiita.com/y-mattun/items/45776b7e1942edb2f727)
- [VSCodeでNERDTreeの操作を再現 - Qiita](https://qiita.com/Kyou13/items/d3dffecbba5b89e8b771)
- [VimmerのVimmerによるVimmerのためのVSCode環境構築(Part1) – Freaky Engineer Notes](https://fe-notes.work/posts/20200708_vsvim01/)
- [VSCodeでいい感じにVimを使うための設定 (Windows) │ wonwon eater](https://wonwon-eater.com/vscode-vim/)
- [VSCode VimからVSCode Neovimに移行した](https://zenn.dev/yubrot/articles/1bf4b8d79d7cae)
