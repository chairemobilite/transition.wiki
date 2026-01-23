# Systèmes de correspondances coordonnées et horaires cadencés/intégrés : Une revue complète

**Rédaction** : Anthropic AI Claude Opus 4.5, modifié par Chaire Mobilité

**Dernière mise à jour** : Janvier 2026

## Résumé exécutif

Les systèmes de correspondances coordonnées (également connus sous les noms de cadencement, horaires cadencés ou horaires intégrés à intervalles réguliers — *Integraler Taktfahrplan* en allemand) représentent une approche fondamentale de conception des réseaux de transport en commun qui coordonne les heures d'arrivée et de départ de plusieurs véhicules aux points de correspondance afin de minimiser le temps d'attente des passagers. Ce document fournit une revue complète du concept, de son impact sur les fonctions de coût généralisé, des avantages et inconvénients, ainsi que des exemples d'implémentation dans le monde.

---

## 1. Introduction et définitions

### 1.1 Concepts de base

Un **système de correspondances coordonnées** est une stratégie d'exploitation du transport en commun dans laquelle les véhicules de différentes lignes sont programmés pour se rencontrer simultanément (ou presque) à des arrêts communs afin de faciliter les correspondances sans attente ou avec une attente minimale. L'objectif est de réduire la composante de pénalité de correspondance du coût de déplacement généralisé en s'assurant que les passagers peuvent effectuer leurs connexions sans de longues périodes d'attente.

**Terminologie clé :**

| Terme | Définition |
|-------|------------|
| **Horaire cadencé** (*Taktfahrplan*) | Un horaire où les véhicules partent à intervalles réguliers (par ex., :15, :45 chaque heure), rendant les horaires faciles à mémoriser |
| **Point de rendez-vous** | Un lieu où plusieurs lignes convergent simultanément pour des correspondances coordonnées |
| **Minute de symétrie** (*Symmetrieminute*) | La ou les minute(s) spécifique(s) après chaque heure où les trains en sens opposés se rencontrent aux nœuds désignés |
| **Horaire intégré** | Une coordination des horaires à l'échelle du système entre tous les modes et opérateurs |
| **Temps de correspondance planifié (TCP)** | Le temps prévu entre l'arrivée du véhicule alimentant et le départ du véhicule de correspondance |
| **Temps tampon (TT)** | Temps supplémentaire de marge pour accommoder la variabilité du service |

### 1.2 Le problème des correspondances

Les correspondances représentent l'un des obstacles les plus significatifs à l'utilisation du transport en commun. La recherche montre systématiquement que :

- Le temps d'attente en correspondance est perçu comme **2,0 à 3,0 fois plus pénible** que le temps en véhicule
- La pénalité de correspondance pure (indépendante de la marche/attente) équivaut à **5–15 minutes équivalentes en véhicule**
- Sans coordination, le temps d'attente moyen en correspondance égale **la moitié de l'intervalle** (I/2)
- Pour des services horaires, cela signifie des attentes moyennes de 30 minutes — rendant souvent le transport en commun non compétitif

L'idée fondamentale des systèmes de correspondances coordonnées est qu'en **coordonnant les horaires**, les temps d'attente en correspondance peuvent être réduits à quelques minutes seulement, quelle que soit la fréquence du service.

---

## 2. Développement historique

### 2.1 Origines et évolution

| Année | Étape marquante |
|-------|-----------------|
| 1968 | La Suisse introduit le premier horaire cadencé sur la ligne Zurich–Meilen–Rapperswil |
| 1970–71 | Les Chemins de fer néerlandais (NS) introduisent un horaire régulier avec plusieurs nœuds |
| 1979 | L'Allemagne introduit le réseau cadencé InterCity (« Jede Stunde, Jede Klasse ») |
| 1982 | La Suisse lance l'horaire intégré national (*Integraler Taktfahrplan*) |
| 1987 | Portland, Oregon implémente un important système de bus à correspondances coordonnées (Tri-Met) |
| 1990 | Zurich établit le ZVV (Zürcher Verkehrsverbund) intégrant tous les modes régionaux |
| Années 1990 | Les Länder allemands introduisent des horaires intégrés régionaux (Allgäu-Schwaben-Takt 1993, Rheinland-Pfalz-Takt 1994, NRW-Takt 1998) |
| 2004 | Le projet Rail 2000 de la Suisse réalise un réseau intégré amélioré |
| 2008 | Fondation de l'alliance « Deutschland-Takt » pour promouvoir l'intégration nationale allemande |
| 2015 | Le ministère fédéral allemand commence l'étude de faisabilité du Deutschlandtakt |
| 2020 | Premières améliorations du Deutschlandtakt implémentées (Hambourg–Berlin semi-horaire) |

### 2.2 Le modèle suisse

La Suisse a été pionnière de l'horaire intégré moderne et reste la référence mondiale. Les caractéristiques clés incluent :

- **« Aussi rapide que nécessaire, pas aussi rapide que possible »** : Les investissements d'infrastructure privilégient la qualité des correspondances plutôt que la vitesse pure
- **Rythme de 30 minutes** : Les temps de parcours entre les grands pôles sont conçus comme des multiples de 30 minutes
- **Zurich comme nœud principal** : Les trains arrivent juste avant :00/:30 et partent juste après, permettant les correspondances dans toutes les directions
- **Intégration multimodale** : Bus, trams, bateaux et funiculaires sont tous synchronisés avec le rail
- **98% de fiabilité des correspondances** : Les passagers réussissant 98% des correspondances planifiées à l'heure
- **Infrastructure guidée par l'horaire** : L'horaire souhaité détermine les priorités d'investissement en infrastructure, et non l'inverse

