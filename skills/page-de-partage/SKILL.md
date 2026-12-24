---
name: page-de-partage
description: Rendre une page web bien partagée et bien indexée (Open Graph, Twitter, image 1200x630, robots.txt, sitemap, llms.txt). À utiliser à la création ou à la relecture de toute page publique.
---

# Page de partage

## Balises dans le `<head>`

- `<title>` de 60 caractères au plus et `meta description` de 160 au plus.
- `og:title`, `og:description`, `og:type`, `og:url` et `og:image` en **URL absolues**.
- `twitter:card` à `summary_large_image`.
- `link rel="canonical"` vers l'URL définitive.

## Image de partage

- 1200 × 630 pixels, moins de 300 Ko, texte lisible en petit.
- Servie depuis le site lui-même, à une adresse stable (`/og.png`).

## Fichiers à la racine

- `robots.txt` qui autorise l'exploration et donne l'adresse du sitemap.
- `sitemap.xml`, généré au build (`@astrojs/sitemap`).
- `llms.txt` : quelques lignes qui disent ce qu'est le site et où trouver l'essentiel.

## Vérifier

Coller l'URL dans un outil d'aperçu de partage, et vérifier que l'image et le titre apparaissent.
