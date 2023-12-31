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
インストール後の個別セットアップ（ゆくゆくは roles/ROLE 内に組み込みたい）


### Keyboard
- System Preferences > Keyboard > Keyboard
  - Touch Bar shows: F1, F2, etc. Keys
  - Modifier Keys > Caps Lock Key: Control


### Spotlight
- System Preferences > Spotlight > Search Results
  - Applications
  - Calculator
  - Folders
  - System Preferences


### Hammerspoon
- Security & Privacy > Accessibility から許可する。
- Preferences から、以下をチェックして設定を保存する。
  - Launch Hammerspoon at login
  - Check for updates
  - Show menu icon
  - Enable Accessibility


### Google Japanese IME
- System Preferences > Keyboard... > Input Sources を選択し、以下を追加
  - Alphanumeric（Google）
  - Hiragana（Google）
  - Japanese - Romaji（ことえり）
    - Input modes > Romaji にチェックする。
    - そうすると、ABC が消せるので、その後にことえりも削除すると、Google 日本語入力のみにできる。


### Google Chrome
- 起動する。
- Set Google Chrome as your default browser のみチェックして、Start Google Chrome
- Google アカウントでログインする。
- 設定を同期する。


### 1Password
- 1Password にログインする。
- アイコンのコンテキストメニュー > セキュリティ > 1Password を自動的にロックする: OFF


### DuckDuckGo
- 外観: Black
- フォントサイズ: 中
- セーフサーチ: 標準
- 自動読み込み: ON


### Maccy
- Preferences から以下を設定する。
  - Hotkey: command + shift + V
  - Launch at login
  - Check for updates automatically
  - Paste automatically
  - Paste without formatting
- Security & Privacy > Accessibility から許可する。


### Dropbox
- Security & Privacy > Accessibility から許可する。
- ログインする。
- ウィザードでは、以下を選択する。
  - Make files local
  - Want to keep your Mac backed up? => Not now => Continue to Dropbox


### Dock & Menu Bar
- System Preferences > Dock & Menu Bar
- Dock
  - Size: 25%
  - Magnification: OFF, 100%(= max)
- Position on screen: Left
- Etc
  - Minimize window using: Genie effect
  - Double-click a window's title bar to "zoom"
  - Animate opening applications
  - Automatically hide and show the Dock
  - Show indicators for open applications
- Dock のアプリケーションを全て削除しゴミ箱だけにする。
  - ※以後は、起動中のアプリだけが Dock に表示される。


### Finder
- View 
  - as List
  - Show Path Bar
  - Show Preview
- 隠しファイル・フォルダを表示
  - `% defaults write com.apple.finder AppleShowAllFiles TRUE; killall Finder`


### Terminal
- Profile を Nord に変更する。
  - `% open ~/.config/colorscheme/Nord.terminal` OR Download Nord Terminal App Profile: https://github.com/arcticicestudio/nord-terminal-app
  - インポートして、Default に設定する。
- Profiles > Shell:
  - When the shell exits: Close the window
- Profiles > Advanced:
  - Bell: 全てのチェックを外す


### Vim
- プラグインインストール: % vim +PlugInstall


### tmux
- プラグインインストール: `%open tmux.conf` =>  `<prefix> + I`


### VSCode
※ 設定自体はここで管理: [VSCode Settings](https://github.com/onigomex/dotfiles/wiki/VSCode-Settings)

1. アカウント > Turn on Settings Sync...
1. すべて選択した上で、Sign in & Turn on > Sign in with GitHub
1. Authorize Visual-Studio-Code で連携する（初回のみ）
1. しばらくすると、Settings Sync is turned on と表示され、リモート/GitHub に保存していた設定がローカルに同期される。


### Desktop Icons
- Desktop コンテキストメニュー > Show View Options
- Sort By: Name
- Icon size: 20 x 20
- Grid spacing: max
- Text size: 10
- Label position: Right


### Screen Shot
```
% _screenshotdir="$HOME/Desktop/_ScreenShot"
% mkdir -p $_screenshotdir
% defaults write com.apple.screencapture location $_screenshotdir
% defaults write com.apple.screencapture name ""
% killall SystemUIServer
```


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


### Zoom
- Accessibility > Zoom
    - Use scroll gesture with modifier keys to zoom: ^Control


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
