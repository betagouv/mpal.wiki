Cette page rassemble quelques astuces, commandes et réglages pratiques pour [git](https://git-scm.com/).

# Réglages

Réglages utiles, à taper dans un terminal :

```shell
# Permet à `git pull` d'effectuer des rebases (plutôt que des commits de merge)
git config --global pull.rebase true

# Stashe automatiquement les modifications en cours avant un rebase
git config --global rebase.autoStash true

# Organise automatiquement les commits préfixés par `fixup!` ou `squash!` lors d'un rebase interactif
git config --global rebase.autoSquash true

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

# Commandes

Quelques commandes utiles pour créer, mettre à jour et supprimer des features-branches.

Elles sont à placer dans le fichier de configuration de git (`~/.gitconfig`) :

```ini
# Dans ~/.gitconfig

[alias]
    # Tracker une branche remote :
    #
    # `git track [branche-cible]`
    #    Configure la branche courante pour tracker `upstream/<branche-cible>`.
    #    Il suffit ensuite de faire `git pull` pour rebaser la branche sur la branche-cible.
    #    - branche-cible : la branche à tracker. Optionnel, par défaut `staging`.
    track = "!f() { : git branch ; local b=${1-staging} ; git branch --set-upstream-to=upstream/$b ; }; f"
    
    # Commencer à travailler sur une nouvelle fonctionnalité :
    # 
    # `git feat <nouvelle-branche> [branche-cible]`
    #    Récupère les changements de `<branche-cible>`, et crée une nouvelle branche qui tracke `upstream/<branche-cible>`.
    #    - branche-cible : la branche à tracker. Optionnel, par défaut `staging`.
    feat = "!f() { local b=${2-staging} ; git checkout $b && git pull && git checkout -b \"$1\" && git track $b; }; f"
    
    # Publier ou mettre à jour la branche d’une Pull-Request :
    #
    # `git pfo`
    pfo = push --force origin

    # Nettoyer les branches mergées :
    #
    # `git cleanb`
    #    Supprime toutes les branches déjà mergées dans `staging` ou `master`.
    cleanb = "!git branch --merged | grep  -v '\\*\\|master\\|staging\\|dev' | xargs -n 1 -I % bash -c 'git push --delete origin % ; git branch -d %'"
```

## Utilisation des commandes

Cela permet d'avoir une séquence de travail de la forme :

**Proposer une PR**

- Créer et configurer une branche pour une nouvelle fonctionnalité : `git feat pf233-ma-story`
- Écrire du code
- Add + Committer les changements : `git commit -m "PF233 implémente ma story"`
- Publier la branche pour préparer la PR : `git pfo`
- Créer une PR (sur Github)

**Modifier une PR**

- Prendre en compte les commentaires et rajouter des commits : `git commit -m "fixup! PF233 implémente ma story"`
- Intégrer les changements dans les commits originaux : `git rebase -i`
- Rebaser la branche : `git pull`
- Publier la branche mise à jour : `git pfo`

**Après le merge de la PR**

- Mette à jour staging : `git checkout staging && git pull`
- Nettoyer les branches mergées : `git cleanb`

**N.B. : Conventions**

_Ces commandes se basent sur quelques conventions :_

- _la remote du projet forké s'appelle `origin`_
- _la remote du projet original s'appelle `upstream`_
- _la branche par défaut s'appelle `staging`_

_N'hésitez pas à modifier ces commandes localement pour les adapter à vos propres conventions :)_