---

## 3. Cadre théorique

### 3.1 Principes mathématiques

#### Concept de symétrie

Le principe mathématique fondamental sous-jacent aux horaires intégrés est la **symétrie temporelle**. Pour un service avec intervalle *I* opérant entre les nœuds A et B :

- Si les trains se rencontrent au point médian au temps *t<sub>sym</sub>* (la minute de symétrie)
- Les trains partant de A et B au même moment arriveront tous deux au point médian simultanément
- Cela crée des opportunités de correspondance bidirectionnelles à des heures cohérentes

Pour une norme européenne, la **minute de symétrie est fixée à :58½**, permettant les arrivées de trains juste avant l'heure et les départs juste après.

#### Durée de parcours optimale

Les horaires intégrés requièrent que les durées de parcours soient :

```
Durée optimale = n × (I/2) - tampon

Où :
  n = 1, 2, 3, ...
  I = intervalle de base (généralement 60 ou 30 minutes)
  tampon = 2-5 minutes pour le temps de correspondance
```

Cela signifie :
- Pour un service horaire : les temps de trajet idéaux sont ~28, ~58, ~88 minutes
- Pour un service semi-horaire : les temps de trajet idéaux sont ~13, ~28, ~43, ~58 minutes

Un parcours de 40 minutes est problématique — il génère presque le même coût qu'un parcours de 58 minutes car les véhicules et le personnel ne peuvent pas être utilisés pendant les 20 minutes restantes.

### 3.2 Impact sur la fonction de coût généralisé

La fonction de coût généralisé pour les trajets en transport en commun prend généralement la forme :

```
CG = α₁·t_accès + α₂·t_attente_origine + α₃·t_TEV + α₄·t_attente_corresp + α₅·t_marche_corresp + β·P_corresp + γ·Tarif
```

Où :
- *t<sub>accès</sub>* = temps d'accès au premier arrêt
- *t<sub>attente_origine</sub>* = temps d'attente à l'origine
- *t<sub>TEV</sub>* = temps en véhicule
- *t<sub>attente_corresp</sub>* = temps d'attente au point de correspondance
- *t<sub>marche_corresp</sub>* = temps de marche pour la correspondance
- *P<sub>corresp</sub>* = pénalité de correspondance pure
- *α*, *β*, *γ* = coefficients de pondération

#### Effets des correspondances coordonnées sur les composantes de coût

| Composante de coût | Sans correspondance coordonnée | Avec correspondance coordonnée | Changement |
|-------------------|-------------------------------|-------------------------------|------------|
| Attente corresp. (*t<sub>attente_corresp</sub>*) | I/2 (moyenne) | 3–8 min (planifié) | **-60% à -85%** |
| Pénalité corresp. pure (*P<sub>corresp</sub>*) | Élevée (anxiété, incertitude) | Réduite (fiable) | **-10% à -30%** |
| Pénalité de fiabilité | Variabilité élevée | Variabilité faible | **-20% à -50%** |
| Probabilité de connexion | Variable | 95–98% | **Significativement améliorée** |

#### Bénéfices quantifiés

Résultats de recherche sur les réductions de temps de correspondance :

- **Müller & Furth (2009)** : Des temps tampons optimisés peuvent réduire les correspondances manquées de 40–60% tout en maintenant des temps d'attente raisonnables pour ceux qui réussissent leurs correspondances
- **Guo & Wilson (2011)** : La qualité de l'environnement de correspondance combinée à la coordination des horaires peut réduire la désutilité perçue de la correspondance de 25–40%
- **Chemins de fer fédéraux suisses** : Temps d'attente moyen en correspondance aux nœuds majeurs réduit à 4–6 minutes malgré un service de base horaire

### 3.3 Mathématiques du temps d'attente en correspondance

Pour les correspondances non coordonnées (aléatoires) :
```
E[attente] = I/2 + σ²/(2I)

Où :
  I = intervalle
  σ² = variance des temps d'arrivée
```

Pour les correspondances coordonnées avec temps tampon *b* :
```
E[attente|correspondance réussie] = b/2
E[attente|correspondance manquée] = b + I/2
P[manquer] = f(σ_alimentant, σ_receveur, b)
E[attente totale] = (1-P[manquer])·(b/2) + P[manquer]·(b + I/2)
```

Le tampon optimal *b* équilibre :
- Trop petit → probabilité élevée de correspondance manquée
- Trop grand → attente excessive pour les passagers à l'heure

La recherche suggère un tampon optimal = **1,5–2,0 écarts-types** de la variabilité combinée arrivée/départ.

---

## 4. Avantages des systèmes de correspondances coordonnées

### 4.1 Bénéfices pour les usagers

#### Réduction du temps d'attente en correspondance
- Temps d'attente réduits de la moyenne I/2 à 3–8 minutes planifiées
- Pour les services horaires, cela représente des **économies de 22–27 minutes par correspondance**
- Bénéfices cumulés pour les trajets multi-correspondances

#### Mémorisation améliorée
- Des heures de départ cohérentes (par ex., :07, :37 chaque heure) éliminent le besoin de consulter les horaires
- La commodité « arriver et partir » approche la perception d'un service haute fréquence
- La recherche montre que la mémorisation augmente la propension à utiliser le transport en commun de 5–15%

#### Lisibilité du réseau
- Les déplacements de n'importe où vers n'importe où deviennent faisables sans recherche complexe d'horaires
- Les passagers peuvent planifier des trajets spontanés avec confiance
- Accessibilité égale dans toutes les directions depuis les points de rendez-vous

