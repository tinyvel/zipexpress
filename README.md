# ZipExpress

Application web 100 % côté client (PWA) permettant de **compresser** (créer des archives `.zip`) et **décompresser** (extraire des archives `.zip`) directement dans le navigateur, sans transfert vers un serveur externe.

## Fichiers inclus dans le dépôt

- `index.html` : interface utilisateur et logique de compression/décompression via **JSZip** + enregistrement du Service Worker.
- `manifest.webmanifest` : manifeste PWA permettant l'installation en application / WebAPK sur Android et bureau.
- `sw.js` : Service Worker gérant la mise en cache locale des ressources de l'application.
- `jszip.min.js` : copie locale de la bibliothèque JSZip (utilisée en repli si les CDN sont indisponibles).
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` : icônes de l'application PWA.

## Déploiement sur GitHub Pages

1. Déposez tous les fichiers à la racine de votre dépôt GitHub.
2. Dans **Settings > Pages**, sélectionnez la branche (ex. `main`) et le dossier `/ (root)`.
3. Ouvrez l'URL `https://<utilisateur>.github.io/<depot>/` sur ordinateur ou Android, puis sélectionnez **Installer l'application** ou **Ajouter à l'écran d'accueil**.
