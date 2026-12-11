# Chrono DJ : mise en ligne sur GitHub Pages

1. Sur github.com : **New repository**, nom `chrono-dj`, visibilité **Public** (GitHub Pages gratuit exige un dépôt public sur un compte gratuit), crée-le.
2. Dans le dépôt : **Add file > Upload files**, glisse les 7 fichiers (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, ce README), puis **Commit changes**.
3. **Settings > Pages** : Source = **Deploy from a branch**, Branch = `main`, dossier `/ (root)`, **Save**.
4. Attends 1 à 2 minutes : l'adresse est `https://<ton-pseudo>.github.io/chrono-dj/`.
5. Sur l'iPad, ouvre l'adresse dans **Safari**, puis **Partager > Sur l'écran d'accueil**.
6. Ouvre l'app une fois avec du réseau : elle marche ensuite hors ligne.

Mise à jour : remplace les fichiers dans le dépôt et change `VERSION` dans `sw.js` (ex. `chrono-dj-v5`).
Les données (line-up, réglages) restent sur l'iPad, dans l'app installée.