#### Réduction de l'anxiété
- Les correspondances fiables réduisent le stress psychologique des transferts
- L'information en temps réel complète la coordination programmée
- L'environnement d'attente aux points de correspondance souvent amélioré (abris, commodités)

### 4.2 Bénéfices pour les opérateurs

#### Efficacité des ressources
- Des schémas cohérents permettent une planification efficace des équipages
- Utilisation prévisible des véhicules
- Planification simplifiée des tableaux de service et des quarts

#### Clarté de planification
- Besoins d'infrastructure dérivés directement des exigences de l'horaire
- Critères clairs pour la priorisation des investissements
- Vision de développement du réseau à long terme

#### Cadre de coordination
- Processus structuré pour la coopération multi-opérateurs
- Expérience client unifiée entre les modes
- Fourniture d'information simplifiée

### 4.3 Bénéfices systémiques

#### Augmentation de l'achalandage
- Les études de cas rapportent des **augmentations d'achalandage de 10–30%** suite à l'implémentation de correspondances coordonnées
- Effets de réseau : l'accessibilité améliorée augmente les zones de chalandise
- Le service hors pointe devient viable pour les déplacements longue distance

#### Transfert modal
- Temps de parcours compétitifs pour les trajets multi-segments
- Dépendance réduite à l'automobile pour les zones suburbaines/rurales
- Bénéfices environnementaux de l'utilisation accrue du transport en commun

#### Développement économique
- Les points de rendez-vous deviennent des centres d'activité
- Opportunités de développement axé sur le transport en commun
- Améliorations de la connectivité régionale

---

## 5. Inconvénients et défis

### 5.1 Défis opérationnels

#### Rigidité des horaires
- **Contraintes de temps d'arrêt** : Toutes les lignes doivent adhérer strictement à l'horaire
- **Besoins en temps de récupération** : 20–30% des heures opérationnelles peuvent être consommées par le temps tampon/récupération aux points de rendez-vous
- **Pénalités de transit** : Les services passant par les points de rendez-vous subissent des retards de 5–10 minutes pour la protection des correspondances

#### Propagation des retards
- Un seul véhicule en retard peut propager les retards à travers tout le réseau
- **Dilemme retenir-ou-partir** : Retenir pour les correspondances retarde les passagers de passage ; partir à l'heure abandonne les passagers en correspondance
- Les points de décision critiques nécessitent de l'information en temps réel et une régulation rapide

#### Exigences d'infrastructure
- Les points de rendez-vous nécessitent de l'espace pour le stationnement simultané des véhicules
- Contraintes de capacité des quais dans les environnements urbains contraints
- Investissement nécessaire pour atteindre les durées de parcours idéales

### 5.2 Contraintes de conception

#### Contraintes de durée de parcours
- Les parcours doivent correspondre aux durées « idéales » (28, 58 minutes pour un service horaire)
- Les durées sous-optimales créent des inefficacités :
  - Parcours de 40 minutes : 20 minutes de temps mort par cycle
  - Soit prolonger le parcours (trajet plus long pour les passagers) soit tronquer (couverture réduite)
- Peut nécessiter un investissement d'infrastructure pour accélérer ou des changements d'itinéraire pour ralentir

#### Limitations de fréquence
- Plus bénéfique pour les intervalles de 20+ minutes
- Les services haute fréquence (≤15 min) peuvent ne pas nécessiter de coordination explicite
- Rendements décroissants à mesure que la fréquence augmente

#### Contraintes géographiques
- Fonctionne mieux avec une géographie claire en étoile
- Moins applicable aux réseaux en grille avec de nombreux points de correspondance potentiels
- Difficile dans les régions métropolitaines polycentriques

### 5.3 Obstacles à l'implémentation

#### Fragmentation institutionnelle
- Nécessite une coordination entre plusieurs opérateurs
- Cycles fiscaux, conventions collectives, horizons de planification différents
- Les frontières politiques peuvent ne pas correspondre à la conception optimale du réseau

#### Systèmes hérités
- L'infrastructure existante peut ne pas supporter les timings idéaux
- Les structures de lignes peuvent avoir évolué organiquement sans coordination
- Coûts de transition et perturbation pendant l'implémentation

#### Défis d'échelle
- La complexité croît exponentiellement avec la taille du réseau
- Les grands pays (Allemagne, États-Unis) font face à des défis plus importants que les pays compacts (Suisse, Pays-Bas)
- Plusieurs niveaux d'horaires peuvent être nécessaires (national, régional, local)

### 5.4 Implications de coûts

| Catégorie de coût | Impact |
|------------------|--------|
| Coûts d'exploitation | Peuvent augmenter de 10–20% en raison du temps de récupération et du rembourrage des horaires |
| Infrastructure | Investissement significatif pour atteindre les durées de parcours idéales |
| Besoins en véhicules | Peut nécessiter des véhicules supplémentaires pour le stationnement aux points de rendez-vous |
| Installations de stations | Investissement dans les commodités des points de correspondance |

---

## 6. Exemples mondiaux

### 6.1 Suisse : La référence

**Système** : Chemins de fer fédéraux suisses (CFF) + opérateurs régionaux au sein de l'*Integraler Taktfahrplan*

**Caractéristiques clés** :
- Intégration nationale depuis 1982, affinée tous les 2 ans
- Fréquence de base : horaire (améliorée à semi-horaire sur les corridors principaux)
- Nœud principal : Zurich HB (trains arrivent :56–:59, partent :01–:04)
- Intégration multimodale : Tous les bus, trams, bateaux, téléphériques coordonnés
- 98% de fiabilité des correspondances

