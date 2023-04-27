## 仕事用マシンのセットアップ手順
```
# Configuration/rolesgit: https://github.com/onigomex/dotfiles#rolesgit
% export GIT_USERNAME=foo
% export GIT_EMAIL=bar@baz.com

# Install dotfiles
% export DOTF_ROLES_FILE=`pwd`/roles.txt
% cat << EOF > $DOTF_ROLES_FILE
homebrew
zsh
asdf
aws-nuke
awscli
#awscli-setup
#brave
brewlet
cheat
csview
delta
direnv
docker
dog
#dropbox
efm-langserver
fd
ffmpeg
fzf
gh
ghq
git
github-actions
gnu-cmds
go
#google-chrome
google-japanese-ime
gron
#gyazo
hammerspoon
homebrew
imagemagick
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
vscode
wezterm
zoxide
EOF
% curl -fsSL https://raw.githubusercontent.com/onigomex/dotfiles/HEAD/install.sh | zsh
```


### List roles 
```
% pwd
/Users/USER/src/github.com/onigomex/dotfiles
% ls roles | tr ' ' '\r' 
```
