## インストール
- Terminal を起動する。
- Safari を起動して、[github.com/onigiri10co/dotfiles](https://github.com/onigiri10co/dotfiles) にアクセスする。
- README の以下を実施する。
  - Installation の URL をコピーして、Terminal で実行する。
  - ※初回は、Xcode のインストールで処理が終了するので、その後、以下を実行後にもう一度実行する。 
  - NOTE:sudo password を実施する。
  - NOTE:for Applec Silicon Mac を実施する。
  - ※インストールするロールを指定する場合は、"Only specified ROLES" の手順を実行する。
      - refs. [ジョブマシン用ロールリスト](https://github.com/onigiri10co/dotfiles/wiki/%E3%82%B8%E3%83%A7%E3%83%96%E3%83%9E%E3%82%B7%E3%83%B3%E7%94%A8%E3%83%AD%E3%83%BC%E3%83%AB%E3%83%AA%E3%82%B9%E3%83%88)



## セットアップ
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
- アイコンのコンテキストメニュー > セキュリティ > 1Password を自動的にロックする。のチェックを外す。


### DuckDuckGo
- 外観: White
- フォントサイズ: 小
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


### MacVim
- スクロールバーを非表示にする: `:set guioptions=`


### Desktop Icons
- Desktop コンテキストメニュー > Show View Options
- Sort By: Name
- Icon size: 20 x 20
- Grid spacing: max
- Text size: 10
- Label position: Right


### Screen Shot
```
% _screenshotdir='~/Desktop/_ScreenShot/'
% mkdir -p $_screenshotdir
% defaults write com.apple.screencapture location $_screenshotdir
% defaults write com.apple.screencapture name ""
% killall SystemUIServer
```


### ログイン: Apple ID 
- iCloud > Apps on this Mac using iCloud:
    - Reminders
    - Notes
    - Safari
    - Find My Mac


### Zoom
- Accessibility > Zoom
    - Use scroll gesture with modifier keys to zoom: ^Control



## セットアップ: dotfiles 更新環境
```
% ssh-add-keys
% ghq git@github.com:onigiri10co/dotfiles.git
% repo
% pwd      
/Users/USER_NAME/src/github.com/onigiri10co/dotfiles
% git fetch; git branch -a
% git checkout images
% git checkout todo
% git checkout main
```