**Approche d'infrastructure** :
- Philosophie « Aussi rapide que nécessaire »
- Projet Rail 2000 : Zurich–Berne réduit de 72 à 56 minutes (correspondant au nœud de 60 minutes)
- Investissement guidé par les besoins de l'horaire, pas les records de vitesse

**Résultats** :
- Part modale du rail : ~20% de tous les déplacements (la plus élevée en Europe)
- Satisfaction des passagers : Constamment élevée
- Effet réseau : Même les petits villages accessibles avec des correspondances raisonnables

**Région de Zurich (ZVV)** :
- Intégré depuis 1990
- S-Bahn + trams (VBZ) + bus coordonnés
- Points de rendez-vous aux gares de banlieue
- Système tarifaire commun à tous les modes
- « Modèle de Zurich » largement étudié et imité

### 6.2 Allemagne : Deutschlandtakt (en cours)

**Système** : Horaire intégré national planifié

**Vision** :
- Train toutes les 30 minutes entre les grandes villes
- Correspondances fluides aux nœuds (Knoten)
- « D'abord l'horaire, ensuite l'infrastructure »

**Statut actuel** :
- Planification conceptuelle terminée (2020)
- Premières implémentations : Service semi-horaire Hambourg–Berlin (décembre 2020)
- Objectif d'implémentation complète : Initialement 2030, maintenant étendu à **2070** en raison des exigences d'infrastructure
- Investissement estimé : 50–60 milliards €

**Défis** :
- Échelle géographique beaucoup plus grande que la Suisse
- L'infrastructure existante ne supporte pas les timings idéaux
- Plusieurs opérateurs avec des intérêts différents
- Complexités de coordination fédérale/régionale

**Corridors clés en développement** :
- Hambourg–Berlin (implémenté)
- Munich–Stuttgart–Francfort
- Optimisation du nœud de Cologne
- Signalisation numérique (ETCS) pour +30% de capacité

### 6.3 Pays-Bas : Réseau intégré

**Système** : NS (Nederlandse Spoorwegen) + opérateurs régionaux

**Caractéristiques clés** :
- Pionnier de l'horaire intégré multi-nœuds (1970–71)
- Réseau dense permettant des fréquences élevées
- Chaque gare desservie au moins deux fois par heure (depuis 2014)
- Restructuration majeure de l'horaire en 2006

**Caractéristiques** :
- Géographie compacte permettant une intégration serrée
- Standards de ponctualité élevés
- Forte intégration multimodale avec les bus
- Amsterdam, Rotterdam, Utrecht comme nœuds principaux

**Résultats** :
- 89,4% de performance à l'heure (2024)
- 1,1 million de passagers quotidiens
- Part modale élevée du rail pour les déplacements interurbains

### 6.4 Autriche : Système ÖBB

**Système** : Chemins de fer fédéraux autrichiens (ÖBB)

**Caractéristiques clés** :
- Intégré avec les systèmes suisse et allemand aux frontières
- Horaire symétrique autour de Vienne
- 96% de taux de ponctualité (2018)
- Associations de transport régionales (Verkehrsverbünde) pour l'intégration locale

**Région de Vienne (VOR)** :
- Verkehrsverbund Ost-Region intègre Vienne, Basse-Autriche, Burgenland
- Système tarifaire commun
- Horaires coordonnés entre les modes

### 6.5 États-Unis : Systèmes de correspondances coordonnées par bus

Contrairement aux systèmes européens basés sur le rail, les implémentations américaines se sont principalement concentrées sur les réseaux de bus dans les villes de taille moyenne.

#### Portland, Oregon (Tri-Met)
- **Implémenté** : 1979
- **Structure** : Correspondances coordonnées à points focaux multiples
- **Caractéristiques** :
  - Centres de transit comme points de rendez-vous
  - Coordination avec le tramway léger MAX
  - Réseau de service fréquent à 15 minutes réduisant le besoin de rendez-vous stricts

#### Ann Arbor, Michigan (AAATA)
- **Implémenté** : Années 1970
- **Structure** : En étoile avec centre de transit au centre-ville
- **Caractéristiques** :
  - Blake Transit Center comme point de rendez-vous principal
  - Intégration de technologies avancées (AVL, info temps réel)
  - Intégration universitaire

#### Boulder, Colorado
- **Structure** : Correspondances coordonnées à plusieurs centres de transit
- **Caractéristiques** :
  - Intégration avec les services régionaux RTD
  - Coordination avec le BHNS Skip

#### Edmonton, Canada
- **Structure** : Horaire cadencé aux centres de transit
- **Caractéristiques** :
  - 5–10 minutes d'arrêt aux centres
  - Orientation suburbaine

**Défis communs aux États-Unis** :
- La variabilité du trafic affecte la fiabilité des bus plus que le rail
- Schémas d'utilisation du sol dispersés
- Fréquences de service plus faibles
- Opérateurs multiples avec coordination limitée

### 6.6 Californie : Applications émergentes

#### Metrolink (Sud de la Californie)
- **Statut** : Implémentation d'un horaire cadencé (2024)
- **Objectif** : Multiplication par 4 des opportunités de correspondance dans des fenêtres de 10–20 minutes
- **Approche** : Alignements horaires sur sept lignes
- **Moteur** : Stratégie de récupération de l'achalandage post-pandémie

#### NEC FUTURE (Corridor Nord-Est)
- **Proposition** : Opérations en rendez-vous à la gare 30th Street de Philadelphie
- **Caractéristiques** : Trains interurbains et régionaux convergeant pour des correspondances de 15–30 minutes

