## Git & GitHub - Fiche de Référence

> **Objectif** : Comprendre les bases de Git, savoir créer un projet, versionner son code et le publier sur GitHub.

---

## 1. Initialiser un projet Git

```bash
git init

## 2. Ajouter des fichiers au suivi 

git add nom_du_fichier
# ou tout d'un coup :
git add .

## 3. Enregistrer les modifications (commit)
git commit -m "Message clair et précis"
 Conseil : utiliser un message qui explique ce qui a été fait (ex. "Ajout du fichier README.md")

## 4. Vérifier le statut des fichiers
git status

## 5. Associer un dépôt GitHub distant
git remote add origin https://github.com/ton-pseudo/nom-du-repo.git

## 6. Envoyer le code sur GitHub (push)
# Si c’est le premier push :
git push -u origin main
# Ensuite, il suffira de faire :
git push

## 7. Récupérer les dernières versions depuis GitHub (pull)
git pull

## 8. Cloner un dépôt existant
git clone https://github.com/utilisateur/nom-du-repo.git

## Créer un nouveau fichier README.md :
echo "# MonProjet" > README.md

##Voir l'historique des commits :
history


_Arthur manchon_
stage de seconde juin 2025
Projet personnel de documentation Git & GitHub
