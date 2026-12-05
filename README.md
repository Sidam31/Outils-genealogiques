# VisuGedcom — outils généalogiques

VisuGedcom est un ensemble d'outils web pour analyser un fichier **GEDCOM** (`.ged`) exporté de
n'importe quel logiciel de généalogie. On y trouve un arbre éventail, une frise de vie, un réseau de
relations, des cartes, des statistiques, une analyse de qualité, une aide à la recherche
(décès, recensements, notaires, successions, contrats de mariage, registres matricules), des
parentés hypothétiques, l'estimation d'un match ADN et la recherche de rues et de communes anciennes.

- Site : <https://sidam31.github.io/Outils-genealogiques/>
- Code : <https://github.com/Sidam31/Outils-genealogiques>

**Vos données restent chez vous.** Le fichier GEDCOM est lu et analysé dans votre navigateur et
conservé uniquement dans son stockage local (IndexedDB). Il n'est jamais envoyé à un serveur.
Seules les recherches que vous lancez vous-même partent vers des services externes
(matchID, FranceArchives, Gallica, Neogenea…), et elles ne contiennent que le nom, les dates et
le lieu de la personne recherchée.

---

## Sommaire

1. [Utilisation](#utilisation)
2. [Architecture](#architecture)
3. [Licence](#licence)
4. [Sources de données et composants tiers](#sources-de-données-et-composants-tiers)

---

## Utilisation

Le site est **statique** : du HTML, des modules JavaScript ES et des fichiers JSON. Il n'y a ni
serveur applicatif, ni base de données, ni étape de compilation.

En local, il faut passer par un serveur HTTP, car les modules ES et les `fetch()` de données ne
fonctionnent pas en `file://` :

```sh
python -m http.server 8000
# puis http://localhost:8000/
```

1. Sur l'accueil (`index.html`), déposez votre fichier `.ged`.
2. Le fichier reste disponible sur toutes les pages tant que vous ne le remplacez pas.
3. Chaque outil propose un export HTML autonome de la page, qui embarque le GEDCOM et le code et
   s'ouvre sans connexion.

---

## Architecture

### Vue d'ensemble

```
index.html ──► GedcomParser (gedcom.js) ──► store.js (IndexedDB)
                                                │
   page outil (arbre.html, visualisation.html…) │
     └─► bootstrap.js : en-tête + relecture du GEDCOM + reparse ──► module(s) de l'outil
                                                                       │
                       données statiques assets/data/*.json  ◄─────────┤ fetch() à la demande
                       API externes (matchID, FranceArchives…) ◄───────┘ uniquement sur action
```

- **Une page HTML par outil.** Chaque page importe ses modules depuis `assets/js/`.
- **Un seul parseur partagé.** `gedcom.js` produit la liste des individus et des familles. Il
  analyse aussi chaque lieu (`analyzePlace`) : commune, département français, province belge,
  région, pays.
- **Les données se chargent paresseusement**, découpées par département ou par pays : seuls les
  fichiers des territoires présents dans le GEDCOM chargé sont téléchargés.
- **Les modules de calcul sont séparés du rendu** quand c'est utile. `adn-model.js`, `timeline.js`
  et `inference.js` n'utilisent pas le DOM et se testent sous Node.

### Pages (racine)

| Fichier | Outil |
|---|---|
| `index.html` | Accueil : chargement du GEDCOM, résumé, export CSV, sauvegarde du cache d'annotations, liste des outils, sources et licences |
| `arbre.html` | Arbre éventail des ascendants et descendants |
| `frise.html` | Frise de vie d'une personne, avec le contexte historique (régimes, chefs d'État) |
| `reseau.html` | Graphe 2D/3D des relations : famille, parrains, témoins, voisinage ; chemin de parenté |
| `visualisation.html` | Vue d'ensemble : cartes (monde, Europe, France, Belgique, frontières historiques), démographie, professions, mobilité, traditions familiales |
| `qualite.html` | Analyse qualité et tableau de suivi : événements manquants ou non datés (triés par Sosa), taux de complétion par génération ou médiane sur l'arbre, statut et note par ligne, pistes de communes et carte pour chaque événement |
| `recherche.html` | Aide à la recherche : décès manquants (matchID / INSEE, carte des lieux de la personne et de ses proches → communes et tables décennales à consulter), recensements FranceArchives, notaires, successions, contrats de mariage, registres matricules, Gallica |
| `parentes.html` | Parentés hypothétiques : reconstitution de filiations non actées (tutelles, actes notariés…) |
| `adn.html` | Match ADN : à partir des cM et des segments partagés, génération probable du couple d'ancêtres communs, de votre côté et de celui du match |
| `rue-commune.html` | Rues de Paris (Lazare 1844), communes de France (anciens noms, population historique), rues des recensements de Toulouse |
| `mentions-legales.html` | Licence, réserve de fouille de textes et de données, conditions d'utilisation |

### Modules JavaScript (`assets/js/`)

**Socle**

| Module | Rôle |
|---|---|
| `gedcom.js` | Lecture du fichier (détection de l'encodage) et parseur GEDCOM : individus, familles, événements, professions, associations, `PLAC.FORM`, coordonnées `LATI`/`LONG`. Analyse des lieux (`analyzePlace`) |
| `geo.js` | Référentiel géographique : départements (y compris leurs anciens noms), régions, provinces belges, table des pays, centroïdes, préfectures. `GEO.euCommuneFiles` associe chaque pays d'Europe à son fichier de communes |
| `store.js` | Conservation du GEDCOM d'une page à l'autre (IndexedDB) |
| `bootstrap.js` | Code commun à chaque page outil : en-tête, relecture et reparse du GEDCOM |
| `nav.js` | En-tête et navigation commune |
| `utils.js` | Dates, statistiques, numéros Sosa, cache `localStorage` préfixé `visugedcom_`, export et import du cache |
| `person-picker.js` | Champ de recherche d'une personne, réutilisé par plusieurs outils |
| `export-csv.js`, `export-html.js` | Export CSV des individus, export HTML autonome d'une page (modules fusionnés, GEDCOM embarqué) |

**Visualisations**

| Module | Rôle |
|---|---|
| `fanchart.js` | Arbre éventail (D3) |
| `timeline.js`, `frise.js`, `historical-timeline.js` | Frise de vie : assemblage des événements sans DOM, rendu D3, repères historiques français |
| `reseau.js` | Graphe de relations (force-graph / 3d-force-graph, graphology) |
| `maps.js` | Toutes les cartes (D3 et MapLibre). Géocodage de secours des lieux sans coordonnées (`enrichMissingCoords`, voir plus bas). Frontières historiques CShapes. Démographie |
| `society.js` | Analyses « société » : transmission des professions, complétude documentaire, remariages, mobilité, endogamie, prénoms |
| `profession-map.js`, `profession-categories.js` | Carte des professions, regroupement des métiers par forme neutre et par grande famille |
| `quality.js` | Rapport qualité |

**Aide à la recherche**

| Module | Rôle |
|---|---|
| `inference.js` | Estimation d'une année de naissance non actée |
| `recensements.js` | Recensements nominatifs indexés par FranceArchives |
| `notaires.js` | Notaires ayant exercé dans la commune et à la période (base FranceGenWeb) |
| `successions.js` | Liens vers les tables des successions et absences (série 3Q) des Archives départementales |
| `marriage.js` | Liens vers les tables des contrats de mariage (fonds de l'Enregistrement) |
| `matricules.js` | Registres matricules militaires (API Neogenea) |
| `gallica.js` | Recherche plein texte Gallica (BnF) |
| `external-search.js` | Liens de recherche pré-remplis vers Geneanet, Filae et FamilySearch |
| `communes-population.js` | Population historique des communes, lien SocFace |
| `hypotheses.js` | Moteur et rendu des parentés hypothétiques |
| `adn-model.js`, `adn.js` | Match ADN : modèle de vraisemblance (aucun DOM), roues SVG, matrice des générations |

Les styles sont tous dans `assets/css/app.css`. Les images et logos sont dans `assets/img/`.

### Données (`assets/data/`)

| Fichier(s) | Contenu |
|---|---|
| `communes_geo/{dept}.json` | Communes de France par département : nom actuel, anciens noms et coordonnées. Format `[[noms…], lat, lon]` |
| `communes_geo/BE-{province}.json` | Communes de Belgique par province, même format |
| `communes_geo/eu/{ISO}.json` | **Communes et lieux habités de 40 autres pays d'Europe** (voir plus bas). La licence de chaque pays est indiquée dans `communes_geo/eu/sources.json` |
| `communes_population/{dept}.json` | Population historique des communes françaises, anciens noms, identifiant SocFace |
| `villes_principales.json` | Communes importantes, utilisées comme repères sur la carte des professions |
| `france_departements.geojson`, `france_dom.geojson`, `belgique_provinces.geojson`, `europe_countries.geojson`, `andorra.geojson` | Contours pour les cartes (`france_dom` : départements d'outre-mer, encart de la carte de France) |
| `cshapes_europe.geojson` | Frontières historiques de l'Europe (CShapes 2.0, sous-ensemble Europe) |
| `notaires/{dept}.json` | Notaires par département (FranceGenWeb) |
| `successions_{dept}.json`, `successions_{dept}_bureaux.json` | Registres des successions et bureaux de l'Enregistrement, avec liens vers les portails d'archives |
| `contrats_mariage_{dept}.json` | Tables des contrats de mariage |
| `tables_deces_75.json` | Tables décennales et tables de décès de Paris (Archives de Paris) |
| `rues-paris-lazare-1844.json` | Voies de Paris d'après Lazare (1844) : anciens noms, quartiers, géocodage Wikidata/OSM, adresses du cadastre Vasserot (1810-1836) |
| `toulouse-recensement.json` | Rues des recensements de Toulouse, 1872–1936 (AD Haute-Garonne, 1F49–1F97) |
| `adn_scm_v4.json` | Shared cM Project v4 : moyenne, plage à 99 % et histogramme par lien de parenté |

### Géocodage de secours des lieux

Quand un lieu du GEDCOM n'a pas de `LATI`/`LONG`, `maps.js` (`enrichMissingCoords`) cherche ses
coordonnées à partir de la commune et du territoire extraits par `analyzePlace` :

1. **France** : `communes_geo/{dept}.json`, retrouvé grâce au département, y compris sous un
   ancien nom de commune.
2. **Belgique** : `communes_geo/BE-{province}.json`.
3. **Autres pays d'Europe** : `communes_geo/eu/{ISO}.json`, retrouvé grâce au pays
   (`GEO.euCommuneFiles`). Chaque fichier a la forme `{ "a": [subdivisions], "e": [entrées] }` ;
   une entrée vaut `[[noms…], lat, lon, indice de subdivision]`. Les noms comprennent les
   exonymes : « Aix-la-Chapelle » trouve Aachen, « Varsovie » trouve Warszawa. Quand plusieurs
   lieux portent le même nom (l'Allemagne compte plus de 40 Neustadt), le candidat retenu est
   celui dont la subdivision (Land, comté, commune de rattachement) apparaît dans le lieu complet.
   Sinon, c'est le plus peuplé.
4. Sinon, le point retenu est la préfecture du département ou de la province, ou le centroïde du
   pays.

Les fichiers `communes_geo/eu/` sont produits par `scripts/build-communes-europe.py` à partir des
bases de référence de [LCNDA](https://github.com/victorbaissait/lcnda) (voir
[Sources](#sources-de-données-et-composants-tiers)). Ils pèsent environ 30 Mo au total, ou
10 Mo une fois compressés par le serveur. Un pays n'est téléchargé que si le GEDCOM contient
des lieux de ce pays.

### Scripts (`scripts/`)

| Script | Rôle |
|---|---|
| `build-communes-europe.py` | Construit `communes_geo/eu/` à partir des bases SQLite de LCNDA. La procédure est décrite dans l'en-tête du script |
| `enrich-rues-paris.mjs` | Géocode les voies de Lazare 1844 (Wikidata, puis OpenStreetMap/Nominatim, avec des requêtes espacées) |
| `enrich-ancien-noms-dates.mjs`, `enrich-revolutionary-names.mjs` | Ajoutent aux voies de Paris les dates de leurs anciens noms et leurs noms révolutionnaires |
| `fill-quartier-centroids.mjs` | Place au centre de leur quartier les voies non géocodées (repli marqué comme tel) |

Les scripts de collecte des autres jeux de données (`scripts_py/`) ne sont pas versionnés.

### Autres fichiers

- `tests data/` : fichiers GEDCOM de test.
- `TODO.md`, `wiki.txt`, `Voies revolutionnaires.txt`, `missing.json` : notes et fichiers de
  travail.

---

## Licence

### Le code : GNU AGPL v3 ou ultérieure

Le **code** de VisuGedcom (HTML, JavaScript, CSS, scripts) est distribué sous licence
**[GNU Affero General Public License v3.0 ou ultérieure](LICENSE)** (`AGPL-3.0-or-later`).
Un en-tête SPDX en tête de chaque fichier le rappelle. © 2026 Boris Dauriac.

Vous pouvez librement **utiliser, étudier, modifier et redistribuer** ce code. En contrepartie :

- **Toute œuvre dérivée doit rester sous AGPL**, avec son code source complet, même si elle n'est
  qu'en partie dérivée de ce code, ou réécrite à partir de lui.
- **Un service en ligne compte comme une distribution** (article 13 de l'AGPL). Un site ou une
  application hébergée qui reprend ce code doit proposer son code source modifié à ses
  utilisateurs.
- **Les mentions de copyright et de licence doivent être conservées**, et le projet d'origine
  crédité.

### Pourquoi cette licence : empêcher le détournement commercial

Ces outils sont développés bénévolement, pour la communauté des généalogistes. La licence vise à
ce qu'ils **ne puissent pas être récupérés dans un produit fermé** : par exemple un site
commercial de généalogie qui intégrerait ces fonctions sans rien rendre en retour.

L'AGPL produit cet effet par le *copyleft* :

- Une entreprise peut techniquement utiliser ce code. Mais si elle le modifie et le propose à ses
  utilisateurs, même uniquement en ligne, elle doit publier tout le code dérivé sous la même
  licence. Ses concurrents, les autres généalogistes et le projet d'origine peuvent alors le
  reprendre.
- Il est donc **impossible d'intégrer ce code dans un logiciel propriétaire** ou à source fermée.

À noter : l'AGPL est une licence *open source* reconnue (OSI, FSF). À ce titre, elle **n'interdit
pas l'usage commercial** en tant que tel. Elle interdit de s'approprier le code en le fermant.
Ce choix est délibéré : il garde le projet libre et compatible avec les autres projets libres de
généalogie, LCNDA compris (également sous AGPL). Les licences dites « non commerciales »
(PolyForm Noncommercial, CC BY-NC) ne sont pas des licences open source, et les licences
Creative Commons sont déconseillées pour du code. Pour un usage qui ne respecterait pas l'AGPL,
contactez l'auteur.

### Code écrit avec l'aide d'une IA

Une grande partie du code a été **écrite avec un assistant d'intelligence artificielle**
(Claude, d'Anthropic), sous la direction de l'auteur. L'auteur a défini les besoins, choisi les
méthodes et les sources, relu, testé et corrigé le code, et en assume la responsabilité.

- Les droits d'auteur portent sur l'apport humain : la conception, la sélection, l'organisation
  et les modifications. La licence s'applique dans la limite de ces droits. En droit français
  comme européen, une production purement automatique n'est pas protégée en elle-même. Le
  projet, en tant qu'ensemble conçu et assemblé par l'auteur, l'est.
- Cette part d'IA est une raison de plus pour le copyleft : un code produit pour la communauté,
  en partie par des outils accessibles à tous, doit rester commun et ne doit pas être refermé.
- Comme tout logiciel libre, il est fourni **sans aucune garantie** (articles 15 et 16 de
  l'AGPL). Vérifiez toujours les correspondances proposées (lieux, actes, parentés, estimations
  ADN) avec les sources originales.

### Fouille de textes et de données

Conformément à l'article L122-5-3 du Code de la propriété intellectuelle et à l'article 4 de la
directive (UE) 2019/790, l'auteur **s'oppose** à la fouille de textes et de données sur ce site et
son code, y compris pour entraîner des modèles d'IA, sauf autorisation écrite. Cette opposition est
aussi exprimée dans les balises `tdm-reservation` et `robots` des pages. Le détail figure dans les
[mentions légales](mentions-legales.html#tdm).

### Les données ne sont pas sous AGPL

La licence AGPL couvre **uniquement le code**. Chaque jeu de données garde la licence de sa source,
listée ci-dessous. Ces licences s'appliquent en plus de l'AGPL, sans la remplacer :

- **CC BY** : citer la source.
- **ODbL** : citer la source, et toute base dérivée reste sous ODbL.
- **CC BY-NC-SA** : pas d'usage commercial, partage à l'identique.

---

## Sources de données et composants tiers

### Communes d'Europe : LCNDA (source externe)

Les fichiers `assets/data/communes_geo/eu/*.json` sont extraits des bases de référence
géographiques du projet **LCNDA — Le Carnet numérique des ancêtres** de Victor Baissait :

- Projet : <https://github.com/victorbaissait/lcnda>, fichiers `data/reference/geo-{pays}.sqlite.gz`
  (catalogue du 8 octobre 2026). Le projet est sous licence **AGPL-3.0-or-later**.
- Contenu repris : noms et centroïdes des communes (table `commune_contours`, sans les contours),
  et lieux habités GeoNames (table `geo_places` : noms, variantes, coordonnées, subdivisions,
  population). Le code de LCNDA n'est pas repris.
- Les données elles-mêmes restent sous la licence de leurs producteurs, indiquée pays par pays
  dans `communes_geo/eu/sources.json` :

| Données | Pays | Licence |
|---|---|---|
| Lieux habités [GeoNames](https://www.geonames.org) | tous | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Communes © les contributeurs d'[OpenStreetMap](https://www.openstreetmap.org/copyright) | Andorre, Bulgarie, Biélorussie, Danemark, Estonie, Islande, Lituanie, Lettonie, Moldavie, Malte, Norvège, Portugal, Roumanie, Russie, Suède, Saint-Marin, Ukraine | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/) : les fichiers de ces pays restent sous ODbL |
| Gemeinden © Statistik Austria | Autriche | CC BY 4.0 |
| swissBOUNDARIES3D © swisstopo | Suisse, Liechtenstein | Opendata BY (mention « © swisstopo ») |
| RÚIAN © ČÚZK | Tchéquie | CC BY 4.0 |
| VG250 © GeoBasis-DE / BKG | Allemagne | [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0) |
| Recintos municipales © IGN / CNIG | Espagne | CC BY 4.0 |
| Kunnat © Statistics Finland | Finlande | CC BY 4.0 |
| Parishes © ONS, contient des données OS © Crown copyright ; civil parishes © National Records of Scotland | Royaume-Uni | [Open Government Licence v3](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) |
| Magyarország Közigazgatási Határai © Lechner Tudásközpont | Hongrie | libre accès et usage |
| Civil Parishes © Tailte Éireann | Irlande | CC BY 4.0 |
| Confini amministrativi © ISTAT | Italie | CC BY 4.0 |
| Communes : Administration du cadastre et de la topographie (data.public.lu) | Luxembourg | CC0 |
| Bestuurlijke Gebieden © Kadaster / PDOK | Pays-Bas | CC BY 4.0 |
| Państwowy Rejestr Granic © GUGiK | Pologne | données libres, tout usage |
| Register prostorskih enot © GURS | Slovénie | CC BY 4.0 |
| ZBGIS © ÚGKK SR | Slovaquie | CC BY 4.0 |

Pour les territoires où LCNDA ne fournit qu'un contour d'ensemble (Îles Féroé, Guernesey,
Gibraltar, Groenland, Île de Man, Jersey, Monaco, Vatican), seuls les lieux GeoNames sont repris.
Cela évite notamment le contour du Groenland, publié sous CC BY-SA 3.0.

### Autres jeux de données embarqués

| Données | Source | Licence |
|---|---|---|
| Communes de France, anciens noms, population historique (`communes_geo/{dept}`, `communes_population/`) | [Cassini / EHESS](https://cassini.ehess.fr), base « Des villages de Cassini aux communes d'aujourd'hui » | conditions de l'EHESS |
| Communes et provinces de Belgique (`communes_geo/BE-*`, `belgique_provinces.geojson`) | « Belgium-Geographic-Data » | conditions de la source |
| Départements d'outre-mer (`france_dom.geojson`) | [france-geojson](https://github.com/gregoiredavid/france-geojson) (Grégoire David), d'après IGN Admin Express ; contours simplifiés (4 décimales, îlots minuscules retirés) | [Licence Ouverte / Etalab 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/) |
| Pays d'Europe (`europe_countries.geojson`) | [Natural Earth](https://www.naturalearthdata.com) | domaine public |
| Frontières historiques (`cshapes_europe.geojson`) | [CShapes 2.0](https://icr.ethz.ch/data/cshapes/), ETH Zürich (Schvitz et al. 2022) | CC BY-NC-SA 4.0 |
| Shared cM Project v4 (`adn_scm_v4.json`) | Blaine T. Bettinger, 2020 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Rues de Paris (`rues-paris-lazare-1844.json`) | F. et L. Lazare, *Dictionnaire administratif et historique des rues de Paris* (1844), via Wikisource ; A.-M. Perrot, *Petit Atlas pittoresque* (1834) | domaine public (transcriptions Wikisource : CC BY-SA) |
| | Wikipédia, « Liste des anciens noms de voies de Paris » | CC BY-SA 4.0 |
| | Ville de Paris, « Dénominations des emprises des voies actuelles » (Open Data Paris) | ODbL |
| | Géocodage [Wikidata](https://www.wikidata.org) / [OpenStreetMap](https://www.openstreetmap.org/copyright) (Nominatim) | CC0 / ODbL |
| | A.-L. Bethe / ALPAGE, [*Vasserot Addresses (1810-1836)*](https://purl.stanford.edu/pn650tp5621) : positions, quartier par plage de numéros, voies ajoutées (`scripts_py/enrich_vasserot.py`) | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Notaires (`notaires/`) | [FranceGenWeb](https://www.francegenweb.eu/notaires/) | conditions de FranceGenWeb |
| Successions, contrats de mariage, tables de décès de Paris, recensements de Toulouse | Inventaires en ligne des Archives départementales et des Archives de Paris (cotes et liens) | conditions de réutilisation de chaque service d'archives |

### Services interrogés en direct (sur votre action)

[matchID](https://deces.matchid.io) (fichier des personnes décédées de l'INSEE, Licence
Ouverte), [FranceArchives](https://francearchives.gouv.fr), [Gallica / BnF](https://gallica.bnf.fr),
[Neogenea](https://neogenea.fr), [SocFace](https://socface.teklia.com). Les liens vers Geneanet,
Filae et FamilySearch ne servent qu'à rediriger vers ces services. Ces services sont indépendants :
aucun partenariat, aucune approbation de leur part.

### Bibliothèques (chargées depuis un CDN)

| Bibliothèque | Licence |
|---|---|
| [D3](https://d3js.org) v7 | ISC |
| [MapLibre GL JS](https://maplibre.org) 4.7 (fond de carte de démonstration `demotiles.maplibre.org`) | BSD-3-Clause |
| [force-graph](https://github.com/vasturiano/force-graph), [3d-force-graph](https://github.com/vasturiano/3d-force-graph) | MIT |
| [graphology](https://graphology.github.io), graphology-library | MIT |
| [Fuse.js](https://www.fusejs.io) 7 | Apache-2.0 |

### Méthodes publiées (sans reprise de données)

Modèle ADN : Huff et al. 2011 (ERSA), Jewett et al. 2021 (Bonsai).