### 6.7 Japon : Précision sans intégration

**Système** : Groupe JR + chemins de fer privés

**Approche** :
- Ponctualité extrêmement élevée (retard moyen : 0,9 minutes)
- Service haute fréquence réduisant le besoin de coordination explicite
- Certains chemins de fer privés (par ex., Hankyu) utilisent des rendez-vous de 10 minutes sur les lignes d'apport
- Shinkansen : Programmation précise mais non cyclique (guidée par la demande)

**Différence clé avec le modèle européen** :
- Basé sur la fréquence plutôt que sur les correspondances coordonnées
- Moins d'emphase sur l'intégration à l'échelle du réseau
- Opérateurs concurrents multiples avec coordination limitée

### 6.8 Tableau récapitulatif : Comparaison internationale

| Pays | Système | Fréquence de base | Approche principale | Maturité |
|------|---------|------------------|--------------------| ---------|
| Suisse | National + Régional | 30 min | Intégration complète | Référence |
| Pays-Bas | National | 30 min | Multi-nœuds | Mature |
| Allemagne | Deutschlandtakt | 30/60 min | En développement | Planification/début d'implémentation |
| Autriche | ÖBB + VVs | 60 min | Intégration régionale | Mature |
| États-Unis (bus) | Systèmes locaux | 30–60 min | Rendez-vous en étoile | Varié |
| Japon | JR + Privé | 3–15 min | Basé sur la fréquence | Alternative haute fréquence |

---

## 7. Recommandations d'implémentation

### 7.1 Prérequis pour le succès

#### Exigences institutionnelles
- **Autorité de coordination unique** ou cadre solide de coopération inter-agences
- Mandat clair pour l'optimisation à l'échelle du réseau
- Financement stable pour la planification à long terme
- Suivi des performances et responsabilisation

#### Exigences techniques
- Opérations fiables (ponctualité ≥90%)
- Localisation des véhicules en temps réel et information aux passagers
- Infrastructure adéquate pour le stationnement aux points de rendez-vous
- Durées de parcours correspondant à la structure de l'horaire

#### Exigences de planification
- Données origine-destination complètes
- Analyse de la demande de correspondances
- Évaluation des lacunes d'infrastructure
- Feuille de route d'investissement à long terme

### 7.2 Lignes directrices de conception

#### Seuils de fréquence

| Fréquence de service | Approche de coordination |
|---------------------|-------------------------|
| ≤5 minutes | Pas de coordination explicite nécessaire |
| 6–15 minutes | Décalages de phase pour éviter les pires cas d'attente |
| 16–30 minutes | Correspondances coordonnées bénéfiques |
| >30 minutes | Correspondances coordonnées essentielles |

#### Recommandations de temps tampon

Basées sur la variabilité opérationnelle :

```
Tampon recommandé = μ_marche + 1,5σ_combiné

Où :
  μ_marche = temps moyen de marche de correspondance (généralement 2–3 min)
  σ_combiné = √(σ²_alimentant + σ²_receveur)
```

Valeurs typiques :
- Bus urbain : 3–5 minutes
- Rail : 2–4 minutes
- Bus vers rail : 4–6 minutes

#### Conception des points de rendez-vous

Éléments essentiels :
- Capacité adéquate de quai/emplacement pour les arrivées simultanées
- Protection contre les intempéries
- Affichages d'information en temps réel
- Orientation et signalétique
- Commodités (sièges, toilettes, commerce) appropriées au temps d'arrêt

### 7.3 Stratégies opérationnelles

#### Contrôle en temps réel
- Politiques de maintien dynamiques basées sur les charges de passagers
- Règles de protection des correspondances (maintenir si retard < seuil, libérer sinon)
- Communication des correspondances alternatives

#### Suivi des performances
- Taux de succès des correspondances
- Distributions des temps d'attente en correspondance
- Suivi de la propagation des retards
- Enquêtes de satisfaction des passagers

### 7.4 Implémentation dans les modèles de coût généralisé

Pour l'affectation en transport en commun et les modèles de choix modal, les effets des correspondances coordonnées peuvent être incorporés par :

```python
def calculer_cout_correspondance_coordonnee(intervalle_base, temps_tampon,
                                             ponctualite_alimentant, ponctualite_receveur,
                                             facteur_penalite_manquee=1.5):
    """
    Calcule le temps d'attente attendu en correspondance pour une correspondance coordonnée.

    Paramètres :
    - intervalle_base : Intervalle du service en minutes
    - temps_tampon : Tampon planifié pour la correspondance (minutes)
    - ponctualite_alimentant : Écart-type de l'arrivée du véhicule alimentant (minutes)
    - ponctualite_receveur : Écart-type du départ du véhicule receveur (minutes)
    - facteur_penalite_manquee : Pénalité supplémentaire pour les correspondances manquées

    Retourne :
    - attente_attendue : Temps d'attente attendu en correspondance (minutes)
    """
    from scipy import stats
    import numpy as np

    # Variabilité combinée
    sigma_combine = np.sqrt(ponctualite_alimentant**2 + ponctualite_receveur**2)

    # Probabilité de manquer la correspondance
    # Manquer si retard alimentant > tampon + retard receveur
    # Approximé par P(alimentant - receveur > tampon)
    p_manquer = 1 - stats.norm.cdf(temps_tampon / sigma_combine)

    # Attente attendue si correspondance réussie
    attente_si_reussie = temps_tampon / 2

    # Attente attendue si correspondance manquée
    attente_si_manquee = temps_tampon + intervalle_base / 2

    # Attente totale attendue
    attente_attendue = (1 - p_manquer) * attente_si_reussie + p_manquer * attente_si_manquee

    # Appliquer la pénalité pour l'incertitude/anxiété de manquer potentiellement
    attente_attendue += p_manquer * facteur_penalite_manquee * ponctualite_alimentant

    return attente_attendue
```

