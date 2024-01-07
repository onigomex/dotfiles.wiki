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
    


## セットアップ
インストール後の個別セットアップ（TODO: roles/ROLE 内に組み込みたい）

- [macos](https://github.com/onigomex/dotfiles/tree/main/roles/macos)
- [Hammerspoon](https://github.com/onigomex/dotfiles/tree/main/roles/hammerspoon)
- [Google Japanese IME](https://github.com/onigomex/dotfiles/tree/main/roles/google-japanese-ime)
- [Google Chrome](https://github.com/onigomex/dotfiles/tree/main/roles/google-chrome)
- [Maccy](https://github.com/onigomex/dotfiles/tree/main/roles/maccy)
- [Terminal](https://github.com/onigomex/dotfiles/tree/main/roles/terminal)
- [Vim](https://github.com/onigomex/dotfiles/tree/main/roles/vim)
- [tmux](https://github.com/onigomex/dotfiles/tree/main/roles/tmux)
- [vscode](https://github.com/onigomex/dotfiles/tree/main/roles/vscode)



### Apple ID > iCloud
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


### cheat
- See: https://github.com/onigomex/dotfiles/blob/main/roles/cheat/README.md#installation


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


### gh
```
% gh auth login
? What account do you want to log into? GitHub.com
? What is your preferred protocol for Git operations? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Login with a web browser
```
