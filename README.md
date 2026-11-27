# L’Arrière-Scène — Carte des lieux

Carte interactive des lieux de l’exposition photographique **L’Arrière-Scène** (forêts du Var), de Léna Durr et Alexandre Telliez-Moreni.

> **Prototype** : les lieux et catégories affichés sont fictifs et servent uniquement à démontrer le fonctionnement de la carte.

## Contenu

- `index.html` — la carte (une seule page, sans installation : Leaflet + OpenStreetMap chargés depuis Internet).
- `photos/` — dossier où déposer les photos des lieux.

## Mettre à jour les données

Tout se modifie dans le bloc `window.CARTE` au début du script de `index.html` :

- **lieux** : nom, commune, coordonnées (degrés décimaux), description, photo, point d’accès ;
- **categories** : à remplacer par la légende d’Alexandre Telliez-Moreni ;
- **prototype** : passer à `false` quand les vraies données sont en place.

## Mise en ligne

La géolocalisation ne fonctionne qu’en `https://`. La carte peut être publiée avec GitHub Pages (Settings › Pages › branche `main`, dossier racine) — sur un compte gratuit, cela nécessite que le dépôt soit public.