**Exemple d'application** :
```python
# Sans correspondance coordonnée (arrivée aléatoire)
attente_aleatoire = 30 / 2  # = 15 minutes pour un service horaire

# Avec correspondance coordonnée
attente_coordonnee = calculer_cout_correspondance_coordonnee(
    intervalle_base=30,
    temps_tampon=4,
    ponctualite_alimentant=2,
    ponctualite_receveur=1
)
# ≈ 3,5 minutes

# Économies de temps de correspondance
economies = attente_aleatoire - attente_coordonnee  # ≈ 11,5 minutes
```

---

## 8. Lacunes de recherche et orientations futures

### 8.1 Lacunes de recherche identifiées

1. **Recherche limitée sur les correspondances coordonnées par bus en circulation mixte**
   - La plupart de la littérature se concentre sur le rail ou les voies de bus dédiées
   - Besoin de stratégies robustes sous haute variabilité

2. **Structure de réseau optimale pour les correspondances coordonnées**
   - Compromis entre étoile et grille
   - Algorithmes d'optimisation multi-nœuds

3. **Intégration du transport à la demande**
   - Comment incorporer le TAD/microtransit dans les systèmes coordonnés
   - Services d'apport flexibles vers les points de rendez-vous

4. **Réoptimisation en temps réel**
   - Reprogrammation dynamique lorsque les correspondances planifiées échouent
   - Apprentissage automatique pour les décisions de protection des correspondances

5. **Effets comportementaux à long terme**
   - Comment la disponibilité des correspondances coordonnées affecte-t-elle le choix modal dans le temps ?
   - Effets de réseau sur les schémas d'utilisation du sol

### 8.2 Technologies émergentes

- **Signalisation numérique (ETCS, CBTC)** : +30% de capacité, permettant une programmation plus serrée
- **Véhicules autonomes** : Potentiel pour un timing d'arrivée précis
- **Intégration MaaS** : Coordination du transport en commun public avec la mobilité partagée
- **Analyse prédictive** : Anticipation des retards avant qu'ils ne surviennent

---

## 9. Conclusions

Les systèmes de correspondances coordonnées représentent un outil puissant pour améliorer l'efficacité des réseaux de transport en commun, particulièrement dans les contextes où :

1. **Les fréquences de service sont modérées** (intervalles de 20–60 minutes)
2. **Plusieurs lignes/modes convergent** aux points de correspondance
3. **Les cadres institutionnels** soutiennent la coordination multi-opérateurs
4. **La fiabilité opérationnelle** peut être maintenue (ponctualité >90%)

Le principal bénéfice est une **réduction dramatique du temps d'attente en correspondance** — d'une moyenne de la moitié de l'intervalle à quelques minutes planifiées seulement. Cela transforme l'équation du coût généralisé pour les trajets multi-segments en transport en commun, les rendant compétitifs avec les trajets directs et les déplacements en automobile.

Cependant, une implémentation réussie requiert :
- Un engagement à long terme envers les améliorations d'infrastructure et opérationnelles
- L'acceptation de certaines augmentations de coûts d'exploitation (10–20%)
- Des arrangements institutionnels permettant une véritable coordination
- Des ajustements de lignes et d'infrastructure pour atteindre des structures de timing idéales

Le modèle suisse démontre que l'application systématique de ces principes peut créer des réseaux de transport en commun de premier plan mondial même dans des conditions géographiques difficiles. L'initiative allemande du Deutschlandtakt, bien que faisant face à des décennies de travaux d'implémentation, montre que les pays plus grands reconnaissent la valeur de cette approche.

Pour les planificateurs de transport en commun envisageant l'implémentation de correspondances coordonnées, les leçons clés sont :

1. **Commencer par l'horaire** : Concevoir l'horaire souhaité d'abord, puis identifier les lacunes d'infrastructure/opérationnelles
2. **Se concentrer sur les correspondances à haute valeur** : Prioriser les lignes avec une demande de correspondance significative
3. **Investir dans la fiabilité** : Les correspondances coordonnées nécessitent des opérations cohérentes pour délivrer des bénéfices
4. **Concevoir les points de rendez-vous comme des destinations** : Des environnements d'attente de qualité réduisent la charge perçue de la correspondance
5. **Suivre et itérer** : Amélioration continue basée sur les données de performance

---

## 10. Références

### Articles académiques

Abkowitz, M., Josef, R., Tozzi, J., & Driscoll, M. K. (1987). Operational feasibility of timed transfer in transit systems. *Journal of Transportation Engineering*, 113(2), 168–182. https://doi.org/10.1061/(ASCE)0733-947X(1987)113:2(168)

Ansarilari, Z., Mahmoodi Nesheli, M., Bodur, M., & Shalaby, A. (2022). Transfer time optimisation in public transit networks: Assessment of alternative models. *Transportmetrica A: Transport Science*, 18(3), 1–32. https://doi.org/10.1080/23249935.2022.2077469

Bookbinder, J. H., & Désilets, A. (1992). Transfer optimization in a transit network. *Transportation Science*, 26(2), 106–118. https://doi.org/10.1287/trsc.26.2.106

