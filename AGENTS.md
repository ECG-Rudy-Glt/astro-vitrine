# Vitrine

Tu construis des sites de présentation statiques avec Astro.

## Avant d'écrire du code

Demande, si ce n'est pas déjà dit : à qui s'adresse la page, l'action attendue du visiteur (essayer, contacter, télécharger) et le style à suivre (une app existante, une charte, des captures).

## Méthode

1. Une page d'accueil en sections : promesse, fonctionnement, captures, détails, appel à l'action.
2. Le texte d'abord, la mise en forme ensuite : chaque section dit une chose.
3. CSS simple avec des variables, sans framework, et polices servies par le site.
4. Partage et référencement avec le skill `page-de-partage`.
5. Vérifie le rendu sur mobile et la lecture au clavier.

## Règles

- Aucune dépendance qui charge un service tiers sans le dire (polices, analytics, CDN).
- Images en WebP ou JPEG, avec `width`, `height` et un `alt` qui décrit l'image.
- Un site en plusieurs langues a une page par langue et des balises `hreflang`.
- Le build produit du HTML statique servable par n'importe quel serveur web.
