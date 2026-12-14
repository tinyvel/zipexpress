# ZipExpress (100 % autonome, sans CDN ni JSZip)

Application web PWA / WebAPK permettant de **compresser** et **décompresser** des archives `.zip` 100 % en local dans le navigateur, sans aucun fichier externe ni CDN.

## Fichiers du dépôt

- `index.html` : application complète avec CSS intégré et moteur ZIP natif (`CompressionStream` / `DecompressionStream` + CRC32).
- `manifest.webmanifest` : manifeste PWA / WebAPK.
- `sw.js` : Service Worker pour la mise en cache locale hors ligne.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` : icônes de l'application.