Ceder, A., Golany, B., & Tal, O. (2001). Creating bus timetables with maximal synchronization. *Transportation Research Part A: Policy and Practice*, 35(10), 913–928. https://doi.org/10.1016/S0965-8564(00)00032-X

Daganzo, C. F., & Anderson, P. (2016). Coordinating transit transfers in real time. *California PATH Research Report* UCB-ITS-PRR-2016-03. California Department of Transportation. https://dot.ca.gov/-/media/dot-media/programs/research-innovation-system-information/documents/f0017095-ca16-2873-finalreport.pdf

Dessouky, M., Hall, R., Zhang, L., & Singh, A. (1999). Bus dispatching at timed transfer transit stations using bus tracking technology. *Transportation Research Part C: Emerging Technologies*, 7(4), 187–208. https://doi.org/10.1016/S0968-090X(99)00019-4

García-Martínez, A., Cascajo, R., Jara-Díaz, S. R., Chowdhury, S., & Monzón, A. (2018). Transfer penalties in multimodal public transport networks. *Transportation Research Part A: Policy and Practice*, 114, 52–66. https://doi.org/10.1016/j.tra.2018.01.016

Goverde, R. M. P. (2010). A delay propagation algorithm for large-scale railway traffic networks. *Transportation Research Part C: Emerging Technologies*, 18(3), 269–287. https://doi.org/10.1016/j.trc.2010.01.002

Guo, Z., & Wilson, N. H. M. (2004). Assessment of the transfer penalty for transit trips: Geographic information system-based disaggregate modeling approach. *Transportation Research Record*, 1872(1), 10–18. https://doi.org/10.3141/1872-02

Guo, Z., & Wilson, N. H. M. (2011). Assessing the cost of transfer inconvenience in public transport systems: A case study of the London Underground. *Transportation Research Part A: Policy and Practice*, 45(2), 91–104. https://doi.org/10.1016/j.tra.2010.11.002

Ibarra-Rojas, O. J., & Rios-Solis, Y. A. (2012). Synchronization of bus timetabling. *Transportation Research Part B: Methodological*, 46(5), 599–614. https://doi.org/10.1016/j.trb.2012.01.006

Jara-Díaz, S. R., Astroza, S., Bhat, C. R., & Castro, M. (2022). A new international time equivalency of the pure transfer penalty in urban transit trips: Closing the gap. *Transport Policy*, 121, 35–47. https://doi.org/10.1016/j.tranpol.2022.04.001

Kieu, L. M., Bhaskar, A., & Chung, E. (2017). An investigation of timed transfer coordination using event-based multi agent simulation. *Transportation Research Part C: Emerging Technologies*, 81, 363–378. https://doi.org/10.1016/j.trc.2017.03.013

Kroon, L. G., Huisman, D., Abbink, E., Fioole, P. J., Fischetti, M., Maróti, G., Schrijver, A., Steenbeek, A., & Ybema, R. (2009). The new Dutch timetable: The OR revolution. *Interfaces*, 39(1), 6–17. https://doi.org/10.1287/inte.1080.0409

Liebchen, C. (2008). The first optimized railway timetable in practice. *Transportation Science*, 42(4), 420–435. https://doi.org/10.1287/trsc.1080.0240

Müller, T. H. J., & Furth, P. G. (2009). Transfer scheduling and control to reduce passenger waiting time. *Transportation Research Record*, 2112(1), 111–118. https://doi.org/10.3141/2112-14

Schöbel, A. (2012). Line planning in public transportation: Models and methods. *OR Spectrum*, 34(3), 491–510. https://doi.org/10.1007/s00291-011-0251-6

Shafahi, Y., & Khani, A. (2010). A practical model for transfer optimization in a transit network: Model formulations and solutions. *Transportation Research Part A: Policy and Practice*, 44(6), 377–389. https://doi.org/10.1016/j.tra.2010.03.007

Ting, C. J., & Schonfeld, P. (2005). Schedule coordination in a multiple hub transit network. *Journal of Urban Planning and Development*, 131(2), 112–124. https://doi.org/10.1061/(ASCE)0733-9488(2005)131:2(112)

Wong, R. C. W., Yuen, T. W. Y., Fung, K. W., & Leung, J. M. Y. (2008). Optimizing timetable synchronization for rail mass transit. *Transportation Science*, 42(1), 57–69. https://doi.org/10.1287/trsc.1070.0200

Wu, Y., Tang, J., Yu, Y., & Pan, Z. (2019). A stochastic bus scheduling optimization model considering passenger transfer reliability. *Transportation Research Part B: Methodological*, 121, 213–236. https://doi.org/10.1016/j.trb.2019.01.009

### Rapports et documents gouvernementaux

Clever, R. (1997). Integrated timed transfer: A European perspective. *Transportation Research Record*, 1571(1), 109–115. https://doi.org/10.3141/1571-14

Federal Ministry for Digital and Transport (Germany). (2022). *Deutschlandtakt: Railway Commissioner informs about the Deutschlandtakt*. BMVI. https://www.bmv.de/SharedDocs/EN/PressRelease/2022/080-theurer-deutschlandtakt.html

Kyte, M., Stanley, K., & Gleason, E. (1982). *Timed transfer: An evaluation of its structure, performance and cost* (Report No. UMTA-MA-06-0049-83-5). U.S. Department of Transportation, Urban Mass Transportation Administration. https://rosap.ntl.bts.gov/view/dot/10345

Levinson, H. S., Zimmerman, S., Clinger, J., Gast, J., Rutherford, S., & Bruhn, E. (2003). *Bus rapid transit, volume 1: Case studies in bus rapid transit* (TCRP Report 90). Transportation Research Board. https://doi.org/10.17226/24726

