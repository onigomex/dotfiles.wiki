## Neovim Plugins
- colorscheme
    - [x] nordtheme/vim
- filer
    - [x] lambdalisue/fern.vim
    - [x] lambdalisue/vim-fern-hijack
- fzf
    - [x] ibhagwan/fzf-lua
    - [x] nvim-tree/nvim-web-devicons
- session
    - [x] rmagatti/auto-session
- terminal
    - [x] akinsho/toggleterm.nvim
- ui
    - [x] simeji/winresizer
    - [x] smoka7/hop.nvim
    - [x] kylechui/nvim-surround
    - [x] windwp/nvim-autopairs
    - [x] lewis6991/gitsigns.nvim
    - [x] nvim-lualine/lualine.nvim
    - [x] nvim-tree/nvim-web-devicons
    - [x] folke/todo-comments.nvim
    - [x] nvim-lua/plenary.nvim
    - [x] echasnovski/mini.indentscope
    - [x] b0o/incline.nvim
- utils
    - [x] echasnovski/mini.splitjoin
    - [x] subnut/nvim-ghost.nvim 
- lsp
    - [x] neovim/nvim-lspconfig
    - [x] williamboman/mason.nvim
    - [x] williamboman/mason-lspconfig.nvim
    - [x] hrsh7th/cmp-nvim-lsp
    - [x] nvimtools/none-ls.nvim
    - [x] ray-x/lsp_signature.nvim
    - [x] RRethy/vim-illuminate
    - [x] hrsh7th/nvim-cmp
    - [x] hrsh7th/cmp-path
    - [x] hrsh7th/vim-vsnip
    - [x] hrsh7th/cmp-vsnip
    - [x] rafamadriz/friendly-snippets
    - [x] windwp/nvim-autopairs
    - [x] folke/trouble.nvim


### [nordtheme/vim](https://github.com/nordtheme/vim)
- カラースキーマ

### [lambdalisue/fern.vim](https://github.com/lambdalisue/vim-fern)
- ファイラー

### [lambdalisue/vim-fern-hijack](https://github.com/lambdalisue/vim-fern-hijack)
- `vim .`、`e .` コマンド時に fern を開いてくれる（netrw ではなく）。

### [ibhagwan/fzf-lua](https://github.com/ibhagwan/fzf-lua)
- Improved fzf.vim written in lua
- これがあれば、telescope.nvim はいらん

### [nvim-tree/nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)
- ステータスラインやファイルツリー上でロゴを表示するためのプラグイン

### [rmagatti/auto-session](https://github.com/rmagatti/auto-session)
- セッションを保存して次に開いた時に復元する

### [simeji/winresizer](https://github.com/simeji/winresizer)
- 画面リサイズを hjkl キーで行える。

### [neovim/nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) 
- 各 LSP の設定をいい感じにしてくれたり、使いやすくしてくれるプラグイン。builtin LSP 生だと全部自前で設定する必要があるため。
  - vim.lsp API 呼出のラッピング
  - utility command の提供 (e.g. LspInfo, LspStart, LspLog)
  - サーバーの種類ごとのデフォルト設定の提供（上書き可）

### [williamboman/mason.nvim](https://github.com/williamboman/mason.nvim)
- LS, debugger, formatter, linter 等のインストーラー、PATH も通してくれる（手動でインストールするのは大変なので）。

### [williamboman/mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim)
- mason.nvim（インストール） と nvim-lspconfig（設定）の橋渡し役で、インストールした LS の設定を自動セットアップする。

### [nvimtools/none-ls.nvim](https://github.com/nvimtools/none-ls.nvim)
- LSP の規格に合わない Linter, Formatter を LSP like に動かせるツール。様々な Linter/Formatter 用に予め設定が用意されている。
- アーカイブされた null-ls.nvim の代替手段で、nvim コミュニティにより作られた。

### [nvim-lua/plenary.nvim](https://github.com/nvim-lua/plenary.nvim)
- Neovim Lua の便利関数集（非同期処理を実装するための関数群など）
- nvimtools/none-ls.nvim, folke/todo-comments.nvim が依存しているためインストールする必要がある。

### [hrsh7th/nvim-cmp](https://github.com/hrsh7th/nvim-cmp)
- 補完エンジン本体。LSP だけだと補完は効かないのでこれを入れる。補完を動かすには別途各種補完ソースが必要になる。

