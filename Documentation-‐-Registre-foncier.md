 Schéma de base de données des registres fonciers

**Enquête internationale exhaustive pour l'analyse des transports**

*Recherche complétée le 2026-01-14 par Anthropic Claude AI Opus 4.5, mis à jour par la Chaire Mobilité*

---

## Résumé exécutif

Ce document fournit une analyse exhaustive mais non exhaustive de la disponibilité des données des registres fonciers dans plusieurs juridictions à travers le monde, conçu pour guider le développement d'un schéma de base de données générique pour l'analyse des transports.

> **Note:** Cette enquête couvre **plus de 60 juridictions** sur 6 continents :
> - **Amérique du Nord:** Les 13 provinces et territoires canadiens, plusieurs états et comtés américains
> - **Europe:** Pays-Bas, Danemark, Royaume-Uni, France, Allemagne, Suisse, Finlande, Espagne, Italie, Pologne, Autriche, République tchèque, Belgique, Estonie, Portugal, Grèce, Suède, Lituanie, Turquie
> - **Asie-Pacifique:** Australie (NSW, Victoria), Nouvelle-Zélande, Singapour, Japon, Corée du Sud, Inde, Indonésie
> - **Afrique:** Afrique du Sud, Le Cap, Rwanda, Kenya, Maroc, Nigéria, ainsi que des ensembles de données d'empreintes de bâtiments par apprentissage automatique panafricains
> - **Amérique latine:** Brésil, Mexique, Colombie, Argentine, Chili, Pérou, Costa Rica et d'autres pays d'Amérique centrale et du Sud
> - **Moyen-Orient:** ÉAU/Dubaï
> 
> Les sources de données non anglaises sont parfaitement acceptables pour l'intégration. Les noms de champs et la documentation en français, néerlandais, danois, allemand, portugais, espagnol, finnois, italien, polonais, tchèque, estonien, grec, turc et d'autres langues peuvent être traduits lors de l'intégration.

### Principales conclusions

- **Meilleures sources de données ouvertes (Cadastre + Attributs de bâtiments) :** Le Québec (rôle d'évaluation), le Manitoba (unités de logement + valeurs imposables), le Nouveau-Brunswick (GeoNB), les Pays-Bas (BAG), New York City (PLUTO), le Massachusetts (MassGIS), le Danemark (BBR), l'Espagne (Catastro) et la République tchèque (ČÚZK) fournissent les données foncières les plus complètes et librement accessibles avec des attributs de bâtiments.

- **Meilleures sources de données ouvertes (Parcelles/Géométrie seulement) :** La Colombie-Britannique (ParcelMap BC), le Yukon (GeoYukon), la Nouvelle-Écosse (GeoNOVA), la Colombie (IGAC), le Costa Rica (SNIT), le Texas (TxGIO), le Colorado, l'Italie (Agenzia delle Entrate), la Pologne (GUGiK), l'Autriche (BEV), la Belgique (CadGIS), l'Estonie (Maa-amet) et le Portugal (DGT) fournissent la géométrie des parcelles sans données d'évaluation complètes.

- **Meilleures sources de données ouvertes (Empreintes de bâtiments seulement) :** La Base de données ouvertes des bâtiments de Statistique Canada (14,4 M de bâtiments), les empreintes de bâtiments canadiennes/mondiales de Microsoft (11,8 M pour le Canada, 1,4 milliard mondialement), Google Open Buildings (1,8 milliard pour l'Afrique/le Sud global/l'Amérique latine) fournissent une couverture polygonale sans attributs de bâtiments.

- **Couverture canadienne :** Les 13 provinces et territoires disposent de données cadastrales/parcellaires. Le Québec, le Manitoba et le Nouveau-Brunswick offrent le meilleur accès entièrement ouvert avec les valeurs d'évaluation. La Colombie-Britannique, le Yukon et la Nouvelle-Écosse fournissent une bonne géométrie de parcelles ouverte. L'Ontario (MPAC), l'Alberta (AltaLIS), la Saskatchewan (ISC) et l'Î.-P.-É. (GeoLinc) nécessitent des licences commerciales ou des abonnements.

- **Couverture européenne :** La directive INSPIRE de l'UE a favorisé la disponibilité des données ouvertes. L'Espagne, la République tchèque et l'Estonie sont en tête avec des téléchargements cadastraux entièrement ouverts. L'Italie a publié des données parcellaires nationales en données ouvertes en 2025. La plupart des pays de l'UE fournissent des services WMS/WFS pour les parcelles cadastrales.

- **Amérique latine :** La Colombie (IGAC) et le Costa Rica (SNIT) sont en tête en matière d'accessibilité des données cadastrales ouvertes. L'Argentine (province de Córdoba) offre des données ouvertes provinciales. Le Brésil met en œuvre un nouveau registre national CIB. Mexico fournit des téléchargements cadastraux ouverts. La plupart des pays ont des systèmes en développement avec une disponibilité limitée de données en masse.

- **Valeurs d'évaluation :** Le Québec, le Manitoba, le Nouveau-Brunswick et certains comtés américains fournissent un accès ouvert aux valeurs d'évaluation foncière. La plupart des juridictions restreignent ces données ou ne fournissent que les prix de transaction (UK PPD, France DVF).

- **Caractéristiques des bâtiments :** Le nombre de logements, la superficie au sol, l'année de construction et le type de bâtiment sont largement disponibles mais avec une terminologie et des restrictions d'accès variables.

- **Afrique et Asie :** Les données cadastrales formelles sont limitées dans de nombreux pays en développement, mais les empreintes de bâtiments dérivées de l'apprentissage automatique de Google, Microsoft et GRID3 fournissent une couverture pour la modélisation des transports. L'Inde (DILRMP) et l'Indonésie (BPN) entreprennent des efforts majeurs de numérisation.

---

## Schéma de base de données générique proposé

Le schéma suivant accommode diverses sources de données internationales tout en maintenant la cohérence pour les applications de modélisation des transports :

| Nom du champ | Type | Description |
|--------------|------|-------------|
| `id` | ID | Identifiant séquentiel unique pour l'enregistrement |
| `uuid` | UUID | Identifiant unique pour l'enregistrement |
| `internal_id` | VARCHAR | Identifiant local de parcelle/lot (APN, BBL, matricule) (impossible à standardiser) |
| `address` | VARCHAR | Adresse standardisée, devrait être séparée en composantes d'adresse ou liée à une base de données d'adresses externe via address_id |
| `building_polygon` | GEOMETRY | Polygone du bâtiment |
| `parcel_polygon` | GEOMETRY | Limite polygonale du lot |
| `building_centroid_point` | GEOMETRY | Centroïde du bâtiment |
| `parcel_centroid_point` | GEOMETRY | Centroïde du lot |
| `main_entrance_point` | GEOMETRY | Porte d'entrée principale |
| `num_flats` | INTEGER | Nombre d'unités résidentielles/logements |
| `num_non_residential_units` | INTEGER | Nombre d'unités non résidentielles (commerciales/industrielles/autres) |
| `total_floor_area_m2` | DECIMAL | Superficie d'étage en mètres carrés (incluant tous les étages) |
| `levels` | INTEGER | Nombre d'étages au-dessus du sol |
| `year_built` | INTEGER | Année de construction originale |
| `building_type` | VARCHAR | Classification du bâtiment (difficile à standardiser) |
| `assessed_value_total` | DECIMAL | Valeur évaluée totale (monnaie locale) |
| `assessed_value_land` | DECIMAL | Composante terrain de la valeur évaluée |
| `assessed_value_building` | DECIMAL | Valeur du bâtiment |
| `parcel_area_m2` | DECIMAL | Superficie du lot en mètres carrés |
| `land_use_code` | VARCHAR | Classification de zonage/utilisation du sol (difficile à standardiser) |
| `country` | VARCHAR | Code pays ISO |
| `region` | VARCHAR | Identifiant province/état |
| `municipality` | VARCHAR | Identifiant municipalité/ville/village |
| `borough` | VARCHAR | Identifiant arrondissement/district/quartier |
| `last_updated` | DATE | Date de la dernière mise à jour des données |

---

## États-Unis : Exemples d'états et de comtés

Les données foncières aux États-Unis sont très décentralisées, gérées par environ 3 100 évaluateurs de comté. Plusieurs états et villes fournissent des portails de données ouvertes :

### New York City : MapPLUTO

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT)** |
| **Couverture** | Plus de 870 000 lots fiscaux dans 5 arrondissements |
| **Attributs clés** | Plus de 80 champs incluant : `UnitsRes` (unités résidentielles), `UnitsTotal`, `BldgArea` (superficie du bâtiment), `NumFloors`, `YearBuilt`, `AssessTotal`, `AssessLand`, `LotArea`, `BldgClass`, `ZoneDist`, `OwnerName`, `Address` |
| **Formats** | Shapefile, FGDB, CSV |
| **URL** | https://www.nyc.gov/site/planning/data-maps/open-data.page |
| **Notes** | Code de traitement disponible sur GitHub (PostgreSQL). Mis à jour mensuellement. |

### Massachusetts : MassGIS Property Tax Parcels

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT)** |
| **Couverture** | Les 351 villes et communes, plus de 2,1 millions de parcelles dans tout l'état |
| **Attributs clés** | ~25 champs incluant : évaluation foncière, adresse du site, code d'utilisation de l'état, propriétaire, informations sur la structure, année fiscale |
| **Formats** | Shapefile, FGDB, GeoJSON (téléchargement à l'échelle de l'état disponible) |
| **URL** | https://www.mass.gov/info-details/massgis-data-property-tax-parcels |
| **Notes** | Cartographie des parcelles standardisée de niveau 3. MAPC améliore avec le ratio de superficie au sol, surface imperméable. Mis à jour deux fois par an. |

### Texas : TxGIO StratMap Land Parcels

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (couverture partielle) **(BON)** |
| **Couverture** | Plus de 245 comtés, en expansion continue |
| **Attributs clés** | Schéma standardisé incluant : propriétaire, codes d'utilisation du sol, valeur estimée, valeur évaluée, dernier prix de vente, adresse |
| **Formats** | Shapefile, Geodatabase |
| **URL** | https://data.tnris.org/ (DataHub) |
| **Notes** | Agrégé à partir des districts d'évaluation des comtés. Pas de qualité d'arpentage. L'exhaustivité des attributs varie selon le comté. Objectif de rafraîchissement annuel. |

### Colorado : Parcelles agrégées à l'échelle de l'état

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(BON)** |
| **Couverture** | Les 64 comtés |
| **Attributs clés** | Adresse, nom/adresse du propriétaire, codes d'utilisation du sol, prix estimés/évalués/vendus |
| **URL** | https://geodata.colorado.gov/ |
| **Notes** | Appel de données annuel de l'OIT. L'exhaustivité des attributs dépend de la disponibilité du gouvernement local. |

### Californie : Comté par comté

