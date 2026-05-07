## インストール
1. [Setup](https://github.com/onigomex/dotfiles?tab=readme-ov-file#setup)
1. [Installation](https://github.com/onigomex/dotfiles?tab=readme-ov-file#installation)
    ```
    curl -s \
      https://raw.githubusercontent.com/onigomex/dotfiles/refs/heads/main/roles.lst \
      https://raw.githubusercontent.com/onigomex/dotfiles/refs/heads/main/roles.dev.lst \
      https://raw.githubusercontent.com/onigomex/dotfiles/refs/heads/main/roles.etc.lst \
      --output - > roles.lst
    
    export DOTF_ROLES_FILE=`pwd`/roles.lst
    curl -fsSL https://raw.githubusercontent.com/onigomex/dotfiles/HEAD/install | zsh
    ```

## インストール後設定
- [macos](https://github.com/onigomex/dotfiles/tree/main/roles/macos): OS 設定
- ディスプレイ: スペースを拡大、配置
- [Hammerspoon](https://github.com/onigomex/dotfiles/tree/main/roles/hammerspoon): 起動して自動起動設定、自動電源OFFを無効化
- [Google Japanese IME](https://github.com/onigomex/dotfiles/tree/main/roles/google-japanese-ime): Google 日本語入力を使用するよう設定
- [Google Chrome](https://github.com/onigomex/dotfiles/tree/main/roles/google-chrome): メインブラウザ設定、1Password 使用設定
- [Maccy](https://github.com/onigomex/dotfiles/tree/main/roles/maccy): 起動して自動起動設定、基本設定
- [Neovim](https://github.com/onigomex/dotfiles/tree/main/roles/nvim): 起動して `:Lazy` で、プラグインをインストール
- [tmux](https://github.com/onigomex/dotfiles/tree/main/roles/tmux): 起動して `Ctrl+b, I` で、プラグインをインストール
- [vscode](https://github.com/onigomex/dotfiles/tree/main/roles/vscode): GitHub アカウントでログイン
- [git](https://github.com/onigomex/dotfiles/tree/main/roles/git): git {user.name,email} を設定
    ```
    git config --global user.name "onigomex"
    git config --global user.email "onigomex+github@gmail.com"
    ```
- [ssh](https://github.com/onigomex/dotfiles/tree/main/roles/ssh): 秘密鍵を 1Password からダウンロードして所定の場所に配置する
- [gh](https://github.com/onigomex/dotfiles/tree/main/roles/gh): GitHub アカウントでログイン
- [cheat](https://github.com/onigomex/dotfiles/tree/main/roles/cheat): 基本設定


## iCloud
- Optimize Mac Storage: OFF
    - .icloud 拡張子ファイルを作成させないため

### Apps Using iCloud:
- iCloud Drive: On
  - Sync this Mac: On
  - Desktop & Documents Folders: Off
- Notes: On
- Find My Mac: On
- Reminders: On
- Safari: On
