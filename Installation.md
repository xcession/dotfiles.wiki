# Clone and install the dotfiles

1. Create alias to ensure that the git bare repository works without problem.

```sh
$ echo 'alias dotfiles="/usr/bin/git --git-dir=$HOME/.dotfiles.git --work-tree=$HOME"' >> $HOME/.zshrc
```

2. Reload the shell settings to use that alias.

```sh
$ source ~/.zshrc
```

3. Add `.dotfiles.git` directory to `.gitignore` to prevent recursion issues.

```sh
$ echo ".dotfiles.git" >> .gitignore
```

4. Clone the repo.

```sh
$ git clone --bare https://github.com/xcession/dotfiles.git $HOME/.dotfiles.git
```

5. Checkout the repo.

```sh
$ dotfiles checkout
```

  > If you already have configuration files with identical names, checkout will fail. Backup and remove those fils. Skip backup if you don't need them.

6. Prevent untracked files from showing up on `dotfiles status`.

```sh
$ dotfiles config --local status.showUntrackedFiles no
```

# Choosing dotfiles branch

For macOS dotfiles:
```
$ dotfiles checkout macos
```

For Linux dotfiles:
```
$ dotfiles checkout linux
```