| | |
|---|---|
| **Statut** | ⚠️ Décentralisé **(VARIABLE)** |
| **Notes** | Pas de portail de données ouvertes à l'échelle de l'état. De nombreux comtés fournissent des téléchargements SIG gratuits (ex. Kern County avec valeurs évaluées, codes d'utilisation). L'agrégation à l'échelle de l'état nécessite des fournisseurs commerciaux (ParcelQuest, ATTOM). La bibliothèque de l'UC Berkeley a des instantanés archivés. |

---

## Canada

La disponibilité des données foncières varie considérablement d'une province et d'un territoire à l'autre au Canada. Le Québec, le Manitoba et le Nouveau-Brunswick offrent les meilleures données ouvertes avec des valeurs d'évaluation et des attributs de bâtiments. La Colombie-Britannique fournit la géométrie des parcelles. L'Ontario restreint l'accès en masse via MPAC.

**Ressources pancandiennes :**
- **Base de données ouvertes des bâtiments de Statistique Canada (ODB v3.0) :** 14,4 millions d'entités de bâtiments provenant de 530 ensembles de données, 107 sources gouvernementales
- **Empreintes de bâtiments canadiennes de Microsoft :** 11,8 millions d'empreintes dérivées de l'IA couvrant toutes les provinces/territoires
- **Couche de population des bâtiments ouverts :** Estimations de population au niveau des bâtiments calibrées sur les données du recensement

### Québec : Rôle d'évaluation foncière

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT)** |
| **Couverture** | À l'échelle de la province (1 140 municipalités) |
| **Licence** | Creative Commons 4.0 Attribution (CC-BY) |
| **Attributs clés** | `nombre de logements`, `aire des étages` (superficie au sol), `année de construction`, `valeur du terrain`, `valeur du bâtiment`, type de lien physique |
| **Formats** | XML, GeoJSON, Shapefile, FGDB, GeoPackage, CSV |
| **URL** | https://www.donneesquebec.ca/recherche/dataset/roles-d-evaluation-fonciere-du-quebec |
| **Mises à jour** | Trimestrielles |
| **Notes** | Valeurs terrain/bâtiment séparées disponibles ouvertement. |

### Ontario : MPAC

| | |
|---|---|
| **Statut** | ❌ Accès commercial/sous licence uniquement **(PAYANT)** |
| **Fournisseur** | MPAC (Municipal Property Assessment Corporation) |
| **Accès** | Service payant Propertyline (5-50 $ par rapport de propriété) |
| **Notes** | La Directive sur les données numériques empêche la diffusion ouverte. Valeurs d'évaluation gelées au 1er janvier 2016 en raison du report lié à la COVID-19. Accès académique disponible via UBC Abacus pour certaines institutions. |

### Colombie-Britannique : ParcelMap BC + BC Assessment

| | |
|---|---|
| **Statut** | ⚠️ Parcelles ouvertes / Évaluation restreinte **(BON pour les parcelles)** |

**ParcelMap BC (Ouvert) :**
- **Couverture :** Plus de 2 millions de parcelles titrées et de terres de la Couronne à l'échelle de la province
- **Contenu :** Limites des parcelles, identifiants de parcelles (pas de valeurs d'évaluation)
- **Licence :** Licence du gouvernement ouvert - Colombie-Britannique
- **Formats :** Shapefile, FGDB, WMS/WFS
- **URL :** https://catalogue.data.gov.bc.ca/ (rechercher « ParcelMap BC »)

**BC Assessment (Restreint) :**
- **Contenu :** UnitsRes, BldgArea, YearBuilt, AssessTotal, AssessLand, BldgClass
- **Accès :** Produit Data Advice par abonnement; accès académique via UBC Abacus (restreint aux universités de C.-B.)
- **URL :** https://www.bcassessment.ca/

| | |
|---|---|
| **Notes** | Géométrie des parcelles disponible gratuitement. Les données d'évaluation nécessitent un abonnement ou une affiliation académique. Vancouver et d'autres municipalités publient certaines données de taxe foncière ouvertement. |

### Alberta : AltaLIS + SPIN2

| | |
|---|---|
| **Statut** | ⚠️ Parcelles commerciales / Recherche de titres gratuite **(LIMITÉ)** |
| **Agence gestionnaire** | AltaLIS (cadastre), Alberta Land Titles (SPIN2) |

**Données disponibles :**
- **SPIN2 :** Recherche et visualisation de titres gratuites; achat requis pour les documents
- **Propriété foncière :** Limites des parcelles avec numéros LINC, mis à jour mensuellement
- **GeoDiscover Alberta :** Diverses données géospatiales provinciales

| | |
|---|---|
| **Fournisseur cadastral** | AltaLIS (licence commerciale) |
| **Recherche de titres** | https://spin.alt.alberta.ca/ (SPIN2 - recherche gratuite, documents payants) |
| **Données ouvertes** | https://geodiscover.alberta.ca/ |
| **Notes** | Calgary et Edmonton exclus du cadastre provincial. Agrégats d'évaluation par municipalité disponibles ouvertement. |

### Saskatchewan : ISC Surface Cadastral

| | |
|---|---|
| **Statut** | ⚠️ Licence commerciale **(PAYANT)** |
| **Fournisseur** | Information Services Corporation (ISC) |
| **Couverture** | Toutes les parcelles arpentées, lots, quarts de section à l'échelle de la province |
| **Contenu** | Limites cadastrales intégrées aux registres de propriété |
| **Formats** | ArcGIS (Shapefile, Geodatabase) |
| **URL** | https://www.saskregistries.ca/mapsandphotos/gisdata |
| **Notes** | Outil de recherche cartographique gratuit pour la recherche de titres. Les données cadastrales en masse nécessitent une licence commerciale. SAMA fournit les données d'évaluation séparément. |

### Manitoba : Information sur l'évaluation foncière

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT)** |
| **Couverture** | Toutes les propriétés évaluées à l'échelle de la province |
| **Attributs clés** | `DWELLING_UNITS`, `TOTAL_VALUE`, `FRONTAGE_OR_AREA`, adresse de la propriété, municipalité |
| **Formats** | CSV, GeoJSON, Shapefile, Service d'entités ArcGIS |
| **URL** | https://geoportal.gov.mb.ca/ (portail Data MB) |
| **Téléchargement direct** | https://open.canada.ca/data/en/dataset/1cf8672a-2258-2917-0c8e-4cb8eb6401d9 |
| **Notes** | Données ouvertes incluant les unités de logement et les valeurs évaluées. Winnipeg a également un portail de données ouvertes séparé. |

### Nouveau-Brunswick : GeoNB

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT)** |
| **Couverture** | Toutes les parcelles de propriété à l'échelle de la province |

**Ensembles de données disponibles :**
- **Carte d'évaluation foncière :** Polygones de parcelles avec NCP (Numéro de compte de propriété)
- **Données d'évaluation foncière :** Données d'évaluation et de taxation (téléchargement TSV)
- **Cartes foncières numériques :** Limites cadastrales avec PID

| | |
|---|---|
| **Formats** | CSV, GeoJSON, Shapefile, TSV |
| **URL** | https://geonb.snb.ca/ |
| **Licence** | Licence du gouvernement ouvert |
| **Notes** | Orthophotos gratuites, MNT et de nombreuses autres couches disponibles. |

### Nouvelle-Écosse : PVSC + GeoNOVA

| | |
|---|---|
| **Statut** | ⚠️ Parcelles ouvertes / Évaluation restreinte **(MODÉRÉ)** |
| **Fournisseur d'évaluation** | Property Valuation Services Corporation (PVSC) |
| **Couverture** | Plus de 650 000 comptes de propriété |

**Données disponibles :**
- **GeoNOVA :** Géodonnées provinciales incluant certaines limites de parcelles
- **PVSC :** Recherche individuelle gratuite avec NCA/NIP; données en masse via demande à la Division SIG

| | |
|---|---|
| **URL d'évaluation** | https://www.pvsc.ca/ |
| **URL des géodonnées** | https://geonova.novascotia.ca/geodata |
| **Notes** | Recherche de propriété individuelle disponible. Les données d'évaluation en masse nécessitent une demande à la Division SIG de Service Nouvelle-Écosse. |

### Île-du-Prince-Édouard : GeoLinc Plus

| | |
|---|---|
| **Statut** | ⚠️ Service par abonnement **(PAYANT)** |
| **Fournisseur** | Province de l'Î.-P.-É., Services d'inventaire foncier |
| **Contenu** | Évaluation, taxe, registre et cartographie foncière |
| **URL** | https://www.princeedwardisland.ca/en/topic/land-inventory-services |
| **Données ouvertes** | https://data.princeedwardisland.ca/ (données foncières limitées) |
| **Notes** | GeoLinc Plus nécessite un abonnement payant. Le portail de données ouvertes a des routes et adresses civiques mais une évaluation foncière limitée. |

### Terre-Neuve-et-Labrador

| | |
|---|---|
| **Statut** | ⚠️ Données ouvertes limitées **(LIMITÉ)** |
| **Portail de données ouvertes** | https://opendata.gov.nl.ca/ |
| **Notes** | Données foncières/cadastrales ouvertes limitées disponibles. Les visualiseurs municipaux (St. John's, Mount Pearl) fournissent certaines informations foncières. |

### Yukon : GeoYukon

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(BON)** |
| **Couverture** | Parcelles de terrain arpentées à l'échelle du territoire |
| **Contenu** | Polygones de parcelles de terrain, adresses de parcelles, désignations d'utilisation du sol |
| **Formats** | Shapefile, FGDB, KMZ |
| **URL** | https://open.yukon.ca/ et https://yukon.ca/geoyukon |
| **Notes** | Limites cadastrales de Terres du Canada. Pas de valeurs d'évaluation mais bonne géométrie des parcelles. |

### Territoires du Nord-Ouest et Nunavut : Terres du Canada

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (cadastrales uniquement) **(MODÉRÉ)** |
| **Fournisseur** | Ressources naturelles Canada, Direction de l'arpenteur général |
| **Contenu** | Cadre cadastral incluant parcelles, routes, servitudes |
| **Formats** | Shapefile, DWG |
| **URL** | https://open.canada.ca/ (rechercher « Information cadastrale TNO » ou « Nunavut ») |
| **FTP** | ftp://ftp.nrcan.gc.ca/ess/sgb_pub/sgb_datasets/ |
| **Notes** | Données cadastrales des Terres du Canada à partir des registres d'arpentage. Pas de valeurs d'évaluation. La couverture varie selon la zone UTM. |

### Statistique Canada : Base de données ouvertes des bâtiments (ODB)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(EXCELLENT pour les empreintes)** |
| **Couverture** | 14,4 millions d'entités de bâtiments dans toutes les provinces/territoires (v3.0, avril 2025) |
| **Sources** | 530 ensembles de données provenant de 107 sources gouvernementales municipales, régionales, provinciales et fédérales |
| **Formats** | GeoPackage (par province/territoire) |
| **URL** | https://www150.statcan.gc.ca/n1/pub/34-26-0001/342600012018001-eng.htm |
| **Licence** | Licence du gouvernement ouvert - Canada |
| **Notes** | Collection harmonisée à partir des portails gouvernementaux ouverts. Pas d'attributs de bâtiments (superficie au sol, logements). Bon pour la cartographie des établissements et les approximations de génération de déplacements. |

### Empreintes de bâtiments canadiennes de Microsoft

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(EXCELLENT pour les empreintes)** |
| **Couverture** | Plus de 11,8 millions d'empreintes de bâtiments dérivées de l'IA dans toutes les provinces/territoires |
| **Attributs** | Polygone du bâtiment, certaines estimations de hauteur |
| **Formats** | GeoJSON |
| **URL** | https://github.com/microsoft/CanadianBuildingFootprints |
| **Licence** | Open Data Commons ODbL |
| **Notes** | Extraction par ML basée sur ResNet34 à partir de l'imagerie Bing. Utile pour les zones avec des données cadastrales ouvertes limitées. Régulièrement mis à jour dans le cadre des empreintes de bâtiments mondiales ML de Microsoft. |

---

## Europe

### Pays-Bas : BAG (Basisregistratie Adressen en Gebouwen)

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT)** |
| **Agence gestionnaire** | Kadaster (Registre foncier des Pays-Bas) |
| **Couverture** | Tous les bâtiments et logements à l'échelle nationale (~10 millions d'adresses) |