### [hrsh7th/cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp)
- LSP が提案する補完候補をソースにする。lspconfig の capabilities をこれで上書きするとことで使えるようになる。

### [hrsh7th/cmp-path](https://github.com/hrsh7th/cmp-path)
- path を補完ソースにする。

### [hrsh7th/vim-vsnip](https://github.com/hrsh7th/vim-vsnip)
- スニペットエンジン本体。スニペットを動かすには別途スニペットソースが必要になる。

### [hrsh7th/cmp-vsnip](https://github.com/hrsh7th/cmp-vsnip)
- スニペットを nvim-cmp の補完ソースに設定することで補完が効くようになる（スニペットエンジン本体も別途必要）。

### [rafamadriz/friendly-snippets](https://github.com/rafamadriz/friendly-snippets)
- 便利なスニペットコレクション。vim-vsnip とともに使用する。

### [ray-x/lsp_signature.nvim](https://github.com/ray-x/lsp_signature.nvim)
- 挿入モード時に関数引数のヘルプを入力に合わせながら表示する。

### [RRethy/vim-illuminate](https://github.com/RRethy/vim-illuminate)
- 同じ変数をハイライトする。

### [akinsho/toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)
- ターミナルを自分好みに表示させる。
- tig をフロートウィンドウで表示させるために使用している。

### [smoka7/hop.nvim](https://github.com/smoka7/hop.nvim)
- easy-motion の nvim/lua 版。
- vimium の f 相当のことがやりたかったので入れている。
- 本家 [hadronized/hop.nvim](https://github.com/hadronized/hop.nvim) を引き継いだ fork 版。

### [kylechui/nvim-surround](https://github.com/kylechui/nvim-surround)
- 文字列を任意の char で囲みやすくする。

### [windwp/nvim-autopairs](https://github.com/windwp/nvim-autopairs)
- 括弧などを入力すると自動で閉じ括弧まで入力してくれる。
- lsp オートコンプリートの項目を選択し、enter 押下時に括弧を自動挿入させるためにも活用している（デフォルトでは自動挿入されないため）。

### [lewis6991/gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)
- git status をエディタのサイドバーに表示してくれる（追加・変更・削除を色別で）。

### [nvim-lualine/lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)
- ステータスラインをいじりやすくする。デフォルトで git branch, diagnostics 結果など表示してくれる。

### [nvim-tree/nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)
- アイコン表示。nvim-lualine が依存している。

### [folke/todo-comments.nvim](https://github.com/folke/todo-comments.nvim)
- TODO, HACK, BUG などをハイライトしてくれる。

### [echasnovski/mini.indentscope](https://github.com/echasnovski/mini.indentscope)
- インデントスコープ（括弧等の対応範囲）を表示してくれる。

### [b0o/incline.nvim](https://github.com/b0o/incline.nvim)
- laststatus=3 を設定し、ステータスラインを1つにまとめた場合に、各画面にファイル名を表示してくれる。

### [echasnovski/mini.splitjoin](https://github.com/echasnovski/mini.splitjoin)
- 括弧内の文字列を改行成形してくれる。逆もできる（1行にまとめる）。

### [folke/trouble.nvim](https://github.com/folke/trouble.nvim)
- diagnostics 診断結果や、TODO などをまとめて表示することができる。主に後者を一括で確認するために使用している。

### [subnut/nvim-ghost.nvim](https://github.com/subnut/nvim-ghost.nvim)
- ブラウザの textarea と手元の vim を同期させ、vim で文字入力することができる。



## LSP 補足
- Neovim では、builtin LSP でプラグインなしでも LSP は使える。
- しかし、LS のインストールや、それらの設定、クライアント側からの使い勝手の設定などを自前で整えるのは手間なのでプラグインを使用し楽をする。
- LSP でやりたいこと: エラー検出、定義ジャンプ・情報表示、補完、変数名リネーム



## Refs
- [Neovim の LSP を設定するための基本知識](https://zenn.dev/vim_jp/articles/40b2c348386f88)
- [Neovim の LSP 関係のプラグインの役割](https://zenn.dev/futsuuu/articles/3b74a8acec166e#null-ls.nvim)
- [[Neovim]Coc.nvim+init.vimからBuiltin LSP+init.luaに移行しました💪](https://zenn.dev/fukakusa_kadoma/articles/99e8f3ab855a56)
