# Réussites

Jeu de réussites (solitaires de cartes) installable sur Chromebook, sous forme d'application web (PWA). Il fonctionne sans connexion une fois installé.

**Version actuelle : 1.6.0**

## Jeux inclus

| Jeu | Principe |
|---|---|
| **Klondike** | Le solitaire classique. Colonnes en alternant rouge et noir, pioche de 1 ou 3 cartes. |
| **FreeCell** | Toutes les cartes sont visibles, 4 cases libres. Réflexion pure. |
| **Araignée** | Deux jeux, dix colonnes. Suites du Roi à l'As en 1, 2 ou 4 enseignes. |
| **Pyramide** | Retirer les paires qui font 13. Le Roi part seul. |
| **Golf** | Poser une carte d'un rang au-dessus ou en dessous. Partie rapide. |

Chaque jeu propose : indice, annulation (Ctrl + Z), règles intégrées et statistiques de victoires.

## Jouer

Toucher une carte puis sa destination, ou la faire glisser. Deux touchers envoient la carte automatiquement au meilleur endroit.

## Installer sur un Chromebook

1. Activer GitHub Pages : **Settings > Pages**, source « Deploy from a branch », branche `main`, dossier `/ (root)`.
2. Ouvrir dans Chrome l'adresse `https://vincenzodu.github.io/reussites-chromebook/`.
3. Cliquer sur le bouton **Installer** du jeu, ou sur l'icône d'installation à droite de la barre d'adresse.

L'application apparaît dans le lanceur et fonctionne hors connexion. Les statistiques restent enregistrées sur l'appareil.

## Fichiers

- `index.html` : le jeu complet (HTML, CSS et JavaScript dans un seul fichier)
- `sw.js` : service worker pour le fonctionnement hors connexion
- `manifest.webmanifest` : description de l'application installable
- `icons/` : icônes du lanceur

## Publier une nouvelle version

1. Dans `index.html`, changer `VERSION` et ajouter une ligne à `CHANGELOG`.
2. Dans `sw.js`, changer `CACHE` (ex. `reussites-1.7.0`) pour forcer la mise à jour hors connexion.
3. Commit et push sur `main` : GitHub Pages met le site à jour en une minute environ.

## Historique

| Version | Nouveautés |
|---|---|
| 1.6.0 | Rendu classique « casino » : grands symboles, figures en couleurs sur toute la carte, dos bleu à motif. |
| 1.5.0 | Style « Jumbo Face » à très grands index (remplacé par 1.6.0). |
| 1.4.0 | Symboles ♠ ♥ ♦ ♣ redessinés, plus lisibles ; numéro de version affiché. |
| 1.3.0 | La flèche ↻ remet la pioche en place ; emplacements vides cliquables. |
| 1.2.0 | Vraies cartes : symboles du 2 au 10 et figures illustrées. |
| 1.1.0 | Correction du démarrage ; application installable hors connexion. |
| 1.0.0 | Première version : Klondike, FreeCell, Araignée, Pyramide et Golf. |