**Attributs disponibles :**
- **Bâtiment (pand) :** polygone de géométrie, statut, année de construction (`bouwjaar`)
- **Logement (verblijfsobject) :** superficie au sol (`oppervlakte`), usage prévu (`gebruiksdoel` - 11 catégories), nombre de pièces
- **Adresse :** adresse complète, code postal, coordonnées
- **Connexe :** Valeurs WOZ disponibles via un registre séparé (LV-WOZ) depuis 2019

| | |
|---|---|
| **Formats** | XML, JSON, API REST, Données liées |
| **URL** | https://www.kadaster.nl/zakelijk/producten/adressen-en-gebouwen |
| **API** | https://bag.basisregistraties.overheid.nl/ |
| **Version 3D** | https://3dbag.nl/ - Modèles de bâtiments 3D avec LoD1.3 |
| **Notes** | Ce sont des sources de données, Kadaster gère la base de données nationale. Gratuit pour les organismes publics; les parties privées peuvent avoir des coûts de distribution. |

### Danemark : BBR (Bygnings- og Boligregistret)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(EXCELLENT)** |
| **Agence gestionnaire** | Municipalités (agrégées au niveau national) |
| **Couverture** | Tous les bâtiments et logements au Danemark |

**Attributs disponibles :**
- **Niveau bâtiment :** `bygningsår` (année de construction), `samletBygningsareal` (superficie totale au sol), `antalEtager` (nombre d'étages), `bygningsAnvendelse` (code d'usage), `ydervæggensMateriale` (matériau des murs), `tagdækningsmateriale` (matériau du toit), superficie du sous-sol
- **Niveau logement :** nombre d'unités, conditions de cuisine, type de chauffage
- **Niveau propriété :** type de propriété, systèmes d'eau/égout

| | |
|---|---|
| **Accès** | https://datafordeler.dk/ (nécessite un compte gratuit) |
| **API** | https://api.store/denmark-api/ (wrapper API gratuit) |
| **Notes** | Ensemble d'attributs très riche. Similaire au BAG néerlandais. Évaluation foncière disponible via le registre SVUR séparé. |

### Royaume-Uni

| | |
|---|---|
| **Statut** | ⚠️ Sources multiples avec accès différents **(MODÉRÉ)** |

**Sources de données :**

| Source | Contenu | Accès | URL |
|--------|---------|-------|-----|
| Données EPC | Caractéristiques des bâtiments, superficie au sol, données énergétiques | Ouvert (inscription requise) | https://epc.opendatacommunities.org/ |
| INSPIRE Index Polygons | Limites de parcelles uniquement | Ouvert (licence OS) | https://use-land-property-data.service.gov.uk/datasets/inspire/download |
| Price Paid Data | Prix de transaction depuis 1995 | Ouvert | https://landregistry.data.gov.uk/ |

**Notes :** Pas de valeurs d'évaluation dans les données ouvertes. EPC fournit la superficie au sol et les tranches d'âge de construction. Les prix de transaction sont disponibles mais pas les valeurs évaluées.

### France

| | |
|---|---|
| **Statut** | ⚠️ Divisé entre ouvert et restreint **(MODÉRÉ)** |

| Source | Contenu | Accès | URL |
|--------|---------|-------|-----|
| Plan Cadastral Informatisé (PCI) | Polygones de parcelles/bâtiments | ✅ Ouvert | https://cadastre.data.gouv.fr/ |
| Fichiers fonciers (MAJIC) | Données détaillées des bâtiments | ❌ Restreint (autorisation DGALN) | Via Cerema |
| Demandes de Valeurs Foncières (DVF) | Données de transaction | ✅ Ouvert | https://cadastre.data.gouv.fr/dvf |

**Notes :** Géométrie disponible gratuitement. Les attributs des bâtiments (superficie au sol, logements) nécessitent une autorisation pour les organismes publics/recherche.

### Allemagne : ALKIS (Amtliches Liegenschaftskatasterinformationssystem)

| | |
|---|---|
| **Statut** | ⚠️ Au niveau des Länder, principalement commercial **(LIMITÉ)** |
| **Agence gestionnaire** | Autorités d'arpentage des Länder |
| **Contenu** | Limites des parcelles, empreintes de bâtiments, utilisation du sol |
| **Polygones de bâtiments** | ~59 millions via ZSHH (Bureau central) - licence commerciale |
| **URL** | https://www.adv-online.de/Products/Real-Estate-Cadastre/ |
| **Notes** | Certains Länder (ex. Rhénanie-Palatinat) fournissent des services WMS ouverts. Les attributs des bâtiments (superficie au sol, logements) généralement non inclus dans les données cadastrales. Pas de valeurs d'évaluation dans les données ouvertes. |

### Suisse : GWR (Gebäude- und Wohnungsregister)

| | |
|---|---|
| **Statut** | ⚠️ Partiellement ouvert **(MODÉRÉ)** |
| **Agence gestionnaire** | Office fédéral de la statistique |
| **Données publiques (Stufe A)** | Coordonnées du bâtiment, année de construction (`Baujahr`), nombre de logements, type de chauffage |
| **Données restreintes** | Les caractéristiques détaillées nécessitent une autorisation |
| **Cadastral** | Ouvert via swisstopo |
| **URL** | https://www.housing-stat.ch/ et https://opendata.swiss |
| **Notes** | Certains cantons (ex. Zürich) fournissent des exports GWR plus complets en données ouvertes. Pas de valeurs d'évaluation. |

### Finlande : Service national d'arpentage

| | |
|---|---|
| **Statut** | ⚠️ Cadastre ouvert / Détails des bâtiments restreints **(MODÉRÉ)** |
| **Agence gestionnaire** | Maanmittauslaitos (NLS) + DVV (Registre de la population) |

**Données disponibles :**
- **Carte cadastrale index (ouvert) :** limites des propriétés, identifiants, bornes - format vectoriel
- **Registre des bâtiments (restreint) :** données détaillées des bâtiments/logements maintenues par le Centre du registre de la population
- **Conforme INSPIRE :** Thèmes Bâtiments et Parcelles cadastrales disponibles via WMS/WFS

| | |
|---|---|
| **Formats** | GML, GeoJSON, GeoPackage, Shapefile |
| **URL** | https://www.maanmittauslaitos.fi/en/e-services/mapsite |
| **Notes** | Limites cadastrales disponibles gratuitement. Les détails des bâtiments (superficie au sol, logements) dans le Système d'information sur la population nécessitent une autorisation. |

---

## Asie-Pacifique

### Australie : Cadastres au niveau des États

#### Nouvelle-Galles du Sud : Base de données cadastrale numérique

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(BON)** |
| **Agence gestionnaire** | Spatial Services NSW |
| **Contenu** | Limites des parcelles de terrain, limites de propriété, détails lot/plan |
| **Formats** | FGDB, services WMS/WFS |
| **URL** | https://data.nsw.gov.au/ |

#### Victoria : Vicmap Property

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (licence CC) **(BON)** |
| **Contenu** | Base cartographique cadastrale avec parcelles de terrain et détails des propriétés |
| **URL** | https://www.land.vic.gov.au/ et Data.Vic |
| **Notes** | Fait partie du projet de modernisation du cadastre numérique. Attributs des bâtiments plus limités que les sources européennes. |

### Nouvelle-Zélande : Service de données LINZ

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (CC-BY 3.0) **(BON)** |
| **Agence gestionnaire** | Land Information New Zealand (LINZ) |

**Données disponibles :**
- **NZ Parcel Boundaries :** limites de propriété, identifiants de parcelles (disponibles gratuitement)
- **NZ Building Outlines :** plus de 2,7 millions d'empreintes de bâtiments à partir d'imagerie aérienne
- **Titres de propriété :** informations sur la propriété (restreint - nécessite la licence de données personnelles LINZ)

| | |
|---|---|
| **Formats** | GeoPackage, Shapefile, FGDB, GeoJSON, API |
| **URL** | https://data.linz.govt.nz/ |
| **Notes** | Contours de bâtiments extraits de l'imagerie (pas d'attributs de superficie au sol/logement). Les données de propriété nécessitent une preuve de conformité à la vie privée. |

### Singapour : SLA et URA

| | |
|---|---|
| **Statut** | ⚠️ Données ouvertes partielles / Sous licence **(LIMITÉ)** |
| **Agences gestionnaires** | Singapore Land Authority (SLA), Urban Redevelopment Authority (URA) |

**Données ouvertes disponibles :**
- Polygones d'utilisation du sol du Plan directeur (URA) - zonage d'utilisation du sol
- Transactions immobilières privées (URA) - prix de vente et de location
- Données HDB (logement public) - divers ensembles de données sur data.gov.sg

**Données sous licence (Commercial) :**
- Ensemble de données cadastrales numérisées : numéros de lot, limites, superficies de terrain, type de propriété
- Formats : DGN, DXF, Oracle Spatial, Shapefile

| | |
|---|---|
| **Portails** | https://data.gov.sg/ et https://www.ura.gov.sg/maps/ (URA SPACE) |
| **Notes** | Empreintes de bâtiments disponibles via OpenStreetMap (quasi-complètes). Les données cadastrales détaillées nécessitent une licence commerciale de la SLA. |

### Japon

| | |
|---|---|
| **Statut** | ⚠️ Données ouvertes limitées **(LIMITÉ)** |
| **Notes** | Levés cadastraux effectués par les municipalités, ~50% du pays arpenté selon les normes modernes. Conversion numérique en cours mais accès ouvert limité. GSI (Geospatial Information Authority) fournit des données topographiques mais pas d'attributs cadastraux détaillés. |
| **URL** | https://www.gsi.go.jp/ et https://www.land.mlit.go.jp/ |

### Corée du Sud

| | |
|---|---|
| **Statut** | ⚠️ Portail gouvernemental, accès limité en anglais **(LIMITÉ)** |
| **Notes** | Le portail de données ouvertes (data.go.kr) fournit divers ensembles de données. SGIS (Statistics Korea) offre des données de recensement basées sur la localisation incluant population, ménages, logements. Limites administratives disponibles via GitHub. Accès aux données cadastrales détaillées principalement en coréen. |
| **URL** | https://www.data.go.kr/ et https://sgis.kostat.go.kr/ |

---

## Afrique

