GESTION LOCATIVE — APPLICATION PC & IPHONE (PWA)
=================================================

Contenu du dossier :
1. index.html    -> L'application complète (loyers, charges, quittances PDF, sauvegarde JSON/CSV)
2. manifest.json -> Configuration d'installation sur PC (Windows/Mac) et iPhone (iOS)
3. icon.svg      -> Icône officielle de l'application
4. sw.js         -> Service Worker pour le fonctionnement hors-ligne
5. 404.html      -> Redirection automatique anti-erreur 404 (GitHub Pages)
6. _redirects    -> Règle de routage Netlify / Cloudflare Pages
7. .htaccess     -> Règle de routage serveur Apache

INSTALLATION RAPIDE (ZÉRO ERREUR 404) :
---------------------------------------
1. Décompressez cette archive ZIP dans un dossier (ex: "GestionLocative").
2. Hébergement gratuit recommandé (pour l'installer sur iPhone & PC) :
   - Allez sur https://app.netlify.com/drop
   - Glissez-déposez simplement le dossier décompressé "GestionLocative".
   - Vous obtenez immédiatement un lien HTTPS (ex: https://mon-app.netlify.app).
3. Sur PC (Chrome ou Edge) :
   - Ouvrez le lien, cliquez sur l'icône "Installer l'application" dans la barre d'adresse.
4. Sur iPhone (Safari) :
   - Ouvrez le lien dans Safari -> bouton Partager -> "Sur l'écran d'accueil" -> "Ajouter".
