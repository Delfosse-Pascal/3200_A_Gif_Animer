# La Cour des Animations — Galerie GIF hors-ligne de Pascal Delfosse

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3200_A_Gif_Animer »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3200_A_Gif_Animer/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 33 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web **statique**, **hors-ligne** (file://), sans framework. Theme tribunal / justice.

## Ouverture locale

Double-cliquez sur `index.html` a la racine. Tout fonctionne sans Internet.

## Structure

```
/
|-- index.html              (accueil racine)
|-- image/
|   |-- index.html          (hub des collections)
|   |-- 01/index.html  +page-2.html   (99 gif)
|   |-- 02/index.html  +page-2.html   (99 gif)
|   |-- 03/index.html  +page-2.html   (99 gif)
|   |-- 04/index.html  +page-2.html   (99 gif)
|   |-- 05/index.html  +page-2.html   (99 gif)
|   |-- 06/index.html  +page-2.html   (99 gif)
|   |-- 07/index.html  +page-2.html   (99 gif)
|   |-- 08/index.html  +page-2.html   (99 gif)
|   |-- 09/index.html  +page-2.html   (99 gif)
|   |-- 10/index.html  +page-2.html   (99 gif)
|   |-- 11/index.html  +page-2.html   (99 gif)
|   |-- 12/index.html  +page-2.html   (99 gif)
|   |-- 13/index.html  +page-2.html   (99 gif)
|   |-- 14/index.html  +page-2.html   (99 gif)
|   |-- 15/index.html  +page-2.html   (99 gif)
|   |-- 16/index.html  +page-2.html   (99 gif)
|   |-- 17/index.html  +page-2.html   (99 gif)
|   |-- 18/index.html  +page-2.html   (99 gif)
|   |-- 19/index.html  +page-2.html   (99 gif)
|   |-- 20/index.html  +page-2.html   (99 gif)
|   |-- 21/index.html  +page-2.html   (99 gif)
|   |-- 22/index.html  +page-2.html   (99 gif)
|   |-- 23/index.html  +page-2.html   (99 gif)
|   |-- 24/index.html  +page-2.html   (99 gif)
|   |-- 25/index.html  +page-2.html   (99 gif)
|   |-- 26/index.html  +page-2.html   (99 gif)
|   |-- 27/index.html  +page-2.html   (99 gif)
|   |-- 28/index.html  +page-2.html   (99 gif)
|   |-- 29/index.html  +page-2.html   (99 gif)
|   |-- 30/index.html  +page-2.html   (99 gif)
|   |-- 31/index.html  +page-2.html   (99 gif)
|   |-- 32/index.html  +page-2.html   (99 gif)
|   |-- 33/index.html   (32 gif)
|-- musique/
|   `-- index.html          (lecteur, 7 pistes)
```

## Recapitulatif chiffre

- Pages HTML : **68**
- Medias indexes : **3207** (3200 GIF + 7 audio)
- Collections : **33**

## Fonctionnalites

- **Trois menus centres** sur chaque page : menu principal (11 entrees, site Pascal Delfosse), menu social, barre d'outils.
- **Barre d'outils** : bouton Musique (lecteur en fenetre separee, gradient anime), selecteur de **5 polices** (persiste via localStorage), Accueil, bascule **mode clair/sombre** (persiste).
- **Lightbox** : clic sur une vignette = plein ecran ; Echap ferme ; fleches gauche/droite naviguent.
- **Pagination** : collections > 50 GIF scindees par pages de 50 (Precedent / numeros / Suivant).
- **Variation visuelle** : chaque page a sa forme de tuiles (cercle, hexagone, losange, trapeze, carre, rectangle), son degrade d'en-tete et son motif.
- **Menu social haute lisibilite** : pilules sombres + texte clair, contraste garanti en mode clair comme sombre (regles `!important` qui priment sur le CSS distant).

## Ressources externes (echec silencieux)

Les CSS/JS distants (`style.css`, `basedusite.css`, `script.js`, favicons) sont charges depuis `filedn.eu` avec `onerror="this.remove()"`. Hors-ligne, ils disparaissent sans casser la page : tout le CSS/JS necessaire est **inline**. Le `menu.js` distant est **volontairement exclu** (il executait `header.innerHTML = menuContent + header.innerHTML`, ce qui detruisait les boutons de la barre d'outils) ; le menu est reproduit en HTML inline.

## Menu principal — table de mapping verifiee (§4 bis)

Cibles validees le **2026-06-03** (catalogue source : `index_links.js`, test de resolution par requete HTTPS).

| Label | URL retenue | Statut HTTP | Source du mapping |
|-------|-------------|-------------|-------------------|
| Accueil | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | racine |
| Menu Rapide | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | fallback racine (aucun equivalent dans index_links.js) |
| Aleatoire | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html | 200 | match index_links.js (sitealeatoire, hub prefere a aliatoires) |
| Mes Bannieres | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html | 200 | match index_links.js (hub prefere aux collections isolees) |
| Musique Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html | 200 | match index_links.js |
| Menu Sociaux | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html | 200 | match index_links.js |
| Mon Arts | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html | 200 | match index_links.js (Toiles = arts/toiles peintes) |
| Video en ligne | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html | 200 | match index_links.js |
| Clips Video | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html | 200 | match index_links.js |
| Folie De Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html | 200 | match index_links.js |
| Illution Optique | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html | 200 | match index_links.js (300_illusions_Optiques, hub) |

## Notes

- Encodage UTF-8, `<html lang="fr">`, chemins relatifs, noms de fichiers encodes (urllib.parse.quote).
- Generation **idempotente** : aucune source d'alea/horodatage ; relancer produit une sortie identique.