Les données de registre foncier et cadastrales en Afrique varient considérablement selon les pays. Bien que la plupart des pays aient des systèmes d'administration foncière en développement, la disponibilité des données ouvertes est limitée. Cependant, plusieurs ensembles de données d'empreintes de bâtiments dérivées de l'apprentissage automatique fournissent une couverture à travers le continent.

### Afrique du Sud

| | |
|---|---|
| **Statut** | ⚠️ Visualisable en ligne / Téléchargement en masse limité **(MODÉRÉ)** |
| **Agence gestionnaire** | Arpenteur général en chef (CSG), Département de l'agriculture, de la réforme agraire et du développement rural |
| **Couverture** | ~7 millions de parcelles de terrain à l'échelle nationale |

**Données disponibles :**
- **Couche cadastrale nationale :** Limites des parcelles, Identifiant de parcelle de terrain (LPI - clé à 21 chiffres), détails ferme/erf/portion
- **Visualiseur :** Visualiseur de données spatiales cadastrales CSG (interface cartographique en ligne)
- **Connexe :** Rôles d'évaluation municipaux (disponibles auprès des municipalités individuelles), DeedsWeb pour les actes de propriété

| | |
|---|---|
| **Accès** | Visualiseur en ligne gratuit; téléchargement en masse nécessite une autorisation |
| **URL** | http://csg.drdlr.gov.za/ |
| **Service WMS** | https://dffeportal.environment.gov.za/hosting/rest/services/CSG_Cadaster/ |
| **Notes** | Les attributs des bâtiments (superficie au sol, logements) non inclus dans les données cadastrales. Données d'évaluation disponibles séparément auprès des municipalités (Le Cap, Johannesburg, eThekwini publient en ligne). |

### Portail de données ouvertes de la ville du Cap

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(BON - Niveau municipal)** |
| **Couverture** | Plus de 850 000 propriétés dans les limites du Cap |
| **Attributs clés** | Parcelles de terrain avec statut légal, zonage, rapports de données foncières |
| **Formats** | Shapefile, KML, CSV, GeoJSON |
| **URL** | https://odp-cctegis.opendata.arcgis.com/ |
| **Notes** | Inclut des scènes web de modèles 3D. Les systèmes internes de la ville ont des données plus détaillées. |

### Rwanda

| | |
|---|---|
| **Statut** | ⚠️ Registre complet / Pas de données ouvertes **(LIMITÉ)** |
| **Agence gestionnaire** | Autorité nationale du foncier (NLA) |
| **Couverture** | 10,3 millions de parcelles délimitées et enregistrées (Programme de régularisation du régime foncier 2009-2013) |
| **Système** | Système d'identifiant unique de parcelle (UPI), certificats électroniques e-Title |
| **Portail** | https://landinformation.lands.rw/ (consultation de parcelle, nécessite un compte) |
| **Notes** | L'un des registres fonciers les plus complets d'Afrique. Tous les enregistrements sont numériques. Consultation publique de parcelle disponible mais données en masse non téléchargeables ouvertement. |

### Kenya

| | |
|---|---|
| **Statut** | ⚠️ Système en développement / Pas de données ouvertes **(LIMITÉ)** |
| **Notes** | Environ 20% des parcelles de terrain arpentées et enregistrées. Le cadastre se compose de cartes de qualité positionnelle variable. Efforts de numérisation en cours. Le portail de données ouvertes (opendata.go.ke) a quelques limites administratives mais pas de parcelles cadastrales. |
| **URL** | https://www.opendata.go.ke/ |

### Maroc (المغرب)

| | |
|---|---|
| **Statut** | ⚠️ Système numérique / Pas de données ouvertes **(LIMITÉ)** |
| **Agence gestionnaire** | ANCFCC (Agence Nationale de la Conservation Foncière, du Cadastre et de la Cartographie) |
| **Couverture** | ~30% des terres formellement enregistrées (principalement zones urbaines), ~1,6 million d'hectares au cadastre |
| **Système** | Système dual : enregistrement formel (ANCFCC) et coutumier (documents moulkiya) |
| **Notes** | La plupart des registres de titres/actes urbains numérisés. Les cartes de parcelles foncières sont principalement sur papier. Pas de base de données SIG pour téléchargement public. Portail de services électroniques disponible pour les transactions. |
| **URL** | https://www.ancfcc.gov.ma/ |

### Nigéria

| | |
|---|---|
| **Statut** | ⚠️ Décentralisé / Pas de données ouvertes **(LIMITÉ)** |
| **Notes** | Enregistrement foncier géré au niveau des États. Systèmes cadastraux numériques limités. Limites administratives disponibles via OSGOF (Office of Surveyor General of Federation). Empreintes de bâtiments disponibles via OpenStreetMap et ensembles de données dérivés de l'apprentissage automatique. |
| **Limites administratives** | https://data.humdata.org/dataset/cod-ab-nga |

### Ensembles de données d'empreintes de bâtiments panafricains

Pour les besoins de modélisation des transports, les ensembles de données d'empreintes de bâtiments dérivées de l'apprentissage automatique fournissent une couverture à travers l'Afrique, même là où les données cadastrales formelles ne sont pas disponibles.

#### Google Open Buildings

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT pour les empreintes)** |
| **Couverture** | 1,8 milliard de bâtiments en Afrique, Asie du Sud, Asie du Sud-Est, Amérique latine, Caraïbes |
| **Attributs** | Polygone du bâtiment, score de confiance, Plus Code (centroïde) |
| **Formats** | CSV (gzippé), GeoParquet, FlatGeobuf, PMTiles |
| **URL** | https://sites.research.google/gr/open-buildings/ |
| **Licence** | CC BY 4.0 |
| **Notes** | Dérivé de l'imagerie satellite haute résolution. Pas de superficie au sol, logements ou année de construction. Utile pour l'étendue des établissements, l'estimation de la population, l'analyse de densité. |

#### Microsoft Global ML Building Footprints

| | |
|---|---|
| **Statut** | ✅ Données entièrement ouvertes **(EXCELLENT pour les empreintes)** |
| **Couverture** | 1,4 milliard de bâtiments mondialement, couverture étendue de l'Afrique |
| **Attributs** | Polygone du bâtiment, estimations de hauteur (pour certaines régions), score de confiance |
| **Formats** | GeoJSON (zippé) |
| **URL** | https://github.com/microsoft/GlobalMLBuildingFootprints |
| **Licence** | ODbL |
| **Notes** | Mises à jour régulières. L'Afrique du Sud a eu 1,5 M d'ajouts d'empreintes en 2024. Données de hauteur disponibles pour certains pays. |

#### Ensemble de données combiné Google-Microsoft (VIDA)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes |
| **Couverture** | 2,58 milliards d'empreintes (Google + Microsoft fusionnés) |
| **Formats** | GeoParquet, FlatGeobuf, PMTiles (partitionné par pays) |
| **URL** | https://source.coop/vida/google-microsoft-open-buildings |
| **Notes** | Optimisé pour l'accès cloud-native. Ordonné spatialement par geohash. |

#### GRID3 (Geo-Referenced Infrastructure and Demographic Data for Development)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes pour l'Afrique subsaharienne |
| **Couverture** | Étendues des établissements, estimations de population, limites, infrastructures pour plus de 20 pays |
| **Contenu** | Polygones d'établissements, emplacements des établissements de santé, grilles de population |
| **URL** | https://data.grid3.org/ |
| **Notes** | Combine les empreintes de bâtiments de plusieurs sources (Ecopia, Microsoft, Google, OSM) avec la modélisation démographique. |

---

## Amérique latine (Amérique centrale et du Sud)

Les systèmes de registre foncier en Amérique latine sont généralement gérés au niveau national par des agences cadastrales (catastros) liées aux autorités fiscales et aux registres fonciers. De nombreux pays modernisent leurs systèmes avec des approches cadastrales polyvalentes. La disponibilité des données ouvertes varie considérablement, la Colombie et l'Argentine étant en tête en matière d'accessibilité des données.

### Brésil (Brasil)

| | |
|---|---|
| **Statut** | ⚠️ Décentralisé / Système national en développement **(LIMITÉ)** |
| **Agence gestionnaire** | Receita Federal (nouveau système CIB), Cadastros municipaux, Cartórios de Registro de Imóveis |
| **Couverture** | ~90 millions de propriétés urbaines, ~5 millions de propriétés rurales |

**Systèmes clés :**
- **CIB (Cadastro Imobiliário Brasileiro) :** Nouveau registre national de propriété (lancé en 2025) attribuant des codes géoréférencés uniques à toutes les propriétés
- **INCRA CAR :** Registre environnemental rural pour les propriétés rurales (obligatoire)
- **Cadastros municipaux :** Registres de taxe foncière urbaine maintenus par les municipalités
- **Cartórios :** Bureaux d'enregistrement immobilier (documents Matrícula)

| | |
|---|---|
| **Données ouvertes** | Limitées - Le niveau municipal varie. São Paulo, Rio de Janeiro ont quelques données ouvertes |
| **Package R Geobr** | https://ipeagit.github.io/geobr/ (limites administratives, secteurs de recensement) |
| **IBGE** | https://www.ibge.gov.br/ (géographie du recensement, pas au niveau parcellaire) |
| **Notes** | Le système CIB intégrera les données de sources multiples. Actuellement pas de téléchargement unifié national de parcelles. Empreintes de bâtiments disponibles via les ensembles de données mondiaux Google/Microsoft. |

### Mexique (México)

| | |
|---|---|
| **Statut** | ⚠️ Décentralisé / Cadastros au niveau des États **(LIMITÉ)** |
| **Agence gestionnaire** | INEGI (statistiques nationales), Cadastros des États/Municipalités |
| **Couverture** | 32 états avec des systèmes cadastraux indépendants |

**Ressources disponibles :**
- **INEGI :** Utilisation du sol, limites administratives, géographie du recensement (pas cadastre parcellaire)
- **Mexico City (CDMX) :** Données cadastrales ouvertes avec polygones de parcelles et comptes fiscaux
- **Cadastros des États :** Varient considérablement en numérisation et ouverture

| | |
|---|---|
| **Données ouvertes INEGI** | https://www.inegi.org.mx/datosabiertos/ |
| **Cadastre CDMX** | https://sig.cdmx.gob.mx/datos/descarga |
| **Formats** | Shapefile, GeoJSON (où disponible) |
| **Notes** | Les cadastros au niveau des États généralement non disponibles ouvertement pour téléchargement en masse. |

### Colombie

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (cadastre national) **(BON)** |
| **Agence gestionnaire** | IGAC (Instituto Geográfico Agustín Codazzi) |
| **Couverture** | Couverture nationale; cadastros décentralisés pour Bogotá, Medellín, Cali, Antioquia, Barranquilla |

**Données disponibles :**
- **Base Catastral Nacional :** Polygones de parcelles avec ID cadastral, Registros 1 et 2 (propriété/attributs)
- **Cartografía Básica :** Cartographie topographique à plusieurs échelles (1:2 000 urbain, 1:25 000 rural)
- **Catastro Multipropósito :** Cadastre modernisé liant informations physiques, légales et fiscales

