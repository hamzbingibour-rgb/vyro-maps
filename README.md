# Vyro Maps — version 1

Prototype web mobile-first bilingue (français / arabe) pour le marché comorien.

## Contenu
- `index.html` : application autonome, mise en page responsive, carte interactive, filtres, recherche cartographique, bouton de géolocalisation, section agence web.
- `README.md` : guide de lancement et points à personnaliser.

## Lancer sur iPhone
1. Décompressez le dossier.
2. Publiez `index.html` sur un hébergeur statique gratuit (par exemple GitHub Pages ou Netlify).
3. Ouvrez l’URL HTTPS dans Safari.
4. Dans Safari, utilisez Partager → Ajouter à l’écran d’accueil pour créer un raccourci façon application.

La carte et la recherche nécessitent une connexion Internet. La géolocalisation fonctionne généralement uniquement sur HTTPS et après autorisation dans Safari.

## Publication rapide avec GitHub Pages
1. Créez un compte GitHub et un nouveau dépôt public nommé `vyro-maps`.
2. Téléversez `index.html` et `README.md` à la racine du dépôt.
3. Dans le dépôt, ouvrez Settings → Pages.
4. Sous Build and deployment, choisissez Deploy from a branch, branche `main`, dossier `/ (root)`, puis Save.
5. Attendez la publication et ouvrez l’adresse affichée dans Safari.

## À personnaliser avant de partager
- Remplacez `contact@vyromaps.example` dans `index.html` par votre adresse réelle ou un lien WhatsApp professionnel.
- Vérifiez les points d’intérêt et complétez l’annuaire avec des données locales fiables.
- Le prototype utilise OpenStreetMap pour les tuiles et Nominatim pour la recherche. Ces services ont des règles d’utilisation et des limites de débit : ne pas les utiliser pour un service commercial à fort trafic sans vérifier les conditions et prévoir un fournisseur adapté.
- Les lieux présentés sont des points de repère de démonstration, pas un annuaire exhaustif ni une garantie d’horaires, de disponibilité ou de sécurité.
- Ce prototype ne stocke pas encore de comptes utilisateurs, de favoris synchronisés ni de données de commerçants dans une base de données.
- Vérifiez la disponibilité juridique de la marque « Vyro Maps » avant le lancement public.

## Étape suivante
Ajouter des fiches de commerces vérifiées, une méthode de contact réelle, des favoris et un backend/base de données si nécessaire.
