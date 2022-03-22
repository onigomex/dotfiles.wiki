## 仕事用マシンのセットアップ手順
forwork ブランチを使用してインストールする。  
※ ジョブマシン用ロールリスト（後述）を用いてインストールしても、依存関係まで考慮されていなければインストールエラーとなるため。

```
export DOTF_BRANCH="forwork"
curl -fsSL https://raw.githubusercontent.com/onigiri10co/dotfiles/${DOTF_BRANCH}/install.sh | zsh
```


### ジョブマシン用ロールリスト
```
% export DOTF_ROLES_FILE=`pwd`/roles.txt
% vim $DOTF_ROLES_FILE
% cat $DOTF_ROLES_FILE
# dropbox
fzf
gh
ghq
git
gnu-cmds
go
google-chrome
google-japanese-ime
hammerspoon
homebrew
maccy
macos-dock
macos-keyboard
macos-spotlight
macos-terminal
macvim
memo
node
ripgrep
ssh
tig
tmux
vim
zsh
```
