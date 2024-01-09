## インストール
1. [Setup](https://github.com/onigomex/dotfiles?tab=readme-ov-file#setup)
1. [Installation](https://github.com/onigomex/dotfiles?tab=readme-ov-file#installation)


### for WORK
1. [Setup](https://github.com/onigomex/dotfiles?tab=readme-ov-file#setup)
1. [Configuration](https://github.com/onigomex/dotfiles?tab=readme-ov-file#configuration)
    ```
    # roles/git
    % export GIT_USERNAME=foo
    % export GIT_EMAIL=bar@baz.com
    ```
1. [Installation](https://github.com/onigomex/dotfiles?tab=readme-ov-file#installation)
    ```
    % export DOTF_ROLES_FILE=roles.work.lst
    % curl -fsSL https://raw.githubusercontent.com/onigomex/dotfiles/HEAD/install.sh | zsh
    ```



## インストール後設定
- [macos](https://github.com/onigomex/dotfiles/tree/main/roles/macos)
    - TODO: あとでロールに Function key をいきなり効かす設定 ON
- [Hammerspoon](https://github.com/onigomex/dotfiles/tree/main/roles/hammerspoon)
- [Google Japanese IME](https://github.com/onigomex/dotfiles/tree/main/roles/google-japanese-ime)
- [Google Chrome](https://github.com/onigomex/dotfiles/tree/main/roles/google-chrome)
    - TODO: あとでロールに　1pass: Extensitons アイコン右クリック > 設定 > セキュリティ > 1Passwordを自動的にロックする = OFF
    - TODO: あとでロールに　1pass: Accounts & vaults（各環境に応じて適切に設定する）
- [Maccy](https://github.com/onigomex/dotfiles/tree/main/roles/maccy)
    - TODO: あとでロールに fd -e HEIC | while read line; do echo $line; convert $line -quality 80 $line.jpg; done
    - wezterm:   audible_bell = "Disabled",
- [Terminal](https://github.com/onigomex/dotfiles/tree/main/roles/terminal)
- [Vim](https://github.com/onigomex/dotfiles/tree/main/roles/vim)
- [tmux](https://github.com/onigomex/dotfiles/tree/main/roles/tmux)
- [vscode](https://github.com/onigomex/dotfiles/tree/main/roles/vscode)
- [gh](https://github.com/onigomex/dotfiles/tree/main/roles/gh)
- [cheat](https://github.com/onigomex/dotfiles/tree/main/roles/cheat)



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
