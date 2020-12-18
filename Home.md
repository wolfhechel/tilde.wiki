# Fresh setup
Inspired by [this](https://news.ycombinator.com/item?id=11070797) post.
```
git clone --bare git@github.com:wolfhechel/tilde.git $HOME/.tilde
git --git-dir=$HOME/.tilde/ --work-tree=$HOME checkout -f
source $HOME/.zshrc
tilde config --local status.showUntrackedFiles no
tilde branch -u origin/master
```