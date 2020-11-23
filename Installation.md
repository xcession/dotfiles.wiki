# Clone and install the dotfiles

```
$ echo 'alias dotfiles="/usr/bin/git --git-dir=$HOME/.dotfiles.git --work-tree=$HOME"' >> $HOME/.zshrc
$ source ~/.zshrc
$ echo ".dotfiles.git" >> .gitignore
$ git clone --bare https://github.com/xcession/dotfiles.git $HOME/.dotfiles.git
$ dotfiles checkout
$ dotfiles config --local status.showUntrackedFiles no
```

1. Create alias to ensure that the git bare repository works without problem.
2. Reload the shell settings to use that alias.
3. Add `.dotfiles.git` directory to `.gitignore` to prevent recursion issues.
4. Clone the repo.
5. Checkout the repo.
  > If you already have configuration files with identical names, checkout will fail. Backup and remove those fils. Skip backup if you don't need them.
6. Prevent untracked files from showing up on `dotfiles status`.

# Choosing dotfiles branch

For macOS dotfiles:
```
$ dotfiles checkout macos
```

For Linux dotfiles:
```
$ dotfiles checkout linux
```