| | |
|---|---|
| **Géoportail** | https://geoportal.igac.gov.co/ |
| **Colombia en Mapas** | https://www.colombiaenmapas.gov.co/ |
| **Formats** | GDB (ArcGIS), Shapefile, services WMS/WFS |
| **Licence** | CC BY-SA 4.0 |
| **Notes** | Mises à jour mensuelles. Geovisor permet les requêtes de parcelles et les exportations en GeoJSON, Shapefile, FGDB. |

### Argentine

| | |
|---|---|
| **Statut** | ⚠️ Systèmes au niveau provincial / Quelques données ouvertes **(MODÉRÉ)** |
| **Agence gestionnaire** | Cadastros provinciaux (23 provinces + Ville de Buenos Aires) |

**Systèmes provinciaux notables :**
- **Province de Buenos Aires (ARBA) :** Système CARTO avec visualiseur public de parcelles et services WMS/WFS
- **Córdoba (IDECOR) :** Données ouvertes - 2 millions de parcelles téléchargeables avec Ley Provincial 10.454
- **Entre Ríos (ATER) :** Visualiseur cadastral public avec services WMS/WFS
- **Ville de Buenos Aires :** Sections et parcelles cadastrales disponibles

| | |
|---|---|
| **ARBA (Buenos Aires)** | https://geo.arba.gov.ar/ et https://carto.arba.gov.ar/ |
| **IDECOR (Córdoba)** | https://www.idecor.gob.ar/ - portail MapasCórdoba |
| **IDERA** | https://www.idera.gob.ar/ (IDE national) |
| **Notes** | La province de Buenos Aires a un bon visualiseur public. Pas de téléchargement cadastral national unifié. |

### Chili

| | |
|---|---|
| **Statut** | ⚠️ Système numérique / Téléchargement en masse limité **(MODÉRÉ)** |
| **Agence gestionnaire** | SII (Servicio de Impuestos Internos) - cadastre fiscal, MBN (Ministerio de Bienes Nacionales) - propriété de l'État |

**Systèmes disponibles :**
- **SII Cartografía Digital :** Carte interactive avec rôles de propriété, évaluations et caractéristiques
- **IDE MBN Géoportail :** Cadastre des propriétés de l'État (fiscales)
- **CIREN SitRural :** Cadastre des propriétés rurales
- **Conservadores de Bienes Raíces :** Registre légal des propriétés (actes de propriété)

| | |
|---|---|
| **Portail SII** | https://www.sii.cl/ (section Cartografía Digital) |
| **IDE MBN** | https://idembn.bienes.cl/ |
| **Géoportail Chili** | https://www.geoportal.cl/ |
| **Notes** | Visualiseurs en ligne disponibles pour la recherche de parcelles. Téléchargement cadastral en masse non disponible ouvertement. Données de propriété individuelles accessibles via SII avec adresse/numéro de rôle. |

### Pérou (Perú)

| | |
|---|---|
| **Statut** | ⚠️ Systèmes multiples / Intégration en développement **(LIMITÉ)** |
| **Agence gestionnaire** | COFOPRI (formalisation urbaine), SUNARP (registre des propriétés), MIDAGRI (cadastre rural) |

**Systèmes clés :**
- **GEO LLAQTA (COFOPRI) :** Plateforme cadastrale urbaine avec propriétés formalisées
- **SICAR (MIDAGRI) :** Système d'information cadastrale rural
- **SUNARP :** Registre des propriétés avec service de localisation graphique
- **SNCP :** Système cadastral national intégré (intégrant toutes les sources)

| | |
|---|---|
| **GEO LLAQTA** | https://catastro.cofopri.gob.pe/geollaqta/ |
| **SICAR** | https://georural.midagri.gob.pe/sicar/ |
| **Géoportail IDEP** | https://www.geoidep.gob.pe/ |
| **Notes** | Plusieurs géoviseurs disponibles pour consultation. Téléchargement en masse non disponible ouvertement. SNCP travaille vers l'intégration cadastrale unifiée. |

### Costa Rica

| | |
|---|---|
| **Statut** | ✅ Données ouvertes via SNIT **(BON)** |
| **Agence gestionnaire** | Registro Inmobiliario (Catastro Nacional), IGN (Instituto Geográfico Nacional) |
| **Couverture** | 183 districts déclarés comme « Zona Catastrada » (zone cadastrée) |

**Données disponibles :**
- **Mapa Catastral :** Limites officielles des parcelles avec identification et limites
- **SNIT (Sistema Nacional de Información Territorial) :** IDE national avec services cadastraux WMS/WFS
- **Cartografía base :** Échelles 1:1 000, 1:5 000, 1:25 000

| | |
|---|---|
| **Portail SNIT** | https://www.snitcr.go.cr/ |
| **Visualiseur SNIT** | https://www.snitcr.go.cr/Visor/visor |
| **Formats** | WMS, WFS (services standard OGC) |
| **Notes** | Bonne infrastructure IDE avec services conformes OGC. Données cadastrales accessibles via services web. Inscription requise pour certains outils avancés. |

### Autres pays d'Amérique centrale

| Pays | Statut | Notes |
|------|--------|-------|
| **Panama** | LIMITÉ | Cadastre géré par ANATI. Données ouvertes limitées. |
| **Guatemala** | LIMITÉ | RIC (Registro de Información Catastral). Système en développement. |
| **El Salvador** | LIMITÉ | CNR gère le registre des propriétés. CENTA fournit des données d'utilisation du sol. |
| **Honduras** | LIMITÉ | IP (Instituto de la Propiedad). Numérisation limitée. |
| **Nicaragua** | LIMITÉ | INETER fournit certaines données géographiques. Cadastre non disponible ouvertement. |

### Autres pays d'Amérique du Sud

| Pays | Statut | Notes |
|------|--------|-------|
| **Équateur** | LIMITÉ | Cadastros municipaux. SIGTIERRAS cadastre rural. Données ouvertes limitées. |
| **Bolivie** | LIMITÉ | INRA gère le cadastre rural. Cadastros urbains au niveau municipal. |
| **Paraguay** | LIMITÉ | SNC (Servicio Nacional de Catastro). Numérisation en développement. |
| **Uruguay** | MODÉRÉ | DNC (Dirección Nacional de Catastro). Quelques services WMS disponibles. |
| **Venezuela** | LIMITÉ | IGVSB gère le cadastre. Mises à jour/accès récents limités. |

### Google Open Buildings - Couverture Amérique latine

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(EXCELLENT pour les empreintes)** |
| **Couverture** | Couverture étendue en Amérique latine et Caraïbes |
| **Attributs** | Polygone du bâtiment, score de confiance, Plus Code |
| **URL** | https://sites.research.google/gr/open-buildings/ |
| **Notes** | Fournit une couverture d'empreintes de bâtiments là où les données cadastrales formelles ne sont pas disponibles. Pas d'attributs de bâtiments (superficie au sol, logements, année de construction). |

---

## Systèmes cadastraux européens additionnels

Les pays européens suivants ont développé une infrastructure cadastrale significative au-delà de ceux détaillés dans les sections précédentes. La plupart sont conformes aux exigences de la directive INSPIRE et fournissent des services WMS/WFS.

### Espagne (España)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (conforme INSPIRE) **(EXCELLENT)** |
| **Agence gestionnaire** | Dirección General del Catastro (DGC) |
| **Couverture** | National (excluant le Pays basque et la Navarre qui ont des systèmes séparés) |

**Données disponibles :**
- **Parcelas Catastrales :** Limites des parcelles avec référence cadastrale
- **Edificios :** Empreintes de bâtiments et parties
- **Direcciones :** Points d'adresse géocodés aux parcelles

| | |
|---|---|
| **Portail INSPIRE** | https://www.catastro.hacienda.gob.es/webinspire/index.html |
| **Sede Electrónica** | https://www.sedecatastro.gob.es/ |
| **Formats** | GML (INSPIRE), Shapefile, format CAT; services WMS/WFS |
| **Plugin QGIS** | Spanish Inspire Catastral Downloader |
| **Notes** | Données ouvertes via service de téléchargement ATOM par municipalité. Certificat numérique requis pour téléchargement complet. |

### Italie (Italia)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (nouveau 2025) **(BON)** |
| **Agence gestionnaire** | Agenzia delle Entrate |
| **Couverture** | National (excluant les provinces autonomes du Trentin-Haut-Adige) |

**Données disponibles :**
- **Particelle Catastali :** Limites des parcelles en format GML
- **Fogli :** Feuilles cadastrales
- **Services WMS/WFS :** Accès en temps réel à la cartographie cadastrale

| | |
|---|---|
| **Géoportail** | https://geoportale.cartografia.agenziaentrate.gov.it/ |
| **Téléchargement** | https://www.agenziaentrate.gov.it/portale/download-massivo-cartografia-catastale |
| **Licence** | CC BY 4.0 |
| **Formats** | GML (INSPIRE), ~16 Go téléchargement national |
| **Notes** | Nouvellement publié en données ouvertes en février 2025. Parcelles disponibles; bâtiments pas encore inclus. Mis à jour semestriellement. |

### Pologne (Polska)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes via services **(BON)** |
| **Agence gestionnaire** | GUGiK (Główny Urząd Geodezji i Kartografii) |
| **Couverture** | National - 380 unités cadastrales au niveau des comtés |

**Données disponibles :**
- **EGiB :** Registre des terrains et bâtiments avec limites des parcelles
- **BDOT10k :** Base de données topographique au 1:10 000
- **Points d'adresse :** Base de données nationale des adresses (~20 Go)

| | |
|---|---|
| **Géoportail** | https://www.geoportal.gov.pl/en/ |
| **Service WMS** | https://integracja.gugik.gov.pl/cgi-bin/KrajowaIntegracjaEwidencjiGruntow |
| **Package R** | rgugik pour l'accès automatisé aux données |
| **Notes** | Services WMS/WFS couvrant tout le pays. Téléchargement en masse possible via export QGIS. Conforme INSPIRE. |

### Autriche (Österreich)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (tuiles vectorielles) **(BON)** |
| **Agence gestionnaire** | BEV (Bundesamt für Eich- und Vermessungswesen) |
| **Couverture** | National - intégré avec le Registre foncier (Grundbuch) |

**Données disponibles :**
- **Digitale Katastralmappe (DKM) :** Carte cadastrale numérique avec limites des parcelles
- **Grundstücksdatenbank (GDB) :** Base de données immobilière liant cadastre et registre foncier
- **basemap.at :** Fond de carte ouvert du gouvernement national

| | |
|---|---|
| **Portail Kataster** | https://kataster.bev.gv.at/ |
| **basemap.at** | https://basemap.at/en/ |
| **Tuiles vectorielles** | https://kataster.bev.gv.at/tiles/{kataster|symbole}/{z}/{x}/{y}.pbf |
| **Licence** | CC BY 4.0 |
| **Notes** | Services modernes de tuiles vectorielles disponibles. basemap.at fournit une cartographie gouvernementale ouverte. GDB a ~20 millions de requêtes annuellement. |

### République tchèque (Česká republika)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(EXCELLENT)** |
| **Agence gestionnaire** | ČÚZK (Český úřad zeměměřický a katastrální) |
| **Couverture** | National - 99,34% numérisé en 2025 |