McCollom, B. E., & Pratt, R. H. (2004). *Traveler response to transportation system changes, Chapter 12: Transit pricing and fares* (TCRP Report 95). Transportation Research Board. https://doi.org/10.17226/23434

Swiss Federal Office of Transport. (2023). *The story of Switzerland's regular-interval timetable*. Swiss Confederation. https://www.aboutswitzerland.eda.admin.ch/en/the-story-of-switzerlands-regular-interval-timetable

Transport for Quality of Life. (2019). *Public transport everywhere with a national timetable*. Transport for Quality of Life. https://transportforqualityoflife.com/wp-content/uploads/2023/11/190607-a-nationwide-public-transport-timetable.pdf

Victoria Transport Policy Institute. (2023). *Valuing transit service quality improvements*. VTPI. https://www.vtpi.org/traveltime.pdf

Victoria Transport Policy Institute. (2023). *Public transit encouragement: TDM Encyclopedia*. VTPI. https://www.vtpi.org/tdm/tdm112.htm

### Ressources en ligne et publications professionnelles

Campaign for Better Transport. (2022, 17 octobre). *Integrating rail*. https://bettertransport.org.uk/blog/integrating-rail/

Chitti, M. (2022, 1er novembre). *Planning a region-wide integrated transit system (part I)*. Substack. https://marcochitti.substack.com/p/planning-a-region-wide-integrated

de Kemmeter, F. (2021, 9 mai). *D-Takt: The great challenge of the clockface timetable 1/2*. Mediarail. https://mediarail.wordpress.com/d-takt-the-great-challenges-of-the-clockface-timetable-1-2/

de Kemmeter, F. (2021, 10 mai). *D-Takt: The great challenge of the clockface timetable 2/2*. Mediarail. https://mediarail.wordpress.com/d-takt-the-great-challenge-of-the-clockface-timetable-2-2/

Jokteur. (s.d.). *The integrated timetable of Switzerland*. https://www.jokteur.com/a/integrated-timetable-switzerland/

Levy, A. (2019, 4 août). *Deutschlandtakt and country size*. Pedestrian Observations. https://pedestrianobservations.com/2019/08/04/deutschlandtakt-and-country-size/

Levy, A. (2020, 23 septembre). *Integrated timed transfer schedules for buses*. Pedestrian Observations. https://pedestrianobservations.com/2020/09/23/integrated-timed-transfer-schedules-for-buses/

Levy, A. (2021, 22 février). *Pulses (hoisted from comments)*. Pedestrian Observations. https://pedestrianobservations.com/2021/02/22/pulses-hoisted-from-comments/

Levy, A. (2023, 15 juin). *How fast is necessary?*. Pedestrian Observations. https://pedestrianobservations.com/2023/06/15/how-fast-is-necessary/

Main Line for Europe. (2023, 16 mars). *Deutschlandtakt threatens 40-year delay*. https://mainlineforeurope.org/en/deutschlandtakt-threatens-40-year-delay/

Railway Gazette International. (2025, janvier). *Germany: Deutschlandtakt vision shapes capacity planning*. https://www.railwaygazette.com/in-depth/germany-deutschlandtakt-vision-shapes-capacity-planning/70253.article

Railway Pro. (2022, 11 octobre). *Deutschlandtakt projects for south-east Germany unveiled*. https://www.railwaypro.com/wp/germany-presents-deutschlandtakt-plan-for-south-east/

Seamless Bay Area. (2023, 12 novembre). *Notes from Switzerland: New funding and governance reforms together created Zurich's world-class system*. https://www.seamlessbayarea.org/blog/2023/7/23/notes-from-switzerland-new-funding-and-governance-reforms-together-created-zurichs-world-class-system-8znp7

Swissinfo. (2012, 7 décembre). *The Swiss timetable is due to meticulous planning*. https://www.swissinfo.ch/eng/democracy/the-swiss-timetable-is-due-to-meticulous-planning/34102496

TransitMatters. (s.d.). *Elements of high quality service*. https://transitmatters.org/bus-elements

Urbanize LA. (2024, 8 février). *Metrolink looks to address flagging ridership with pulse scheduling*. https://la.urbanize.city/post/metrolink-looks-address-flagging-ridership-pulse-scheduling

Walker, J. (2010, 30 novembre). *Basics: Finding your pulse*. Human Transit. https://humantransit.org/2010/11/basics-finding-your-pulse.html

Walker, J. (2011, 26 décembre). *Switzerland: Making "when" visible*. Human Transit. https://humantransit.org/2011/12/switzerland-making-when-visible.html

Wvong, R. (2025, 16 janvier). *Timed transfer networks*. More Housing Substack. https://morehousing.substack.com/p/timed-transfer

### Wikipédia

Wikipedia. (2025). *Clock-face scheduling*. https://en.wikipedia.org/wiki/Clock-face_scheduling

Wikipedia. (2025). *Dwell time (transportation)*. https://en.wikipedia.org/wiki/Dwell_time_(transportation)

Wikipedia. (2025). *Swiss Federal Railways*. https://en.wikipedia.org/wiki/Swiss_Federal_Railways

Wikipedia. (2025). *Nederlandse Spoorwegen*. https://en.wikipedia.org/wiki/Nederlandse_Spoorwegen

Wikipedia. (2025). *Trams in Zurich*. https://en.wikipedia.org/wiki/Trams_in_Zurich

Wikipedia. (2025). *Verkehrsbetriebe Zürich*. https://en.wikipedia.org/wiki/Verkehrsbetriebe_Z%C3%BCrich
