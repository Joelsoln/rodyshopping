# Site RodyShopping : mode d'emploi

## Voir le site dans Visual Studio Code
1. Décompressez le dossier `rodyshopping-site` et ouvrez-le dans VS Code (Fichier > Ouvrir le dossier).
2. Installez l'extension **Live Server** (Ritwick Dey) depuis l'onglet Extensions.
3. Clic droit sur `index.html` > **Open with Live Server**. Le site s'ouvre dans votre navigateur et se met à jour à chaque modification.
   (Vous pouvez aussi simplement double-cliquer sur `index.html`.)

## Réglage à faire plus tard (cherchez « A_MODIFIER » dans index.html)
Le formulaire Formspree et le lien Facebook sont déjà configurés.

1. **Adresse du site** : quand vous aurez un hébergeur et un nom de domaine, remplacez `https://www.rodyshopping.com` par votre vraie adresse dans `index.html`, `robots.txt` et `sitemap.xml`.

## Logo dans Google et dans les partages
- Le logo est déjà configuré comme icône du site (favicon), comme logo pour Google (données structurées) et comme image d'aperçu pour Facebook / WhatsApp (`images/og-image.jpg`).
- Google n'affiche le logo qu'une fois le site **en ligne** et **indexé**. Après la mise en ligne :
  1. Ajoutez votre site dans **Google Search Console** (https://search.google.com/search-console).
  2. Envoyez le fichier `sitemap.xml`, puis demandez l'indexation de la page d'accueil.
  3. Comptez quelques jours à quelques semaines avant que le logo apparaisse dans les résultats.
- Pour vérifier l'aperçu Facebook : https://developers.facebook.com/tools/debug/

## Hébergement (plus tard)
Le site est 100 % HTML : il fonctionne sur n'importe quel hébergeur, y compris des options gratuites comme Netlify, Cloudflare Pages ou GitHub Pages. Il suffit d'y déposer tout le contenu du dossier.

## Produits
- Les photos des produits sont dans le dossier `images/produits` : elles s'affichent même sans Internet.
- Le site présente 658 produits répartis en 8 catégories, chacun avec sa photo. Aucun prix n'est affiché : les clients vous écrivent pour les connaître.
