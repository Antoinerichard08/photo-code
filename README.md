# Photo avec code

Une petite app pour prendre une photo, écrire un code dessus (en bas à gauche) et l'enregistrer.
La date et l'heure de la prise de vue s'ajoutent sous le code.
Le fichier porte le nom du code. Les photos restent sur le téléphone : rien n'est envoyé en ligne.

## Installer l'icône sur le téléphone

Adresse : **https://antoinerichard08.github.io/photo-code/**

- **Android** : ouvrir l'adresse dans Chrome, puis toucher « Installer » en haut de la page
  (ou menu ⋮ → « Ajouter à l'écran d'accueil »).
- **iPhone** : ouvrir l'adresse dans Safari, toucher Partager, puis « Sur l'écran d'accueil ».

Une fois installée, l'app s'ouvre en plein écran et fonctionne sans internet.

## Fichiers

- `index.html` : toute l'app (page, style et code)
- `manifest.webmanifest`, `icone-*.png` : le nom et l'icône sur le téléphone (`icone.svg` est l'original)
- `sw.js` : le fonctionnement hors ligne. À chaque nouvelle version, augmenter le numéro dans `CACHE`.

Aucune étape de construction : GitHub Pages sert directement la branche `main`.

Police : Atkinson Hyperlegible, licence dans `LICENSE-police.txt`.
