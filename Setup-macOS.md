## Apple ID > iCloud
- Apps on this Mac using iCloud:
    - iCloud Drive
        - Automator.app
        - Obsidian.app
        - System Preferences.app
    - Reminders
    - Notes
    - Safari
    - Find My Mac
- Optimize Mac Storage: OFF
    - => .icloud 拡張子ファイルを作成させないため



## インストール
1. [Setup](https://github.com/onigomex/dotfiles?tab=readme-ov-file#setup)
1. [Installation](https://github.com/onigomex/dotfiles?tab=readme-ov-file#installation)


### For WORK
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
- [Hammerspoon](https://github.com/onigomex/dotfiles/tree/main/roles/hammerspoon)
- [Google Japanese IME](https://github.com/onigomex/dotfiles/tree/main/roles/google-japanese-ime)
- [Google Chrome](https://github.com/onigomex/dotfiles/tree/main/roles/google-chrome)
- [Maccy](https://github.com/onigomex/dotfiles/tree/main/roles/maccy)
- [Terminal](https://github.com/onigomex/dotfiles/tree/main/roles/terminal)
- [Vim](https://github.com/onigomex/dotfiles/tree/main/roles/vim)
- [tmux](https://github.com/onigomex/dotfiles/tree/main/roles/tmux)
- [vscode](https://github.com/onigomex/dotfiles/tree/main/roles/vscode)
- [gh](https://github.com/onigomex/dotfiles/tree/main/roles/gh)
- [cheat](https://github.com/onigomex/dotfiles/tree/main/roles/cheat)


### dotfiles 更新環境
```
% ssh-add-keys
% ghq get git@github.com:onigomex/dotfiles.git
% repo
% pwd
/Users/USER_NAME/src/github.com/onigomex/dotfiles
% git fetch; git branch -a
% git checkout images
% git checkout main
```
