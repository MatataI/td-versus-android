# TD Versus · application Android

Le jeu (`app/src/main/assets/index.html`) embarqué dans une application Android :
plein écran, paysage, écran toujours allumé, jouable hors ligne.
Le bouton Retour du téléphone fait comme Échap (annuler / menu).

## Obtenir l'APK (sans rien installer sur ton ordinateur)

1. Crée un dépôt sur GitHub (bouton **New repository**), par exemple `td-versus-android`. Laisse-le vide.
2. Sur la page du dépôt, clique **uploading an existing file**, puis glisse **tout le contenu** de ce dossier
   (y compris le dossier `.github`), et valide avec **Commit changes**.
3. Onglet **Actions** : le build « Construire l'APK » démarre tout seul (3 à 5 minutes).
4. Une fois vert, va dans **Releases** (colonne de droite de la page du dépôt) : le fichier
   `TD-Versus-N.apk` y est.

## Installer sur le Samsung

1. Ouvre la page **Releases** du dépôt depuis le téléphone et télécharge l'APK.
2. Ouvre le fichier : Android demande d'autoriser l'installation depuis Chrome (ou « Mes fichiers ») une première fois.
3. Lance **TD Versus** depuis l'écran d'accueil.

## Mettre à jour le jeu

Remplace `app/src/main/assets/index.html` par la nouvelle version (même nom), envoie-le sur GitHub :
un nouveau build et une nouvelle release se font tout seuls. Installe le nouvel APK par-dessus l'ancien.
