Cette page rassemble quelques astuces, commandes et réglages pratiques pour [git](https://git-scm.com/).

# Réglages

```shell
# Permet à `git pull` d'effectuer des rebases (plutôt que des commits de merge)
git config --global pull.rebase true

# Stashe automatiquement les modifications en cours avant un rebase
git config --global rebase.autoStash true

# Organise automatiquement les commits préfixés par `fixup!` ou `squash!` lors d'un rebase interactif
git config --global rebase.autoStash true

# Suit automatiquement les fichiers renommés lors d'un `git log` ou `git blame`
git config --global log.follow true
```

# Raccourcis

Raccourcis shell, à placer dans le fichier de configuration du shell (`.profile`, `.bash_profile`, `.zsh_profile`…) :
```shell
# Dans ~/.bash_profile

# Utilise `nano` pour éditer les messages de commit (plutôt que `vi`)
export GIT_EDITOR=nano

# Permet de remplacer `git <command>` par `g <command>`
alias g=git
```

Raccourcis git, à placer dans le fichier de configuration de git (`~/.gitconfig) :

```shell
# Dans ~/.gitconfig

[alias]
    # Permet d'utiliser des alias pour les commandes usuelles : `git s`, `git ch`
    s = status
    ch = checkout

    # `git graph` pour afficher une vue lisible de l'historique des commits
    graph = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
```