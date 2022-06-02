## 仕事用マシンのセットアップ手順
```
% export DOTF_ROLES_FILE=`pwd`/roles.txt
% cat << EOF > $DOTF_ROLES_FILE
homebrew
zsh
asdf
aws-nuke
awscli
#awscli-setup
cheat
csview
direnv
docker
#dropbox
efm-langserver
ffmpeg
fzf
gh
ghq
git
gnu-cmds
go
google-chrome
google-japanese-ime
#gyazo
hammerspoon
homebrew
jq
kubernetes
licecap
maccy
macos-dock
macos-keyboard
macos-spotlight
macos-terminal
#macvim
memo
#memo-setup
node
obsidian
pipx
poetry
pyenv
python
rancher-desktop
ripgrep
ruby
ssh
#ssh-setup
terraform
tig
tmux
tree
vim
wezterm
EOF
% curl -fsSL https://raw.githubusercontent.com/onigomex/dotfiles/HEAD/install.sh | zsh
```


### List roles 
```
% pwd
/Users/USER/src/github.com/onigomex/dotfiles
% ls roles | tr ' ' '\r' 
```