**Données disponibles :**
- **Katastrální mapa :** Carte cadastrale avec limites des parcelles, bâtiments, points géodésiques
- **RUIAN :** Registre d'identification territoriale, adresses et biens immobiliers
- **ZABAGED® :** Base fondamentale de données géographiques

| | |
|---|---|
| **Géoportail** | https://geoportal.cuzk.cz/ |
| **Données ouvertes** | https://data.gov.cz/datasets?keywords=cadastral+parcel |
| **Licence** | CC BY 4.0 |
| **Formats** | SHP, DXF, GML (INSPIRE) |
| **Package R** | CzechData, RCzechia |
| **Notes** | Toutes les données spatiales sont devenues données ouvertes en juillet 2023. Couverture et qualité. Options de formats multiples. |

### Belgique (België/Belgique)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(BON)** |
| **Agence gestionnaire** | SPF Finances - Administration générale de la Documentation patrimoniale |
| **Couverture** | National |

**Données disponibles :**
- **CadGIS :** Plan parcellaire cadastral avec bâtiments et limites de propriété
- **Situation fiscale :** Instantanés annuels (1er janvier) depuis 2018
- **Ensemble de données INSPIRE :** Parcelles cadastrales harmonisées

| | |
|---|---|
| **Visualiseur CadGIS** | https://ccff02.minfin.fgov.be/cadgisweb/ |
| **Portail de téléchargement** | https://finance.belgium.be/en/experts-partners/open-data-patrimony |
| **Formats** | Shapefile, WMS, WFS |
| **Notes** | Carte cadastrale mise à jour en continu. Téléchargement de données ouvertes disponible. Les portails régionaux (Wallonie, Flandre) fournissent des services supplémentaires. |

### Estonie (Eesti)

| | |
|---|---|
| **Statut** | ✅ Données ouvertes **(EXCELLENT)** |
| **Agence gestionnaire** | Maa-amet (Conseil estonien des terres) |
| **Couverture** | National - cadastre entièrement numérique |

**Données disponibles :**
- **Unités cadastrales :** Limites des parcelles avec ID cadastral, adresse, superficie, utilisation du sol
- **Restrictions :** Restrictions et zones cadastrales
- **e-Land Register :** Informations intégrées sur la propriété et les droits

| | |
|---|---|
| **Géoportail** | https://geoportaal.maaamet.ee/eng/ |
| **Requête cadastrale** | https://ky.kataster.ee/ |
| **WMS/WFS** | https://geoportaal.maaamet.ee/eng/services/public-wms-wfs-p346.html |
| **Notes** | Pionnier de l'administration foncière numérique via l'infrastructure X-Road. Services WMS/WFS publics gratuits. Intégration avec les registres de population et fiscaux. |

### Portugal

| | |
|---|---|
| **Statut** | ✅ Données ouvertes (API OGC) **(BON)** |
| **Agence gestionnaire** | DGT (Direção-Geral do Território) |
| **Couverture** | Portugal continental (systèmes séparés pour les Açores et Madère) |

**Données disponibles :**
- **Cadastro Predial :** Cadastre foncier avec limites des parcelles
- **CAOP :** Carte administrative officielle du Portugal
- **Ortoimagens :** Couverture orthophoto

| | |
|---|---|
| **Portail de données** | https://dados.gov.pt/en/datasets/cadastro-predial/ |
| **API OGC** | https://ogcapi.dgterritorio.gov.pt/ |
| **Centre de données** | https://cdd.dgterritorio.gov.pt/ |
| **Licence** | CC BY 4.0 |
| **Notes** | Nouveau régime juridique cadastral (DL 72/2023) modernisant le système. Services API OGC modernes. Conforme HVD (High Value Dataset). |

### Grèce (Ελλάδα)

| | |
|---|---|
| **Statut** | ⚠️ Services INSPIRE disponibles **(MODÉRÉ)** |
| **Agence gestionnaire** | Cadastre hellénique (Ελληνικό Κτηματολόγιο) |
| **Couverture** | Progressive - relevé cadastral en cours à l'échelle nationale |

**Données disponibles :**
- **Parcelles cadastrales :** Parcelles de terrain dans le système « Cadastre opérationnel »
- **Services INSPIRE :** Services conformes WMS/WFS

| | |
|---|---|
| **Portail cadastre** | https://ktimatologio.gr/ |
| **Géoportail** | https://www.ktimanet.gr/geoportal/ |
| **Service WFS** | https://gis.ktimanet.gr/inspire/rest/services/cadastralparcels/ |
| **Notes** | Système mixte - transition des registres fonciers vers le cadastre. Services INSPIRE disponibles pour les zones arpentées. Pas toutes les zones encore couvertes. |

### Suède (Sverige)

| | |
|---|---|
| **Statut** | ⚠️ INSPIRE disponible / Produits sous licence **(MODÉRÉ)** |
| **Agence gestionnaire** | Lantmäteriet |
| **Couverture** | National |

**Données disponibles :**
- **Fastighetsindelning :** Division des propriétés avec limites
- **Registre immobilier :** Informations sur les propriétés et la propriété
- **Ensemble de données INSPIRE :** Téléchargement des parcelles cadastrales

| | |
|---|---|
| **Portail Geodata** | https://www.lantmateriet.se/en/geodata/geodata-portal/ |
| **Produits** | https://www.lantmateriet.se/en/geodata/our-products/product-list/ |
| **Notes** | Plus ancien cadastre d'Europe (fondé en 1628). Téléchargement conforme INSPIRE disponible. De nombreux produits détaillés nécessitent une licence. |

### Lituanie (Lietuva)

| | |
|---|---|
| **Statut** | ⚠️ Services INSPIRE **(MODÉRÉ)** |
| **Agence gestionnaire** | SE Centre of Registers (Registrų centras) |
| **Couverture** | National - 1,9 million de parcelles de terrain |

| | |
|---|---|
| **Géoportail** | https://www.geoportal.lt/geoportal/web/en |
| **Services INSPIRE** | WMS/WFS via géoportail |
| **Notes** | Système unifié cadastre et registre foncier. Services conformes INSPIRE. Base de données nationale centralisée. |

### Turquie (Türkiye)

| | |
|---|---|
| **Statut** | ⚠️ Visualiseur disponible / Téléchargement limité **(MODÉRÉ)** |
| **Agence gestionnaire** | TKGM (Tapu ve Kadastro Genel Müdürlüğü) |
| **Couverture** | National |

**Données disponibles :**
- **TAKBIS :** Système d'information du registre foncier et du cadastre
- **Parsel Sorgu :** Application de requête de parcelle avec export GeoJSON/KML

| | |
|---|---|
| **Portail** | https://www.tkgm.gov.tr/en |
| **Requête de parcelle** | Application mobile TKGM Parsel Sorgu |
| **Notes** | Système numérique moderne (TAKBIS) opérationnel depuis 2012. Requêtes de parcelles individuelles disponibles. Téléchargement en masse non disponible ouvertement. |

---

## Systèmes cadastraux asiatiques additionnels

### Inde

| | |
|---|---|
| **Statut** | ⚠️ En développement / Variation au niveau des États **(LIMITÉ)** |
| **Agence gestionnaire** | DILRMP (Digital India Land Records Modernization Programme) |
| **Couverture** | Plus de 640 000 villages - niveaux de numérisation variables |

**Systèmes clés :**
- **DILRMP :** Programme national de modernisation des registres fonciers
- **Portails des États :** Chaque État maintient des registres fonciers séparés (ex. Bhoomi Karnataka, Bhulekh UP)
- **Intégration RoR :** Record of Rights avec cartes cadastrales

| | |
|---|---|
| **Portail DILRMP** | https://dilrmp.gov.in/ |
| **Notes** | Effort massif de numérisation en cours. La mise en œuvre varie considérablement d'un État à l'autre. Intégration des enregistrements textuels avec les données spatiales en cours. |

### Indonésie

