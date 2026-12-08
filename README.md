# sillon-geologie — BD Charm-50 pour Sillon

Géologie vectorielle au **1/50 000** de la France métropolitaine, préparée pour [Sillon](https://github.com/zhenprojects/sillon) à partir de la **BD Charm-50** du BRGM.

## Source et licence

- Producteur : **BRGM** — Bureau de recherches géologiques et minières.
- Source : BD Charm-50, cartes géologiques harmonisées au 1/50 000, édition 2019.
- Téléchargement : [InfoTerre](https://infoterre.brgm.fr/telechargements/BDCharm50/).
- Licence : **Licence Ouverte 2.0 (Etalab)**.
- Attribution : « BRGM — BD Charm-50, 2019, Licence Ouverte 2.0 ».

Les données sont simplifiées (environ 20 m) et converties en GeoJSON WGS84 pour être lues par Sillon. Elles ne remplacent ni la notice BRGM ni une étude géotechnique.

## Contenu

Le dépôt ne contient que l’index et la documentation. Les couches sont des **assets de la release `geologie-1`** : **86 départements, 172 fichiers, 2,27 Go**. Release : https://github.com/zhenprojects/sillon-geologie/releases/tag/geologie-1

```text
034_formations.geojson    formations géologiques (S_FGEOL)
034_failles.geojson       failles et contacts (L_FGEOL)
...
```

Champs principaux des formations :

- `CARTE` : numéro de la feuille 1/50 000 ;
- `CODE`, `NOTATION` : codes de la légende ;
- `DESCR` : description de la formation.

Champs principaux des failles : `CARTE`, `CODE`, `DESCR`.

## Couverture

- **86 départements métropolitains** publiés.
- **10 non publiés** dans le jeu ouvert actuel : `059` Nord, `062` Pas-de-Calais, `075` Paris, `077` Seine-et-Marne, `078` Yvelines, `091` Essonne, `092` Hauts-de-Seine, `093` Seine-Saint-Denis, `094` Val-de-Marne, `095` Val-d'Oise.
- L’outre-mer n’est pas couvert par la BD Charm-50.

`index.json` donne, pour chaque département, les fichiers, l’emprise, le nombre d’objets, la taille et le SHA-256.

## Utilisation dans Sillon

Sillon lit `index.json`, repère le département de la commune, télécharge seulement les deux assets utiles, puis les met en cache dans `~/.sillon/geologie/geologie-1/`. En secours, un dossier local `Donnees_geologie/` peut être utilisé.

Les couches sont lues dans l’aire d’étude éloignée (5 km par défaut). Sillon affiche les formations, leur surface sur la ZIP, les failles et la feuille BRGM, sans modifier automatiquement le niveau d’enjeu.

## Régénération

Le script de préparation est dans le dépôt Sillon :

```bash
Modelisation_Habitats/.venv/bin/python Connecteur_Geologie/preparer_geologie.py --tous
```

Il télécharge les ZIP du BRGM, extrait `S_FGEOL` et `L_FGEOL`, simplifie et écrit les GeoJSON et `index.json`.

## Limites

- Édition 2019 : la géologie peut avoir été révisée depuis.
- Échelle 1/50 000 et simplification à 20 m : pour un usage réglementaire, revenir à la donnée BRGM d’origine.
- Les 10 départements non publiés restent sans vecteur ; seule l’image WMS `SCAN_H_GEOL50` est disponible.
- Les données ne contiennent pas de parcelle ni de donnée personnelle.
