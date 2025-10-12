# Git Quick Teamwork Guide

## Branches
**`git checkout -b feature/<branch-name>`**  
→ Crée et bascule sur une nouvelle branche de fonctionnalité.

**`git checkout <branch-name>`**  
→ Change de branche existante.

## Synchronisation
**`git pull origin <branch-name>`**  
→ Récupère et fusionne les dernières modifications de la branche distante.

**`git fetch --all`**  
→ Met à jour les références locales de toutes les branches distantes.

**`git merge origin/main`**  
→ Fusionne les changements récents de `main` dans ta branche actuelle.

## Ajouter et Commiter
**`git add -p`**  
→ Permet d’ajouter les changements *hunk par hunk* après les avoir revus (recommandé pour éviter les erreurs).

**⚠️ `git add .`**  
→ Ajoute **tous** les fichiers modifiés et nouveaux – dangereux, car cela peut inclure des fichiers non voulus (logs, configs, etc.).

**`git commit -m "message"`**  
→ Sauvegarde les changements ajoutés localement avec un message descriptif.

## Push & Merge
**`git push -u origin feature/<branch-name>`**  
→ Pousse ta nouvelle branche vers le dépôt distant.

**(GitHub UI)**  
→ Ouvre une *Pull Request (PR)* depuis ta branche vers `main` pour revue et fusion.

## Nettoyage
**`git branch -d feature/<branch-name>`**  
→ Supprime la branche locale après fusion.

**`git pull origin main`**  
→ Mets à jour ta branche `main` locale après les merges.

## Tips
- Utilise `git status` souvent pour vérifier l’état de ton dépôt.  
- Préfère `git add -p` pour des commits propres et précis.  
- Synchronise régulièrement avec `main` pour éviter les conflits.
