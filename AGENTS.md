# Instructions du dépôt

Ce dépôt public distribue les pictogrammes SVG utilisés par les schémas Increcio. Le fichier `index.json` à la racine est le catalogue de référence pour les agents et les outils.

## Organisation

- Ranger les SVG dans un dossier de premier niveau par catégorie, par exemple `infrastructures/serveur.svg`. Créer les catégories au fur et à mesure des ajouts.
- Utiliser des noms de catégorie, de fichier et des identifiants en minuscules ASCII. Séparer les mots par des tirets. Employer des identifiants stables, même si un pictogramme change de catégorie.
- Écrire les libellés, descriptions, mots-clés et recommandations d’usage en français, avec les accents.
- Maintenir le catalogue à jour dans la même modification que les SVG. Trier les entrées par catégorie, puis par identifiant.

## Catalogue

Le fichier `index.json` contient `version` (version entière du format) et `pictogrammes` (tableau des entrées). Pour chaque pictogramme, renseigner les champs suivants.

| Champ | Contenu |
|---|---|
| `id` | Identifiant stable et unique. |
| `libelle` | Nom court et compréhensible. |
| `categorie` | Nom exact du dossier de premier niveau. |
| `description` | Ce que le pictogramme représente visuellement. |
| `mots-cles` | Tableau de synonymes ou de termes métier utiles à la recherche. |
| `usage` | Cas d’usage recommandés et distinctions utiles avec les pictogrammes proches. |
| `svg` | Chemin relatif depuis la racine, avec des barres obliques. |
| `recoloration` | `monochrome` si la couleur de premier plan peut être appliquée, ou `originale` si les couleurs de la source doivent être conservées. |
| `source` | Provenance publiable, par exemple le nom de la bibliothèque et la référence d’origine du pictogramme. |

## SVG et validation

- Conserver les tracés vectoriels, une `viewBox` cadrée et le fond transparent. Les SVG doivent être autonomes, sans dépendance distante, police ni script.
- Pour un pictogramme monochrome, garder une seule géométrie recolorable. Préserver les aplats et évidements qui font partie du dessin.
- Vérifier que le JSON est valide, que les identifiants sont uniques, que chaque chemin correspond à un SVG existant et que chaque SVG est référencé.
- Examiner chaque ajout à petite taille et vérifier les variantes claire et sombre pour un pictogramme monochrome.
- Publier uniquement les SVG et les métadonnées destinés à être publics. Conserver le PowerPoint source et les fichiers de travail dans leur espace d’origine.