| | |
|---|---|
| **Statut** | ⚠️ En développement **(LIMITÉ)** |
| **Agence gestionnaire** | ATR/BPN (Ministère des Affaires agraires et de l'Aménagement du territoire) |
| **Couverture** | ~126 millions de parcelles, beaucoup non cartographiées |

| | |
|---|---|
| **Portail BHUMI** | https://bhumi.atrbpn.go.id/ |
| **INA-Géoportail** | https://geoportal.big.go.id/ |
| **Notes** | Projet One Map financé par la Banque mondiale en cours. ~30% des parcelles enregistrées. Visualiseur interactif disponible mais téléchargement en masse limité. |

---

## Résumé : Matrice de disponibilité des attributs

| Juridiction | Logements | Superficie | Année constr. | Valeurs | Polygones | Ouvert? | Évaluation |
|-------------|:---------:|:----------:|:-------------:|:-------:|:---------:|:-------:|:----------:|
| Québec | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | **EXCELLENT** |
| Manitoba | ✓ | ~ | ~ | ✓ | ✓ | ✓ | **EXCELLENT** |
| Nouveau-Brunswick | ~ | ~ | ~ | ✓ | ✓ | ✓ | **EXCELLENT** |
| NYC PLUTO | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | **EXCELLENT** |
| Massachusetts | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | **EXCELLENT** |
| Pays-Bas BAG | ✓ | ✓ | ✓ | WOZ | ✓ | ✓ | **EXCELLENT** |
| Danemark BBR | ✓ | ✓ | ✓ | SVUR | ✓ | ✓ | **EXCELLENT** |
| Espagne Catastro | ~ | ~ | ~ | ~ | ✓ | ✓ | **EXCELLENT** |
| République tchèque | ~ | ~ | ~ | ~ | ✓ | ✓ | **EXCELLENT** |
| Estonie | ~ | ~ | ~ | ~ | ✓ | ✓ | **EXCELLENT** |
| Stats Canada ODB | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **EXCELLENT*** |
| Google Open Buildings | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **EXCELLENT*** |
| Microsoft Buildings | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **EXCELLENT*** |
| Colombie-Britannique | ~ | ~ | ~ | Abon. | ✓ | ✓ | **BON** |
| Yukon | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **BON** |
| Texas TxGIO | ~ | ~ | ~ | ✓ | ✓ | ✓ | **BON** |
| Colorado | ~ | ~ | ~ | ✓ | ✓ | ✓ | **BON** |
| Le Cap | ~ | ~ | ~ | Muni | ✓ | ✓ | **BON** |
| Colombie IGAC | ~ | ~ | ~ | ~ | ✓ | ✓ | **BON** |
| Costa Rica SNIT | ✗ | ✗ | ✗ | ✗ | ✓ | WFS | **BON** |
| Italie | ~ | ~ | ~ | ~ | ✓ | ✓ | **BON** |
| Pologne | ~ | ~ | ~ | ~ | ✓ | WFS | **BON** |
| Autriche | ~ | ~ | ~ | ~ | ✓ | ✓ | **BON** |
| Belgique | ~ | ~ | ~ | ~ | ✓ | ✓ | **BON** |
| Portugal | ~ | ~ | ~ | ~ | ✓ | ✓ | **BON** |
| Nouvelle-Écosse | ~ | ~ | ~ | Dem. | ✓ | Part | **MODÉRÉ** |
| R.-U. EPC | ~ | ✓ | ~ | PPD | INSPIRE | Inscr. | **MODÉRÉ** |
| France PCI | MAJIC | MAJIC | MAJIC | DVF | ✓ | Part | **MODÉRÉ** |
| Suisse GWR | ✓ | ✓ | ✓ | ✗ | ✓ | Part | **MODÉRÉ** |
| Finlande | DVV | DVV | DVV | ✗ | ✓ | Part | **MODÉRÉ** |
| Australie NSW | ~ | ~ | ~ | ~ | ✓ | ✓ | **MODÉRÉ** |
| Afrique du Sud | ✗ | ✗ | ✗ | Muni | ✓ | Visu. | **MODÉRÉ** |
| Argentine (Córdoba) | ~ | ~ | ~ | ~ | ✓ | ✓ | **MODÉRÉ** |
| Chili SII | ~ | ~ | ~ | ✓ | Visu. | Visu. | **MODÉRÉ** |
| Grèce | ~ | ~ | ~ | ~ | ✓ | WFS | **MODÉRÉ** |
| Suède | ~ | ~ | ~ | ~ | ✓ | INSPIRE | **MODÉRÉ** |
| Lituanie | ~ | ~ | ~ | ~ | ✓ | WFS | **MODÉRÉ** |
| Turquie | ~ | ~ | ~ | ~ | ✓ | Visu. | **MODÉRÉ** |
| Alberta | ~ | ~ | ~ | ~ | ✓ | Lic. | **LIMITÉ** |
| Saskatchewan | ~ | ~ | ~ | ~ | ✓ | Payant | **LIMITÉ** |
| Î.-P.-É. | ~ | ~ | ~ | ~ | ✓ | Abon. | **LIMITÉ** |
| T.-N.-L. | ~ | ~ | ~ | ~ | ~ | ~ | **LIMITÉ** |
| T.N.-O./Nunavut | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **LIMITÉ** |
| Nouvelle-Zélande | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | **LIMITÉ** |
| Singapour | ✗ | ✗ | ✗ | Trans | Lic. | Part | **LIMITÉ** |
| Japon | ~ | ~ | ~ | ~ | ~ | ~ | **LIMITÉ** |
| Corée du Sud | ~ | ~ | ~ | ~ | ~ | ~ | **LIMITÉ** |
| Rwanda | ✓ | ~ | ~ | ~ | ✓ | ✗ | **LIMITÉ** |
| Kenya | ~ | ~ | ~ | ~ | ~ | ✗ | **LIMITÉ** |
| Maroc | ~ | ~ | ~ | ~ | ~ | ✗ | **LIMITÉ** |
| Nigéria | ✗ | ✗ | ✗ | ✗ | OSM | ✗ | **LIMITÉ** |
| Brésil | ~ | ~ | ~ | Muni | Muni | Muni | **LIMITÉ** |
| Mexique | ~ | ~ | ~ | Muni | Muni | Muni | **LIMITÉ** |
| Pérou | ~ | ~ | ~ | ✗ | Visu. | Visu. | **LIMITÉ** |
| Inde | ~ | ~ | ~ | ~ | État | État | **LIMITÉ** |
| Indonésie | ~ | ~ | ~ | ~ | Visu. | Visu. | **LIMITÉ** |
| ÉAU/Dubaï | ~ | ~ | ~ | ~ | Visu. | Dem. | **LIMITÉ** |
| Ontario MPAC | ✓ | ✓ | ✓ | ✓ | ✓ | Payant | **PAYANT UNIQ.** |

**Légende :** ✓ = Disponible ouvert | ~ = Partiel/variable | ✗ = Non disponible | Nommé = Via registre séparé | Inscr. = Inscription requise | Lic. = Licence requise | Trans = Prix de transaction uniquement | Visu. = Visualiseur en ligne uniquement | Muni = Niveau municipal | OSM = Via OpenStreetMap | Abon. = Abonnement | Dem. = Demande requise | T.-N.-L. = Terre-Neuve-et-Labrador | WFS = Web Feature Service | État = Niveau état/provincial | INSPIRE = Via services INSPIRE

\* Stats Canada ODB, Google et Microsoft fournissent une couverture polygonale mais pas d'attributs de bâtiments (logements, superficie au sol, année de construction)

---

## Recommandations pour l'analyse des transports

### Sources de données prioritaires par région

- **Canada :** Québec (données ouvertes complètes), Manitoba, Nouveau-Brunswick pour la meilleure couverture. ParcelMap BC de Colombie-Britannique pour la géométrie. Contours de bâtiments de Statistique Canada pour les empreintes à l'échelle nationale.

- **États-Unis :** NYC PLUTO, MassGIS, Texas TxGIO, Colorado pour une couverture diversifiée des États

- **Europe :** BAG des Pays-Bas et BBR du Danemark (meilleurs attributs de bâtiments), Catastro d'Espagne (téléchargements INSPIRE), ČÚZK de République tchèque (couverture entièrement ouverte à 99%), Estonie (services WFS), Italie (nouvellement ouvert 2025), GUGiK de Pologne (services WMS nationaux), Autriche (tuiles vectorielles), CadGIS de Belgique (couverture nationale), DGT du Portugal (API OGC), PCI de France pour la géométrie

- **Asie-Pacifique :** Portails des États australiens pour le cadastral, LINZ de Nouvelle-Zélande pour les parcelles, DILRMP de l'Inde (état par état), BPN de l'Indonésie (en développement)

- **Moyen-Orient :** GeoDubai ÉAU/Dubaï (accès visualiseur, demande pour données en masse)

- **Afrique :** Google/Microsoft Open Buildings pour les empreintes, GRID3 pour les étendues d'établissements et la population, Le Cap pour les détails au niveau municipal en Afrique du Sud

- **Amérique latine :** IGAC de Colombie (meilleur cadastre national ouvert), SNIT du Costa Rica (services OGC), province de Córdoba en Argentine (données ouvertes provinciales), Mexico (données ouvertes municipales). Google Open Buildings pour une couverture des empreintes à l'échelle du continent.

### Considérations de conception du schéma

1. **Flexibilité géométrique :** Prendre en charge les géométries polygonales et ponctuelles. Les points sont plus systématiquement disponibles et suffisants pour de nombreux modèles de génération de déplacements.

2. **Champs de valeurs :** Rendre les valeurs d'évaluation nullables. Le Québec, le Manitoba, le Nouveau-Brunswick et certains comtés américains offrent un accès ouvert. Les prix de transaction (PPD du Royaume-Uni, DVF de France) peuvent servir de substituts ailleurs.

3. **Énumération des types de bâtiments :** Créer une correspondance standardisée à partir des codes locaux (BldgClass de NYC, bygningsAnvendelse danois, etc.) vers des catégories communes : résidentiel-unifamilial, résidentiel-multifamilial, commercial, industriel, mixte, institutionnel.

4. **Conversions de superficies :** Stocker toutes les superficies en métrique (m²). Inclure les facteurs de conversion pour les sources impériales. Noter les distinctions entre superficie brute et nette.

5. **Suivi des métadonnées :** Champs essentiels : source_pays, source_région, dernière_mise_à_jour, indicateur_qualité_données (arpenté vs estimé).

### Attributs critiques pour la génération de déplacements

1. **nb_logements** - Générateur principal de déplacements résidentiels
2. **superficie_totale_m2** - Estimation des déplacements commerciaux/bureaux
3. **type_batiment** - Attribution des catégories de taux de déplacements ITE
4. **geometrie_point** - Exigence spatiale minimale
5. **annee_construction** - Analyse de l'âge du parc immobilier, modélisation de l'accessibilité

---

## Liens de téléchargement

### Canada

| Juridiction | URL |
|-------------|-----|
| Québec | https://www.donneesquebec.ca/recherche/dataset/roles-d-evaluation-fonciere-du-quebec |
| Ontario MPAC | https://www.mpac.ca/ (commercial) |
| Colombie-Britannique ParcelMap | https://catalogue.data.gov.bc.ca/ |
| BC Assessment | https://www.bcassessment.ca/ |
| Alberta SPIN2 | https://spin.alt.alberta.ca/ |
| Alberta GeoDiscover | https://geodiscover.alberta.ca/ |
| Saskatchewan ISC | https://www.saskregistries.ca/mapsandphotos/gisdata |
| Saskatchewan GeoHub | https://geohub.saskatchewan.ca/ |
| Manitoba | https://geoportal.gov.mb.ca/ |
| Nouveau-Brunswick GeoNB | https://geonb.snb.ca/ |
| Nouvelle-Écosse GeoNOVA | https://geonova.novascotia.ca/geodata |
| Nouvelle-Écosse PVSC | https://www.pvsc.ca/ |
| Î.-P.-É. GeoLinc | https://www.princeedwardisland.ca/en/topic/land-inventory-services |
| Î.-P.-É. Données ouvertes | https://data.princeedwardisland.ca/ |
| Terre-Neuve | https://opendata.gov.nl.ca/ |
| Yukon GeoYukon | https://open.yukon.ca/ |
| T.N.-O./Nunavut Terres du Canada | https://open.canada.ca/ (rechercher cadastral) |
| Stats Canada ODB v3.0 | https://www150.statcan.gc.ca/n1/pub/34-26-0001/342600012018001-fra.htm |
| Microsoft Bâtiments canadiens | https://github.com/microsoft/CanadianBuildingFootprints |

### États-Unis

| Juridiction | URL |
|-------------|-----|
| NYC PLUTO | https://www.nyc.gov/site/planning/data-maps/open-data.page |
| Massachusetts | https://www.mass.gov/info-details/massgis-data-property-tax-parcels |
| Texas | https://data.tnris.org/ |
| Colorado | https://geodata.colorado.gov/ |
| USA Data.gov | https://catalog.data.gov/dataset?tags=parcels |

### Europe

| Juridiction | URL |
|-------------|-----|
| Pays-Bas BAG | https://www.kadaster.nl/zakelijk/producten/adressen-en-gebouwen |
| Pays-Bas 3DBAG | https://3dbag.nl/ |
| Danemark BBR | https://datafordeler.dk/ |
| Royaume-Uni EPC | https://epc.opendatacommunities.org/ |
| Royaume-Uni INSPIRE | https://use-land-property-data.service.gov.uk/datasets/inspire/download |
| Royaume-Uni Land Registry | https://landregistry.data.gov.uk/ |
| France PCI | https://cadastre.data.gouv.fr/ |
| France DVF | https://cadastre.data.gouv.fr/dvf |
| Suisse | https://www.housing-stat.ch/ et https://opendata.swiss |
| Finlande | https://www.maanmittauslaitos.fi/en/e-services/mapsite |
| Espagne Catastro INSPIRE | https://www.catastro.hacienda.gob.es/webinspire/index.html |
| Espagne Sede Electrónica | https://www.sedecatastro.gob.es/ |
| Italie Agenzia Entrate | https://www.agenziaentrate.gov.it/portale/download-massivo-cartografia-catastale |
| Italie WFS | https://wfs.cartografia.agenziaentrate.gov.it/inspire/wfs/owfs01.php |
| Pologne Géoportail | https://www.geoportal.gov.pl/en/ |
| Pologne WMS | https://integracja.gugik.gov.pl/cgi-bin/KrajowaIntegracjaEwidencjiGruntow |
| Autriche Kataster | https://kataster.bev.gv.at/ |
| Autriche basemap.at | https://basemap.at/en/ |
| République tchèque Géoportail | https://geoportal.cuzk.cz/ |
| République tchèque Données ouvertes | https://data.gov.cz/datasets?keywords=cadastral+parcel |
| Belgique CadGIS | https://finance.belgium.be/en/experts-partners/open-data-patrimony |
| Belgique WFS | https://ccff02.minfin.fgov.be/cadgisweb/ |
| Estonie Géoportail | https://geoportaal.maaamet.ee/eng/ |
| Estonie Requête cadastrale | https://ky.kataster.ee/ |
| Portugal DGT | https://www.dgterritorio.gov.pt/dados-abertos |
| Portugal OGC API | https://ogcapi.dgterritorio.gov.pt/ |
| Grèce Cadastre | https://ktimatologio.gr/ |
| Grèce Géoportail | https://www.ktimanet.gr/geoportal/ |
| Suède Lantmäteriet | https://www.lantmateriet.se/en/geodata/geodata-portal/ |
| Lituanie Géoportail | https://www.geoportal.lt/geoportal/web/en |
| Turquie TKGM | https://www.tkgm.gov.tr/en |

### Asie-Pacifique

| Juridiction | URL |
|-------------|-----|
| Australie NSW | https://data.nsw.gov.au/ |
| Nouvelle-Zélande | https://data.linz.govt.nz/ |
| Singapour | https://data.gov.sg/ |
| Inde DILRMP | https://dilrmp.gov.in/ |
| Indonésie BHUMI | https://bhumi.atrbpn.go.id/ |
| Indonésie Géoportail | https://geoportal.big.go.id/ |

### Moyen-Orient

| Juridiction | URL |
|-------------|-----|
| ÉAU/Dubaï GeoDubai | https://geodubai.dm.gov.ae/ |
| Dubaï Land Department | https://dubailand.gov.ae/en/open-data/ |

### Afrique et mondial

| Juridiction | URL |
|-------------|-----|
| Afrique du Sud CSG | http://csg.drdlr.gov.za/ |
| Le Cap Données ouvertes | https://odp-cctegis.opendata.arcgis.com/ |
| Rwanda Portail foncier | https://landinformation.lands.rw/ |
| Google Open Buildings | https://sites.research.google/gr/open-buildings/ |
| Microsoft Buildings | https://github.com/microsoft/GlobalMLBuildingFootprints |
| VIDA Jeu de données combiné | https://source.coop/vida/google-microsoft-open-buildings |
| GRID3 Data Hub | https://data.grid3.org/ |
| Africa GeoPortal | https://www.africageoportal.com/ |

### Amérique latine

| Juridiction | URL |
|-------------|-----|
| Brésil IBGE | https://www.ibge.gov.br/ |
| Brésil Geobr (package R) | https://ipeagit.github.io/geobr/ |
| Mexique INEGI | https://www.inegi.org.mx/datosabiertos/ |
| Mexico CDMX | https://sig.cdmx.gob.mx/datos/descarga |
| Colombie IGAC Géoportail | https://geoportal.igac.gov.co/ |
| Colombie en Mapas | https://www.colombiaenmapas.gov.co/ |
| Argentine IDERA | https://www.idera.gob.ar/ |
| Argentine Buenos Aires ARBA | https://geo.arba.gov.ar/ |
| Argentine Córdoba IDECOR | https://www.idecor.gob.ar/ |
| Chili SII | https://www.sii.cl/ |
| Chili IDE MBN | https://idembn.bienes.cl/ |
| Chili Géoportail | https://www.geoportal.cl/ |
| Pérou GEO LLAQTA | https://catastro.cofopri.gob.pe/geollaqta/ |
| Pérou SICAR (Rural) | https://georural.midagri.gob.pe/sicar/ |
| Pérou IDEP | https://www.geoidep.gob.pe/ |
| Costa Rica SNIT | https://www.snitcr.go.cr/ |

---

## Annexe : Traductions des noms de champs

Traductions des attributs clés pour les sources de données non anglophones :

### Québec (français)

| Champ français | Équivalent anglais | Notes |
|----------------|-------------------|-------|
| nombre de logements | num_dwellings | Nombre d'unités de logement |
| aire des étages | floor_area | Superficie totale des planchers (m²) |
| année de construction | year_built | Année de construction |
| valeur du terrain | land_value | Valeur d'évaluation du terrain |
| valeur du bâtiment | building_value | Valeur d'évaluation du bâtiment |
| matricule | parcel_id | Identifiant unique de la propriété |

### Pays-Bas BAG (néerlandais)

| Champ néerlandais | Équivalent anglais | Notes |
|-------------------|-------------------|-------|
| bouwjaar | year_built | Année de construction |
| oppervlakte | floor_area | Superficie (m²) |
| gebruiksdoel | building_use | Catégorie d'utilisation prévue |
| pand | building | Enregistrement de bâtiment |
| verblijfsobject | dwelling | Unité de logement/résidence |
| nummeraanduiding | address | Désignation d'adresse |

### Danemark BBR (danois)

| Champ danois | Équivalent anglais | Notes |
|--------------|-------------------|-------|
| bygningsår | year_built | Année de construction |
| samletBygningsareal | total_floor_area | Superficie totale du bâtiment (m²) |
| antalEtager | num_stories | Nombre d'étages |
| bygningsAnvendelse | building_use | Code d'utilisation |
| ydervæggensMateriale | wall_material | Matériau des murs extérieurs |
| tagdækningsmateriale | roof_material | Matériau de couverture du toit |

### France (français)

| Champ français | Équivalent anglais | Notes |
|----------------|-------------------|-------|
| parcelle | parcel | Parcelle de terrain |
| bâtiment | building | Bâtiment |
| surface | area | Superficie |
| valeur foncière | property_value | Valeur de transaction immobilière |
| date mutation | transaction_date | Date de vente/transfert |

### Suisse GWR (allemand)

| Champ allemand | Équivalent anglais | Notes |
|----------------|-------------------|-------|
| Baujahr | year_built | Année de construction |
| Gebäude | building | Bâtiment |
| Wohnung | dwelling | Unité de logement |
| Heizungsart | heating_type | Type de système de chauffage |
| Koordinaten | coordinates | Coordonnées de localisation |

### Finlande (finnois)

| Champ finnois | Équivalent anglais | Notes |
|---------------|-------------------|-------|
| kiinteistö | property | Propriété immobilière |
| rakennus | building | Bâtiment |
| rakennusvuosi | year_built | Année de construction |
| kerrosala | floor_area | Superficie |
| huoneisto | apartment | Appartement/logement |

### Amérique latine (espagnol/portugais)

| Champ espagnol/portugais | Équivalent anglais | Notes |
|--------------------------|-------------------|-------|
| predio | parcel/property | Parcelle de terrain |
| parcela | parcel | Parcelle de terrain |
| lote | lot | Lot à bâtir |
| manzana | block | Îlot urbain |
| avalúo | assessment | Évaluation de la propriété |
| superficie | area | Superficie (m²) |
| área construida | built_area | Superficie construite |
| uso del suelo | land_use | Classification de l'utilisation du sol |
| número catastral | cadastral_id | Identifiant cadastral |
| matrícula | registration_id | Numéro d'immatriculation de la propriété |
| propietario | owner | Propriétaire |
| año de construcción | year_built | Année de construction |
| valor catastral | cadastral_value | Valeur cadastrale/évaluée |
| zona | zone | Zone/district |
| departamento | department/province | Division administrative |
| municipio | municipality | Division municipale |

### Espagne (espagnol - Catastro)

| Champ espagnol | Équivalent anglais | Notes |
|----------------|-------------------|-------|
| referencia catastral | cadastral_reference | Identifiant unique de 20 caractères |
| parcela catastral | cadastral_parcel | Polygone de parcelle cadastrale |
| edificio | building | Empreinte de bâtiment |
| construcción | construction | Partie/volume de bâtiment |
| dirección | address | Adresse |
| superficie construida | built_area | Superficie construite |
| uso | use | Catégorie d'utilisation du bâtiment |

### Italie (italien - Catasto)

| Champ italien | Équivalent anglais | Notes |
|---------------|-------------------|-------|
| particella | parcel | Parcelle cadastrale |
| foglio | sheet | Feuille de carte cadastrale |
| comune | municipality | Code municipal |
| sezione | section | Section cadastrale |
| superficie | area | Superficie |
| categoria | category | Catégorie de bâtiment |
| rendita catastale | cadastral_income | Valeur locative estimée |

### Pologne (polonais - Kataster)

| Champ polonais | Équivalent anglais | Notes |
|----------------|-------------------|-------|
| działka | parcel | Parcelle de terrain |
| budynek | building | Bâtiment |
| obręb | precinct | Circonscription cadastrale |
| gmina | commune | Unité municipale |
| powiat | county | Comté/district |
| powierzchnia | area | Superficie |
| numer ewidencyjny | register_id | Numéro d'enregistrement |

### République tchèque (tchèque - Katastr)

| Champ tchèque | Équivalent anglais | Notes |
|---------------|-------------------|-------|
| parcela | parcel | Parcelle de terrain |
| budova | building | Bâtiment |
| katastrální území | cadastral_territory | Territoire cadastral |
| číslo parcely | parcel_number | Identifiant de parcelle |
| výměra | area | Superficie |
| druh pozemku | land_type | Type d'utilisation du sol |

### Estonie (estonien - Kataster)

| Champ estonien | Équivalent anglais | Notes |
|----------------|-------------------|-------|
| katastriüksus | cadastral_unit | Parcelle cadastrale |
| piiripunkt | boundary_point | Point de délimitation |
| pindala | area | Superficie |
| sihtotstarve | intended_use | Désignation d'utilisation du sol |
| aadress | address | Adresse de la propriété |
| tunnus | identifier | ID cadastral |

### Portugal (portugais - Cadastro)

| Champ portugais | Équivalent anglais | Notes |
|-----------------|-------------------|-------|
| prédio | property | Propriété immobilière |
| parcela cadastral | cadastral_parcel | Parcelle cadastrale |
| área | area | Superficie |
| NIC | cadastral_id | Numéro d'inscription cadastrale |
| limite | boundary | Limite de propriété |
| secção cadastral | cadastral_section | Section cadastrale |

### Grèce (grec - Κτηματολόγιο)

| Champ grec | Équivalent anglais | Notes |
|------------|-------------------|-------|
| γεωτεμάχιο (geotemachio) | parcel | Parcelle de terrain |
| αριθμός κτηματολογίου | cadastral_number | ID cadastral |
| εμβαδόν (emvadon) | area | Superficie |
| χρήση (chrisi) | use | Utilisation du sol |

### Turquie (turc - Tapu Kadastro)

| Champ turc | Équivalent anglais | Notes |
|------------|-------------------|-------|
| parsel | parcel | Parcelle de terrain |
| ada | block | Îlot urbain |
| tapu | title_deed | Titre de propriété |
| alan | area | Superficie |
| nitelik | property_type | Classification de la propriété |
| il/ilçe | province/district | Division administrative |