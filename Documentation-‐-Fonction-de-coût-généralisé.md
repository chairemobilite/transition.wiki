# Fonctions de coût généralisé pour le transport en commun
## Guide complet des paramètres pour l'optimisation des réseaux

**Objectif du document :** Documentation wiki et guide d'implémentation pour la plateforme d'optimisation de réseaux de transport en commun Transition

**Portée :** Transport en commun urbain, régional et interurbain

**Rédaction** Anthropic AI Claude Opus 4.5, modifié par Chaire Mobilité

**Dernière mise à jour :** Janvier 2026

---

## Table des matières

1. [Introduction](#1-introduction)
2. [Formes fonctionnelles standards](#2-formes-fonctionnelles-standards)
3. [Temps en véhicule (TEV)](#3-temps-en-véhicule-tev)
4. [Temps d'attente](#4-temps-dattente)
5. [Temps de marche](#5-temps-de-marche)
6. [Valorisations différenciées du temps](#6-valorisations-différenciées-du-temps)
7. [Pénalités de correspondance](#7-pénalités-de-correspondance)
8. [Pénalités de correspondance selon la combinaison de fréquences](#8-pénalités-de-correspondance-selon-la-combinaison-de-fréquences)
   - 8.1 [Correspondances coordonnées et horaires intégrés](#81-correspondances-coordonnées-et-horaires-intégrés-taktfahrplan)
9. [Valeur du temps](#9-valeur-du-temps)
10. [Affluence et confort](#10-affluence-et-confort)
11. [Fiabilité](#11-fiabilité)
12. [Constantes spécifiques aux modes](#12-constantes-spécifiques-aux-modes)
13. [Tableaux récapitulatifs des paramètres par région](#13-tableaux-récapitulatifs-des-paramètres-par-région)
14. [Recommandations d'implémentation pour Transition](#14-recommandations-dimplémentation-pour-transition)
15. [Références](#15-références)

---

## 1. Introduction

La fonction de coût généralisé représente la désutilité totale perçue par un voyageur lors d'un déplacement en transport en commun. Elle combine les composantes temporelles, les coûts monétaires et les facteurs de confort/commodité en une métrique unique et comparable, permettant la modélisation des choix d'itinéraires, l'optimisation des réseaux et l'analyse de l'accessibilité.

### Pourquoi le coût généralisé est important

Les usagers du transport en commun font leurs choix d'itinéraires en fonction de leur perception de l'expérience globale du trajet — pas seulement du temps de parcours ou du tarif isolément. La recherche montre systématiquement que :

- **Le temps hors véhicule** (marche, attente, correspondance) est perçu comme **1,5 à 2,5 fois plus pénible** que le temps en véhicule
- **Les correspondances imposent des pénalités** au-delà du temps qu'elles requièrent, généralement **5 à 18 minutes équivalentes** par correspondance
- **L'affluence** peut augmenter le temps de parcours perçu **jusqu'à 2,5 fois** dans des conditions sévères
- **La fiabilité** affecte le choix d'itinéraire indépendamment du temps de parcours moyen

Comprendre ces perceptions est essentiel pour concevoir des réseaux de transport en commun que les voyageurs souhaitent réellement utiliser.

### Applications

Les fonctions de coût généralisé sont utilisées dans :

- **Les modèles de choix d'itinéraire** (modèles à choix discrets / logit)
- **L'affectation en transport en commun** (répartition des passagers entre les itinéraires)
- **L'analyse d'accessibilité** (mesure des destinations atteignables dans un budget donné)
- **L'optimisation de la conception des réseaux** (évaluation des configurations alternatives)
- **L'analyse coûts-avantages** (monétisation des bénéfices usagers des améliorations de service)

---

## 2. Formes fonctionnelles standards

### Formulation additive (la plus courante)

La fonction de coût généralisé additive standard :

```
CG = Tarif/VT + TEV + α_marche × TempMarche + α_attente × TempAttente + τ × Correspondances + β × f(Affluence)
```

Où :
- **CG** = Coût généralisé (en minutes équivalentes)
- **Tarif** = Coût monétaire du trajet
- **VT** = Valeur du temps ($/minute) — convertit le tarif en équivalent temps
- **TEV** = Temps en véhicule (minutes)
- **α_marche** = Multiplicateur du temps de marche (relatif au TEV)
- **α_attente** = Multiplicateur du temps d'attente (relatif au TEV)
- **τ** = Pénalité de correspondance (minutes équivalentes par correspondance)
- **β** = Coefficient d'affluence
- **f(Affluence)** = Fonction de la densité de passagers ou du taux de charge

### Formulation étendue

Pour une modélisation plus détaillée :

```
CG = Tarif/VT
   + TEV × MultiplicateurAffluence(charge)
   + α_accès × TempMarcheAccès
   + α_sortie × TempMarcheSortie
   + α_attente_initiale × TempAttenteInitiale
   + Σ [ τ_pur + α_marche_corresp × TempMarcheCorresp + α_attente_corresp × TempAttenteCorresp ]
   + δ × PénalitéFiabilité
   + CSA_mode
```

### Multiplicatif vs. Additif

Certaines formulations utilisent des facteurs multiplicatifs sur le TEV plutôt que des pénalités additives. Celles-ci sont mathématiquement équivalentes lorsqu'exprimées par rapport au TEV mais diffèrent dans leur mise à l'échelle avec la longueur du trajet.

**Exemple additif :** Pénalité de correspondance = 10 minutes (constante quelle que soit la longueur du trajet)

**Exemple multiplicatif :** Pénalité de correspondance = 0,2 × TEV (la pénalité augmente avec la longueur du trajet)

La plupart des recherches soutiennent les **pénalités de correspondance additives** pour la composante de pénalité pure, avec le temps d'attente et de marche aux correspondances traités séparément.

### Nomenclature détaillée des variables

Pour une implémentation flexible, les variables suivantes sont recommandées :

| Variable | Description | Section détaillée |
|----------|-------------|-------------------|
| `T_acc_orig` | Temps d'accès à l'origine | Section 6.2 |
| `T_acc_des` | Temps d'accès à la destination (sortie) | Section 6.2 |
| `T_mar_corr` | Temps total de marche à toutes les correspondances | Sections 5, 7 |
| `T_mar_corr_i` | Temps de marche à la correspondance i | Section 7 |
| `T_att_corr` | Temps total d'attente à toutes les correspondances | Sections 4, 7 |
| `T_att_corr_i` | Temps d'attente à la correspondance i | Sections 6.1, 8 |
| `T_veh` | Temps total en véhicule | Section 3 |
| `T_veh_j` | Temps en véhicule par mode j | Section 3 |
| `Nb_corr` | Nombre total de correspondances | Section 7 |
| `Nb_corr_xy` | Nombre de correspondances du mode x vers le mode y | Section 8 |
| `Nb_corr_freq_xy` | Nombre de correspondances de la fréquence x vers la fréquence y | Section 8 |
| `Corr_k` | Indicateur de la correspondance k | Section 7 |
| `Int_L1` | Intervalle de service de la première ligne empruntée | Section 4 |
| `Charge_seg` | Charge à bord par segment (v2) | Section 10 |
| `Est_coord_i` | Indicateur : la correspondance i est-elle coordonnée | Section 8.1 |

#### Options pour la modélisation des correspondances individuelles

Deux approches sont disponibles :

**Option A - Agrégée :** Utiliser les temps totaux de toutes les correspondances
```
T_mar_corr = Σ T_mar_corr_i
T_att_corr = Σ T_att_corr_i
```

**Option B - Désagrégée :** Modéliser chaque correspondance individuellement
```
Cout_Correspondance = Σᵢ [ PCP(i) + α_marche × T_mar_corr_i + α_attente × T_att_corr_i ]
```

L'option B permet des ajustements spécifiques par correspondance (coordonnée vs non coordonnée, bonne vs mauvaise installation).

---

## 3. Temps en véhicule (TEV)

Le temps en véhicule sert d'**unité de référence** par rapport à laquelle les autres composantes temporelles sont mesurées. Par convention, le TEV a un coefficient de 1,0.

### Variations selon les modes

Bien que le TEV ait généralement un coefficient de base de 1,0, le TEV perçu varie selon le mode en raison des différences de confort :

| Mode | Poids relatif du TEV | Notes |
|------|---------------------|-------|
| Métro | 1,00 (référence) | Trajet fluide, prévisible |
| Tramway/Train léger | 1,00–1,05 | Similaire au métro |
| Bus urbain | 1,05–1,15 | Plus variable, arrêts-départs |
| Train régional | 0,90–1,00 | Confortable, temps productif |
| Train interurbain | 0,85–0,95 | Plus confortable, espace de travail |

Ces variations sont souvent capturées par des **Constantes Spécifiques aux Alternatives (CSA)** plutôt que par des multiplicateurs explicites du TEV.

### Ajustement pour l'affluence

Le TEV est généralement multiplié par un facteur d'affluence lorsque les passagers doivent rester debout ou subissent une forte densité. Voir la Section 9 pour les détails.

---

## 4. Temps d'attente

### Constat clé

Les multiplicateurs du temps d'attente montrent une cohérence remarquable selon les contextes : **1,5 à 2,5 fois le TEV** est la plage standard mondiale.

### Tableau récapitulatif par région

| Région/Source | Multiplicateur temps d'attente | Année | Méthodologie |
|---------------|-------------------------------|-------|--------------|
| Royaume-Uni WebTAG | 2,5× | 2017 | Synthèse PS |
| France CGSP | 1,5× | 2013 | Étude nationale |
| Méta-analyse européenne (urbain) | 1,50× | 2016 | Méta-analyse PR |
| Méta-analyse européenne (interurbain) | 1,76× | 2016 | Méta-analyse PR |
| Australie ATAP | 2,0× | 2025 | Directives |
| Pays-Bas | 1,5–1,6× | 2018 | Étude PR |
| Pratique américaine | 2,0× (typique) | Diverses | Modèles de planification |
| Londres (post-pandémie) | 1,92–1,94× | 2022 | Étude PR |

### Attente basée sur la fréquence vs. basée sur les horaires

La règle **0,5 × Intervalle** suppose des arrivées aléatoires des passagers et s'applique aux **services fréquents** (intervalles ≤ 10–12 minutes).

Pour les **services peu fréquents** (intervalles > 10–12 minutes) :
- Les passagers consultent les horaires et planifient leurs arrivées
- Attente prévue ≈ **0,25 × Intervalle + marge** (généralement 3–5 minutes)
- Certaines études suggèrent d'utiliser le **décalage horaire** plutôt que le temps d'attente

| Intervalle | Comportement du passager | Formule d'attente prévue |
|-----------|-------------------------|-------------------------|
| ≤ 10 min | Arrivée aléatoire | 0,5 × Intervalle |
| 10–20 min | Comportement mixte | 0,3–0,4 × Intervalle |
| > 20 min | Coordonné avec l'horaire | 0,25 × Intervalle + marge de sécurité |

### Attente en correspondance vs. Attente initiale

Certaines études trouvent que l'**attente en correspondance** est perçue différemment de l'**attente initiale** :

- L'attente en correspondance comporte souvent une anxiété supplémentaire (peur de manquer la connexion)
- La qualité de l'environnement de correspondance compte significativement
- L'information en temps réel peut réduire la désutilité de l'attente en correspondance

---

## 5. Temps de marche

### Tableau récapitulatif

| Région/Source | Multiplicateur temps de marche | Notes |
|---------------|-------------------------------|-------|
| Royaume-Uni WebTAG | 2,0× | Toute marche |
| France CGSP | 2,0× | Directives |
| Méta-analyse européenne (urbain) | 1,45× | Études PR |
| Méta-analyse européenne (interurbain) | 1,70× | Études PR |
| Australie ATAP | 1,5× | Directives |
| Pratique américaine | 2,0× | Traditionnel |

### Marche d'accès/sortie vs. Marche de correspondance

Les composantes de marche peuvent être valorisées différemment :

| Type de marche | Multiplicateur typique | Notes |
|----------------|----------------------|-------|
| Accès (domicile à l'arrêt) | 1,5–2,0× | Souvent plus acceptable |
| Sortie (arrêt à destination) | 1,5–2,0× | Similaire à l'accès |
| Marche de correspondance | 1,7–2,5× | Perception de charge plus élevée |
| Marche avec bagages | 2,5–3,0× | Inconfort supplémentaire |

### Facteurs environnementaux

Les multiplicateurs de marche doivent être ajustés pour :
- **Pente/dénivelé :** +50–100% pour des côtes significatives
- **Disponibilité d'abris :** Prime pour la marche exposée
- **Sécurité/éclairage :** Particulièrement important le soir/la nuit
- **Protection météorologique :** Connexions intérieures valorisées

---

## 6. Valorisations différenciées du temps

### Aperçu

La recherche montre systématiquement que la **position dans le trajet** affecte significativement la perception du temps. Cette section aborde deux distinctions clés :

1. **Temps d'attente initial vs. temps d'attente en correspondance**
2. **Marche d'accès vs. marche de sortie vs. marche de correspondance**

Comprendre ces différences permet une modélisation plus précise des choix d'itinéraires et des améliorations de réseau mieux ciblées.

### 6.1 Temps d'attente initial vs. Temps d'attente en correspondance

#### Principaux résultats de recherche

La distinction entre l'attente initiale (à l'arrêt d'origine) et l'attente en correspondance (entre véhicules) a été étudiée dans plusieurs contextes, avec des résultats mitigés :

**Ansari Esfeh et al. ([2020](#ref-ansari2020), [2021](#ref-ansari2021))** ont développé des formulations complètes du temps d'attente distinguant trois emplacements : origine, points de correspondance et destination. Ils notent que de nombreuses études sur le transport en commun ne considèrent que le temps d'attente à l'origine, négligeant l'attente aux points de correspondance et à destination (pour les passagers avec des heures d'arrivée fixes). Leur constat clé est que le comportement des passagers (planificateurs vs. non-planificateurs) diffère selon ces emplacements.

**Étude d'Austin, Texas (ITM 2014) :** A trouvé que le temps d'attente initial a un poids normalisé de **2,84× TEV**, tandis que l'attente en correspondance montrait un coefficient positif (1,77× par rapport au TEV). Ce résultat contre-intuitif suggère que les passagers préfèrent des correspondances plus sûres avec des temps d'attente légèrement plus longs plutôt que des connexions serrées avec un risque élevé de connexion manquée.

**San Francisco (modèle SFCTA CHAMP) :** Utilise des multiplicateurs identiques de **2,0×** pour l'attente initiale et l'attente en correspondance, les traitant comme équivalents en désutilité.

**Metropolitan Transportation Commission (MTC) :** Applique également des multiplicateurs de **2,0×** à la fois au temps d'attente initial et au temps d'attente en correspondance.

#### Considérations théoriques

| Type d'attente | Plage de multiplicateurs | Facteurs clés |
|----------------|-------------------------|---------------|
| Attente initiale | 1,5–2,5× TEV | - Prévisible (départ connu) |
|  |  | - Contrôle sur l'heure d'arrivée |
|  |  | - Environnement familier |
| Attente en correspondance | 2,0–3,0× TEV | - Anxiété de connexion manquée |
|  |  | - Dépendance de la fiabilité du premier tronçon |
|  |  | - Environnement non familier |
|  |  | - Disponibilité d'info en temps réel |

**Constat clé de Guo & Wilson ([2011](#ref-guo2011)) :** La désutilité de l'attente en correspondance dépend fortement de l'**environnement de correspondance** (abri, sièges, information en temps réel, orientation) plutôt que de la seule durée. Des installations de correspondance médiocres amplifient la charge perçue.

#### Passagers planificateurs vs. non-planificateurs

Ansari Esfeh et al. ([2020](#ref-ansari2020)) introduisent une distinction importante :

- **Passagers non-planificateurs :** Arrivent de manière aléatoire aux arrêts ; subissent l'attente prévue complète (0,5 × intervalle pour des arrivées uniformes)
- **Passagers planificateurs :** Consultent les horaires ; subissent une attente minimale mais encourent des **coûts de planification**

Cette distinction s'applique différemment à chaque étape du trajet :

| Étape | Comportement non-planificateur | Comportement planificateur |
|-------|-------------------------------|---------------------------|
| Origine (initiale) | Arrivée aléatoire ; attente complète | Arrivée programmée ; attente minimale |
| Correspondance | Déterminé par le timing de connexion | Peut ajuster le comportement selon l'info en temps réel |
| Destination | S/O pour la plupart des passagers | Certains ont des contraintes d'heure d'arrivée fixe |

#### Approche recommandée

Pour une implémentation pratique :

```yaml
multiplicateurs_temps_attente:
  attente_initiale: 2.0    # Valeur de référence
  attente_correspondance: 2.2   # Légèrement plus élevé en raison de l'anxiété
  attente_correspondance_avec_ITR: 1.8   # L'info temps réel réduit l'incertitude
  attente_correspondance_mauvaise_installation: 2.5   # Exposé, mauvais environnement
```

### 6.2 Marche d'accès vs. Marche de sortie vs. Marche de correspondance

#### Principaux résultats de recherche

**Méta-analyses de Wardman ([2001](#ref-wardman2001), [2004](#ref-wardman2004), [2011](#ref-abrantes2011)) :** Les preuves britanniques les plus complètes, couvrant 226 études et 1 749 valorisations, ont trouvé le temps de marche valorisé à environ **1,65× TEV** (63 études), mais ont noté une variation significative basée sur :
- Le contexte modal
- Le motif du déplacement
- La distance
- La méthodologie d'enquête (PS vs. PR)

Wardman ([2001](#ref-wardman2001)) a trouvé que les correspondances métro-métro urbaines valorisaient la marche à environ **la moitié** de la pénibilité des valeurs interurbaines, tandis que les études interurbaines valorisaient la marche à presque **deux fois** le TEV.

**Étude de choix d'itinéraire d'Amsterdam (Yap et al., [2022a](#ref-yap2022a)) :** A estimé les temps en véhicule et d'attente spécifiques aux modes, plus le temps de correspondance, trouvant que les attributs de correspondance ont des valorisations distinctes des attributs d'accès/sortie.

**Hoogendoorn-Lanser et al. ([2005](#ref-hoogendoorn2005), [2006](#ref-hoogendoorn2006)) :** Ont étudié le choix d'itinéraire multimodal dans la région Rotterdam-Dordrecht, distinguant explicitement :
- Les choix du tronçon d'accès
- Les choix du tronçon de sortie
- La marche de correspondance au sein du mode principal

Leurs modèles logit emboîtés hiérarchiques ont trouvé des différences significatives dans les préférences entre les caractéristiques du trajet **côté domicile** (accès) et **côté activité** (sortie).

**Étude sur les correspondances en région parisienne (MDPI, [2022](#ref-paris2022)) :** A estimé le temps de correspondance en utilisant les données de l'Enquête Ménages Déplacements 2018, distinguant :
- Le temps de marche d'accès
- Le temps d'attente pour monter dans le premier mode de transport
- Le temps en véhicule
- Le temps de correspondance (pour les trajets multi-tronçons)
- Le temps de marche de sortie

#### Résumé des valorisations différenciées de la marche

| Type de marche | Multiplicateur typique | Sources de preuves |
|----------------|----------------------|-------------------|
| Marche d'accès | 1,5–2,0× TEV | Méta-analyse Wardman ; pratique de planification |
| Marche de sortie | 1,5–2,0× TEV | Similaire à l'accès ; moins étudiée |
| Marche de correspondance | 1,7–2,5× TEV | Plus élevée en raison de l'environnement, orientation |
| Marche de correspondance (mauvaise installation) | 2,5–3,0× TEV | Guo & Wilson (2011) ; extérieur/complexe |
| Marche de correspondance (bonne installation) | 1,5–2,0× TEV | Quai à quai ; couvert ; escaliers mécaniques |

**Guo & Wilson ([2011](#ref-guo2011))** ont spécifiquement décomposé le coût de correspondance en trois composantes avec des implications politiques distinctes :
1. **Marche de correspondance** → Adressée par la conception physique (escaliers mécaniques, trottoirs roulants)
2. **Attente de correspondance** → Adressée par la coordination des services, la fréquence
3. **Pénalité de correspondance (pure)** → Adressée par l'information, la qualité de l'environnement

#### Pourquoi la marche de correspondance est plus valorisée

Plusieurs facteurs expliquent pourquoi la marche de correspondance a généralement un multiplicateur plus élevé :

1. **Environnement non familier :** Contrairement au quartier du domicile (marche d'accès), les environnements de correspondance peuvent être complexes ou mal signalés
2. **Pression temporelle :** Les passagers peuvent se presser pour faire leurs connexions, augmentant le stress
3. **Charge d'orientation :** Charge cognitive de navigation dans les stations/arrêts
4. **Changements de niveau :** Escaliers, escaliers mécaniques, ascenseurs ajoutent de l'effort
5. **Bagages/encombrement :** Porter des sacs à travers les stations
6. **Exposition aux éléments :** De nombreuses correspondances nécessitent une marche en extérieur

#### Asymétrie côté domicile vs. côté activité

La recherche de Hoogendoorn-Lanser a identifié une asymétrie potentielle :

- **Côté domicile (accès) :** Les passagers ont plus de contrôle, de familiarité, et peuvent ajuster l'heure de départ
- **Côté activité (sortie) :** Moins familier ; peut être plus contraint par le temps ; incertain sur l'itinéraire exact

Cela suggère des valorisations potentiellement différentes, bien que les preuves empiriques soient limitées. L'asymétrie peut être plus prononcée pour les **trajets non-domicile-travail** où la destination n'est pas familière.

#### Implémentation pratique

**Pratique TFResource de San Francisco :**

| Composante | SFCTA (CHAMP) | MTC (Travel Model One) |
|-----------|---------------|------------------------|
| Marche d'accès | ~0,5–2,0× (varie selon qualité) | 2,0× |
| Marche de sortie | ~0,5–2,0× (varie selon qualité) | 2,0× |
| Marche de correspondance | 2,0× | 2,0× |
| Accès en voiture | 1,0× | — |
| Sortie en voiture | 1,0× | — |

SFCTA utilise notamment la **qualité de marche** (basée sur la pente, l'indirectité, la capacité routière, la densité) pour ajuster les multiplicateurs de marche d'accès/sortie entre 0,5× et 2,0×.

#### Configuration recommandée par Claude AI Opus 4.5

```yaml
multiplicateurs_temps_marche:
  marche_acces:
    base: 1.8
    ajustements:
      forte_pente: +0.5      # Ajouter à la base
      mauvais_trottoir: +0.3
      bon_environnement: -0.3  # Soustraire de la base

  marche_sortie:
    base: 1.8
    ajustements:
      zone_non_familiere: +0.2
      bonne_signalisation: -0.2

  marche_correspondance:
    base: 2.0
    ajustements:
      quai_a_quai: -0.5    # Même quai
      connexion_couverte: -0.2
      exterieur_non_abrite: +0.5
      orientation_complexe: +0.3
      escalier_mecanique_disponible: -0.1
```

### 6.3 Cadre combiné pour l'implémentation par Claude AI Opus 4.5

La fonction de coût généralisé entièrement différenciée :

```python
def calculer_cout_generalise_differencie(
    tev: float,
    marche_acces: float,
    marche_sortie: float,
    attente_initiale: float,
    correspondances: list[InfoCorrespondance],
    tarif: float,
    config: ConfigCoutDifferencie
) -> float:

    cg = tarif / (config.vt_par_heure / 60)
    cg += tev  # Unité de référence

    # Marche différenciée
    cg += config.mult_marche_acces * marche_acces
    cg += config.mult_marche_sortie * marche_sortie

    # Attente initiale (peut différer de la correspondance)
    cg += config.mult_attente_initiale * attente_initiale

    # Chaque correspondance traitée séparément
    for correspondance in correspondances:
        cg += config.mult_marche_correspondance * correspondance.temps_marche

        # L'attente de correspondance peut dépendre de l'environnement
        mult_attente = config.mult_attente_correspondance
        if correspondance.a_info_temps_reel:
            mult_attente *= 0.9  # Réduction de 10%
        if not correspondance.est_abrite:
            mult_attente *= 1.15  # Augmentation de 15%

        cg += mult_attente * correspondance.temps_attente
        cg += correspondance.penalite_pure

    return cg
```

---

## 7. Pénalités de correspondance

### La pénalité de correspondance pure (PCP)

La **pénalité de correspondance pure** représente la désutilité de faire une correspondance **au-delà** du temps de marche et d'attente qu'elle requiert. Elle capture :

- La perturbation psychologique de la continuité du trajet
- L'anxiété de manquer les connexions
- L'inconfort de quitter un véhicule et d'en prendre un autre
- La charge informationnelle et l'orientation

### Résumé des valeurs de PCP de la littérature

| Étude/Lieu | Paire de modes | PCP (minutes équiv. TEV) | Année |
|------------|---------------|-------------------------|-------|
| Métro de Madrid | Métro-Métro (1 correspondance) | 15,2–17,7 | 2018 |
| Métro de Madrid | 2ème correspondance | +22% supplémentaire | 2018 |
| Pays-Bas | Bus/tram urbain | 5,0 | 2018 |
| Boston (MBTA) | Rail | 12–15 | 2004 |
| Édimbourg | Bus-Bus | 4,5 | Diverses |
| Édimbourg | Rail-Rail | 8,0 | Diverses |
| Stockholm | Métro-Métro | 4,4 | Diverses |
| Stockholm | Bus-Bus | 49,5 | Diverses |
| Sydney (TfNSW) | Bus vers bus | 14,8 | Récent |
| SNCF France (Interurbain) | Rail | 90 (1,5 heures) | Wikipédia |
| Correspondances quai à quai | Divers | ~0–3 | Minimal |

### Pénalité de correspondance selon la qualité de la correspondance

| Qualité de correspondance | PCP (minutes) | Caractéristiques |
|--------------------------|---------------|------------------|
| Quai à quai (coordonnée) | 0–3 | Même quai, coordonnée |
| Même station (courte marche) | 5–10 | Environnement protégé |
| Correspondance de rue (bonne) | 10–15 | Courte marche, arrêt visible |
| Correspondance de rue (mauvaise) | 15–25 | Marche plus longue, mauvaise orientation |
| Pôle d'échanges (bon) | 8–12 | Terminal bien conçu |
| Pôle d'échanges (mauvais) | 15–30+ | Complexe, exposé |

### Correspondances multiples

Les pénalités de correspondance ne sont **pas strictement additives**. Certaines formulations utilisent :

- **Pénalités progressives :** 1ère correspondance = τ₁, 2ème correspondance = τ₂ > τ₁
- **Modèle MTC de San Francisco :** 5/10/30 minutes pour la 1ère/2ème/3ème correspondance
- **Limites maximales de correspondances :** De nombreux modèles plafonnent à 2–3 correspondances

### Formule du coût total de correspondance

```
Cout_Correspondance = PCP + α_marche × Marche_Correspondance + α_attente × Attente_Correspondance
```

Pour les correspondances multiples :
```
Cout_Total_Correspondances = Σᵢ [ PCP(i) + α_marche × Marche(i) + α_attente × Attente(i) ]
```

---

## 8. Pénalités de correspondance selon la combinaison de fréquences

### Lacune de recherche

**Constat important :** Malgré des recherches approfondies dans les sources anglaises, françaises, allemandes, néerlandaises et espagnoles, **aucune recherche académique spécifique n'a été trouvée** qui quantifie directement les pénalités de correspondance pour les quatre combinaisons de fréquences :

1. Ligne fréquente → Ligne fréquente
2. Ligne fréquente → Ligne peu fréquente
3. Ligne peu fréquente → Ligne fréquente
4. Ligne peu fréquente → Ligne peu fréquente

Cela représente une **lacune significative dans la littérature** qui pourrait justifier une recherche originale. Typiquement, en contexte urbain, un ligne est considérée fréquente à <= 10 min d'intervalle, alors qu'en contexte régional on peut aller jusqu'à 15 min et en contexte longue distance ou interurbain, on peut pousser jusqu'à 30 min d'intervalle.

### Cadre théorique

Sur la base de recherches connexes, nous pouvons développer un cadre théorique :

#### Composantes de la désutilité de correspondance dépendante de la fréquence

1. **Le temps d'attente à la correspondance** dépend de l'**intervalle de la ligne de destination**
2. **L'anxiété/incertitude** augmente lorsque la **ligne de destination est peu fréquente**
3. **Le risque de connexion manquée** dépend de la fiabilité des deux lignes
4. **La coordination des horaires** est plus critique pour les services peu fréquents

#### Modèle proposé

Désutilité totale de correspondance par combinaison de fréquences :

```
Desutilite_Correspondance(freq_origine, freq_dest) =
    PCP_base
    + α_attente × Attente_Prevue(intervalle_dest)
    + Facteur_Anxiete(freq_dest)
    + Bonus_Coordination(si_correspondance_coordonnee)
```

Où :
- **Attente_Prevue(intervalle_dest)** dépend si la destination est fréquente ou basée sur les horaires
- **Facteur_Anxiete** augmente pour les services de destination peu fréquents

#### Valeurs de paramètres proposées

Basées sur la synthèse de recherches connexes et le raisonnement théorique :

| Type de correspondance | PCP (min) | Attente prévue | Facteur anxiété | Total (approx) |
|-----------------------|-----------|----------------|-----------------|----------------|
| Fréquent → Fréquent | 5–8 | 0,5 × H_dest (2–5 min) | Faible (+0–2 min) | **7–15 min** |
| Fréquent → Peu fréquent | 8–12 | 0,25 × H_dest + marge (5–15 min) | Élevé (+5–10 min) | **18–37 min** |
| Peu fréquent → Fréquent | 5–8 | 0,5 × H_dest (2–5 min) | Faible (+0–2 min) | **7–15 min** |
| Peu fréquent → Peu fréquent | 8–12 | Dépend de la coordination | Très élevé (+10–15 min) | **20–40+ min** |

**Constat clé du blog Human Transit :** *« Je ne penserais rien à faire une correspondance d'une ligne nord-sud à 20 minutes d'intervalle vers une ligne est-ouest à 4 minutes d'intervalle, mais je considérerais l'inverse plus attentivement. »* Cela confirme la perception asymétrique basée sur la fréquence de la ligne de destination.

#### Seuils de fréquence

| Classification | Intervalle | Contextes typiques |
|---------------|-----------|-------------------|
| Haute fréquence | ≤ 10 min | Métro urbain dense, BHNS, bus fréquent |
| Fréquence moyenne | 10–20 min | La plupart des lignes de bus urbain |
| Basse fréquence | 20–30 min | Lignes de banlieue |
| Très basse fréquence | > 30 min | Rural, certains régionaux |

#### Correspondances coordonnées

Lorsque les correspondances sont **coordonnées/programmées** :
- Pénalité de temps d'attente → quasi nulle (attente de la connexion)
- Facteur anxiété → réduit
- PCP base → reste (toujours une perturbation)

```
Cout_Correspondance_Coordonnee ≈ PCP_base + α_marche × Marche_Correspondance + attente_minimale
```

La recherche sur les systèmes allemands « Integrale Taktfahrplan » (horaire intégré) montre que les correspondances coordonnées peuvent réduire la pénalité totale de correspondance de 60–80%.

#### Lien avec les horaires intégrés (Integraler Taktfahrplan)

La recherche sur les systèmes d'horaires intégrés suisses et allemands montre que les correspondances coordonnées peuvent réduire la pénalité totale de correspondance de **60–80 %**.

| Paramètre | Sans coordination | Avec coordination | Réduction |
|-----------|-------------------|-------------------|-----------|
| Temps d'attente | H/2 (ex : 30 min) | 3-8 min | 73-90 % |
| Anxiété/incertitude | Élevée (+5-10 min) | Faible (+0-2 min) | 80 % |
| PCP base | 10-12 min | 6-8 min | 33 % |
| **Total** | 45-52 min | 9-18 min | **65-80 %** |

Le « principe de symétrie » utilisé dans les horaires intégrés européens exige que les temps de parcours des lignes soient conçus comme des multiples de H/2 moins le temps de marge. Les durées de trajet optimales pour un service horaire sont d'environ 28, 58 ou 88 minutes.

Voir aussi : [Documentation - Horaires intégrés et cadencés](Documentation-%E2%80%90-Horaires-int%C3%A9gr%C3%A9s-et-cadenc%C3%A9s)

### Recommandation d'implémentation pour Transition

Pour une implémentation initiale, Claude AI Opus 4.5 recommande un **modèle dépendant de la fréquence de destination** :

```python
def penalite_correspondance(intervalle_origine, intervalle_dest, marche_correspondance, est_coordonnee=False):
    # PCP de base dépend de la fréquence de destination
    if intervalle_dest <= 10:
        pcp_base = 6  # minutes
        anxiete = 1   # minutes
    elif intervalle_dest <= 20:
        pcp_base = 8
        anxiete = 4
    else:
        pcp_base = 10
        anxiete = 8

    # Temps d'attente à la correspondance
    if intervalle_dest <= 12:
        # Fréquent : arrivée aléatoire
        attente_prevue = 0.5 * intervalle_dest
    else:
        # Peu fréquent : coordonné avec l'horaire
        attente_prevue = 0.25 * intervalle_dest + 3  # +3 min marge

    # Appliquer la réduction de correspondance coordonnée
    if est_coordonnee:
        attente_prevue = 2  # minimale
        anxiete = 0

    # Pénalité totale
    total = pcp_base + (2.0 * attente_prevue) + (1.8 * marche_correspondance) + anxiete

    return total
```

### 8.1 Correspondances coordonnées et horaires intégrés (Taktfahrplan)

#### Définition

Les correspondances coordonnées (pulse scheduling / timed transfers) sont des systèmes où les véhicules de plusieurs lignes sont planifiés pour arriver simultanément aux points de correspondance, minimisant ainsi le temps d'attente des passagers. Combinés avec les horaires cadencés (Taktfahrplan), où les départs ont lieu à des intervalles réguliers (par exemple, :15, :45 chaque heure), ces systèmes créent des réseaux intégrés à la fois mémorables et efficaces.

#### Impact sur la fonction de coût généralisé

**Sans coordination :** Attente moyenne en correspondance = H/2 (30 min pour un service horaire)

**Avec coordination :** Attente moyenne en correspondance = Marge/2 (typiquement 3-8 min)

Réductions documentées :
- Temps d'attente en correspondance : **-60 % à -85 %**
- Pénalité pure de correspondance : **-10 % à -30 %** (anxiété réduite)
- Pénalité de fiabilité : **-20 % à -50 %**
- Probabilité de connexion : Améliorée à **95-98 %**

Pour les services horaires, cela se traduit par **22-27 minutes équivalentes économisées par correspondance**.

#### Formule du temps d'attente espéré avec coordination

```python
from scipy.stats import norm
from math import sqrt

def attente_correspondance_coordonnee(
    marge: float,              # Marge planifiée (min)
    sigma_alimenteur: float,   # Écart-type d'arrivée du véhicule alimenteur
    sigma_connecteur: float,   # Écart-type de départ du véhicule connecteur
    intervalle: float          # Intervalle si correspondance manquée
) -> float:
    """
    Calcule le temps d'attente espéré à un point de correspondance coordonnée,
    en tenant compte de la probabilité de manquer la correspondance.
    """
    sigma_combine = sqrt(sigma_alimenteur**2 + sigma_connecteur**2)
    prob_manquee = 1 - norm.cdf(marge / sigma_combine)

    attente_si_reussie = marge / 2
    attente_si_manquee = marge + intervalle / 2

    return (1 - prob_manquee) * attente_si_reussie + prob_manquee * attente_si_manquee
```

#### Recommandation de marge (buffer)

**Marge optimale = 1,5 à 2,0 × σ_combiné** (typiquement 2-6 minutes)

| Fiabilité du système | σ_combiné | Marge recommandée | Probabilité de connexion |
|----------------------|-----------|-------------------|-------------------------|
| Élevée (rail suisse) | 1-2 min | 3-4 min | 97-99 % |
| Moyenne (bus urbain) | 2-3 min | 4-6 min | 93-97 % |
| Faible (circulation mixte) | 3-5 min | 5-8 min | 85-93 % |

#### Exemples mondiaux

| Pays | Système | Mise en œuvre | Caractéristiques clés |
|------|---------|---------------|----------------------|
| Suisse | Taktfahrplan intégré | Depuis 1982 | 98 % de fiabilité des connexions, tous modes coordonnés |
| Allemagne | Deutschlandtakt | En développement (cible 2070) | Investissement de 50-60 Mrd €, pulse interurbain de 30 min |
| Pays-Bas | Intégration multi-pôles | Depuis 1970 | Chaque gare ≥2×/heure depuis 2014 |
| États-Unis | Correspondance coordonnée (bus) | Diverses villes | Portland (1979), Ann Arbor, Boulder |

#### Indicateur d'implémentation pour Transition

Lorsqu'une correspondance est identifiée comme **coordonnée**, appliquer les ajustements suivants :

```python
def penalite_correspondance_avec_coordination(
    penalite_base: float,
    marche_correspondance: float,
    intervalle_dest: float,
    est_coordonnee: bool = False,
    marge: float = 4.0
) -> float:

    if est_coordonnee:
        # Correspondance coordonnée : attente minimale, anxiété réduite
        attente_prevue = marge / 2  # ~2 min au lieu de H/2
        facteur_anxiete = 0  # Éliminé
        reduction_pcp = 0.7  # 30 % de réduction de la pénalité pure
    else:
        # Correspondance standard
        if intervalle_dest <= 12:
            attente_prevue = 0.5 * intervalle_dest
        else:
            attente_prevue = 0.25 * intervalle_dest + 3
        facteur_anxiete = 4 if intervalle_dest <= 20 else 8
        reduction_pcp = 1.0

    pcp_base = 8 * reduction_pcp
    total = pcp_base + (2.0 * attente_prevue) + (1.8 * marche_correspondance) + facteur_anxiete

    return total
```

Voir aussi : [Documentation - Horaires intégrés et cadencés](Documentation-%E2%80%90-Horaires-int%C3%A9gr%C3%A9s-et-cadenc%C3%A9s)

---

## 9. Valeur du temps

### Objectif

La valeur du temps (VT) convertit les coûts monétaires (tarifs) en équivalents temps, permettant la comparaison d'alternatives avec différentes structures tarifaires.

### Résumé par pays

| Pays | Professionnel ($/h) | Domicile-travail ($/h) | Loisirs ($/h) | Année |
|------|-------------------|----------------------|---------------|-------|
| États-Unis (USDOT) | 25,40 $ | ~14,10 $ (tous motifs) | 13,60 $ | 2016 |
| France (Urbain) | 17,50 € | 10,00 € | 6,80 € | 2013 |
| France (Île-de-France) | 22,30 € | 12,60 € | 8,70 € | 2013 |
| France (Rail) | 25,40 € | — | — | 2013 |
| Royaume-Uni | 25,47 £ | Variable | Variable | 2017 |
| Australie | ~19 A$ (40% salaire moyen) | Similaire | Plus bas | 2025 |
| Nouvelle-Zélande | — | 8,16 NZ$ (assis) | 6,61 NZ$ | 2024 |
| Pays-Bas | 9,25 € (tous modes) | — | — | 2022 |

### Relation avec les salaires

La règle commune est :
- **Déplacements professionnels :** VT ≈ **100% du taux de salaire** (temps de l'employeur)
- **Domicile-travail :** VT ≈ **50–70% du taux de salaire**
- **Loisirs :** VT ≈ **35–50% du taux de salaire**

### Élasticité au revenu

La VT augmente avec le revenu, avec une élasticité d'environ **0,7–0,9** par rapport au PIB ou aux salaires moyens. Les valeurs doivent être mises à jour périodiquement.

### Valeur par défaut recommandée pour Transition

Pour les applications nord-américaines : **15–18 $ CAD/heure** (environ 50% du salaire médian)

Pour la conversion tarif-temps : `Equivalent_temps_tarif = Tarif / (VT / 60)`

---

## 10. Affluence et confort

### Multiplicateurs d'affluence

L'affluence augmente le temps en véhicule perçu, particulièrement en position debout.

#### Résumé des valeurs

| Source | Condition | Multiplicateur | Méthode |
|--------|-----------|---------------|---------|
| Méta-analyse UK | Assis (bondé) | 1,19× | Mixte |
| Méta-analyse UK | Debout (moyenne) | 2,32× | Mixte |
| MTR Hong Kong | Debout base | 1,265× | PR |
| MTR Hong Kong | Par passager/m² | +0,119× | PR |
| MRT Singapour | Debout base | 1,18–1,24× | PR |
| MRT Singapour | Par passager/m² | +0,18× | PR |
| Pays-Bas | Debout base | 1,16× | PR |
| Pays-Bas | Par passager/m² | +0,06× | PR |
| Londres (post-COVID) | Debout | 1,42+× | PR |
| Métro Paris (PS) | À 125% de charge | 1,27× | PS |

#### Formules CGSP françaises

```
Assis (avec voyageurs debout présents) : K = 1,00 + 0,08 × p
Debout : K = 1,25 + 0,09 × p
```

Où p = passagers debout par m²

#### Approximation basée sur le taux de charge

Pour une implémentation pratique :

| Taux de charge | Multiplicateur assis | Multiplicateur debout |
|---------------|---------------------|----------------------|
| ≤75% | 1,00 | S/O |
| 100% | 1,05–1,10 | S/O |
| 125% | 1,15–1,20 | 1,25–1,35 |
| 150% | 1,25–1,35 | 1,40–1,55 |
| 200% | 1,35–1,50 | 1,55–1,80 |
| 250%+ | 1,45–1,65 | 1,80–2,50 |

### Autres facteurs de confort

Au-delà de l'affluence, les facteurs de confort incluent :
- **Probabilité de disponibilité de siège**
- **Climatisation** (chauffage/AC)
- **Disponibilité Wi-Fi/espace de travail** (particulièrement interurbain)
- **Douceur du trajet** (rail vs. bus)

Ceux-ci sont généralement capturés dans les CSA plutôt que par des multiplicateurs explicites.

---

## 11. Fiabilité

### Ratio de fiabilité

Le **ratio de fiabilité (RF)** exprime la valeur de réduire la variabilité du temps de trajet par rapport à réduire le temps de trajet moyen :

```
RF = Valeur de la fiabilité / Valeur du temps de trajet
```

### Résumé des valeurs

| Contexte | RF | Source |
|----------|-----|--------|
| Transport public local (NL) | 0,65 | 2022 |
| Navetteurs rail | 0,4–0,8 | Diverses |
| Voiture (professionnel) | 0,21 | Pays-Bas |
| Plage générale | 0,2–2,0 | Méta-analyses |

### Décalage horaire

Le décalage horaire distingue l'arrivée anticipée vs. tardive :

| Composante | Poids (relatif à la VTT) |
|-----------|-------------------------|
| Décalage horaire anticipé (DHA) | 0,5–0,8× |
| Décalage horaire tardif (DHT) | 1,5–3,0× |
| Pénalité d'arrivée tardive (fixe) | Variable (dépend du contexte) |

L'asymétrie reflète que l'**arrivée tardive entraîne des conséquences plus importantes** que l'arrivée anticipée pour la plupart des motifs de déplacement.

### Indice de marge

```
Indice_Marge = (95ème percentile temps de trajet − Temps de trajet moyen) / Temps de trajet moyen
```

Un indice de marge de 40% pour un trajet moyen de 20 minutes signifie que les voyageurs doivent prévoir **28 minutes** pour assurer une arrivée à l'heure dans 95% des cas.

---

## 12. Constantes spécifiques aux modes

### Constantes spécifiques aux alternatives (CSA)

Les CSA capturent les **attributs de mode non mesurés** qui affectent le choix au-delà des variables explicites de temps/coût :
- Confort et prestige
- Habitude et familiarité
- Sécurité perçue
- Conditions environnementales

### Caractéristiques importantes

- Les CSA **ne peuvent pas être transférées** entre contextes — elles doivent être calibrées localement
- Les CSA sont généralement **relatives à un mode de référence** (souvent la voiture particulière)
- CSA positive = le mode est préféré au-delà de ses attributs mesurés
- CSA négative = le mode est moins préféré

### Tendances typiques

| Mode | Signe typique de la CSA | Notes |
|------|------------------------|-------|
| Métro/Rail | Positif à neutre | Souvent préféré au bus |
| Tramway | Positif | « Prime rail » |
| Bus (standard) | Négatif | Référence ou en dessous |
| Bus (BHNS/premium) | Moins négatif à neutre | Meilleure image |
| Voiture particulière | Souvent référence (0) | Ou positif |

---

## 13. Tableaux récapitulatifs des paramètres par région

### Amérique du Nord (valeurs par défaut recommandées)

| Paramètre | Valeur recommandée | Plage plausible |
|-----------|-------------------|-----------------|
| Multiplicateur temps d'attente | 2,0× TEV | 1,75–2,5× |
| Multiplicateur temps de marche | 2,0× TEV | 1,5–2,5× |
| Pénalité de correspondance (bus-bus) | 15 minutes | 10–20 |
| Pénalité de correspondance (rail-rail) | 10 minutes | 5–15 |
| Pénalité de correspondance (bus-rail) | 12 minutes | 8–18 |
| Valeur du temps | 15–18 $ CAD/heure | Ajustement régional |
| Affluence (debout) | 1,5× TEV assis | 1,3–2,0× |

### Europe (basé sur la méta-analyse Wardman)

| Paramètre | Valeur recommandée | Notes |
|-----------|-------------------|-------|
| Multiplicateur temps d'attente | 1,5× TEV | UK utilise 2,5× |
| Multiplicateur temps de marche | 1,5× TEV (urbain) | 1,7× interurbain |
| Pénalité de correspondance | 10–15 minutes | Dépend du contexte |
| Affluence (assis, p debout/m²) | 1,0 + 0,08p | Formule française |
| Affluence (debout, p/m²) | 1,25 + 0,09p | Formule française |

### Asie-Pacifique (urbain dense)

Basé sur les études PR de Hong Kong, Singapour, Tokyo :

| Paramètre | Valeur recommandée | Source |
|-----------|-------------------|--------|
| Multiplicateur de base debout | 1,25× | Études PR HK/SG |
| Incrément affluence | +0,15× par pax/m² | Moyenne PR |
| Multiplicateur temps d'attente | 1,5–2,0× | ATAP |
| Multiplicateur temps de marche | 1,5× | ATAP |

---

## 14. Recommandations d'implémentation pour Transition

### Fonction de coût modulaire

Implémenter une fonction de coût généralisé flexible et configurable (recommandé par Claude AI Opus 4.5) :

```python
class ConfigCoutGeneralise:
    # Multiplicateurs de temps (relatifs au TEV)
    mult_attente: float = 2.0
    mult_marche: float = 2.0

    # Paramètres de correspondance
    penalite_correspondance_meme_mode: float = 8.0  # minutes
    penalite_correspondance_inter_mode: float = 12.0
    penalite_correspondance_mauvaise_installation: float = 15.0

    # Ajustements basés sur la fréquence
    seuil_freq_haute: int = 10  # minutes
    seuil_freq_moyenne: int = 20

    # Valeur du temps
    vt_par_heure: float = 16.0  # $/heure

    # Affluence
    affluence_debout_base: float = 1.25
    affluence_increment_par_pax_m2: float = 0.15

def calculer_cout_generalise(
    tev: float,
    marche_acces: float,
    marche_sortie: float,
    attente_initiale: float,
    correspondances: list[InfoCorrespondance],
    tarif: float,
    facteur_affluence: float,
    config: ConfigCoutGeneralise
) -> float:

    cg = tarif / (config.vt_par_heure / 60)  # Tarif en minutes
    cg += tev * facteur_affluence
    cg += config.mult_marche * (marche_acces + marche_sortie)
    cg += config.mult_attente * attente_initiale

    for correspondance in correspondances:
        cg += calculer_cout_correspondance(correspondance, config)

    return cg
```

### Décisions clés d'implémentation

1. **Attente basée sur l'intervalle vs. basée sur les horaires :**
   - Utiliser `0,5 × intervalle` pour les services ≤ 10 min
   - Utiliser `0,25 × intervalle + 3` pour les services > 20 min
   - Interpoler pour les intervalles intermédiaires

2. **Intégration de l'affluence :**
   - Pour l'affectation : utiliser une rétroaction itérative
   - Pour l'accessibilité : utiliser des estimations moyennes d'affluence en pointe

3. **Pénalités de correspondance :**
   - Implémenter des pénalités spécifiques aux paires de modes
   - Considérer la fréquence de destination pour la composante d'attente
   - Permettre un indicateur de correspondance coordonnée pour réduire la pénalité

4. **Tests de sensibilité :**
   - Tester les conceptions contre des variations de paramètres de ±20%
   - Prioriser les conceptions robustes

5. **Calibration locale :**
   - Calibrer les CSA pour correspondre aux parts modales observées
   - Ajuster les multiplicateurs uniquement dans les plages empiriquement supportées

### Format de fichier de configuration des paramètres recommandé par Claude AI Opus 4.5

```yaml
cout_generalise:
  # Référence : TEV = 1.0
  multiplicateurs:
    marche_acces: 2.0
    marche_sortie: 2.0
    marche_correspondance: 2.2
    attente_initiale: 2.0
    attente_correspondance: 2.2

  penalites_correspondance:
    base:
      bus_vers_bus: 12
      rail_vers_rail: 8
      bus_vers_rail: 10
      rail_vers_bus: 12
    ajustement_frequence:
      vers_peu_frequent_ajouter: 5  # minutes ajoutées si intervalle dest > 15
    ajustement_qualite:
      quai_a_quai: -5
      exterieur_non_abrite: +5

  valeur_du_temps:
    defaut_par_heure: 16.0
    devise: CAD

  affluence:
    methode: taux_charge  # ou 'densite'
    assis_base: 1.0
    debout_base: 1.3
    increment_par_10pct_sur_capacite: 0.05

  # Configuration des correspondances coordonnées
  correspondances_coordonnees:
    activer: true
    marge_defaut: 4  # minutes
    reduction_anxiete: 0.8  # 80 % de réduction si coordonnée
    reduction_attente: 0.75  # 75 % de réduction si coordonnée
    reduction_pcp: 0.7  # 30 % de réduction de la pénalité pure

    # Identification des pôles d'échanges coordonnés
    poles_coordonnes:
      - nom: "Gare Centrale"
        lignes: ["L1", "L2", "L3"]
        minute_pulse: 0  # Arrivées à :57-:59, départs à :01-:03
        temps_marge: 4
      - nom: "Terminus Est"
        lignes: ["L2", "L5", "L7"]
        minute_pulse: 30  # Décalage de la demi-heure
        temps_marge: 5

    # Détection automatique basée sur l'analyse des horaires
    detection_auto:
      activer: true
      seuil_marge_max: 8  # minutes - temps max entre arrivée et départ pour être considéré coordonné
      services_min_par_heure: 1  # fréquence minimale à analyser
```

---

## 15. Références

### Articles académiques et articles de revues

<a id="ref-abrantes2011"></a>
Abrantes, P. A. L., & Wardman, M. R. (2011). Meta-analysis of UK values of travel time: An update. *Transportation Research Part A: Policy and Practice*, 45(1), 1–17. https://doi.org/10.1016/j.tra.2010.08.003

<a id="ref-ansari2020"></a>
Ansari Esfeh, M., Wirasinghe, S. C., Saidi, S., & Kattan, L. (2020). Waiting time and headway modelling for urban transit systems – a critical review and proposed approach. *Transport Reviews*, 41(2), 141–163. https://doi.org/10.1080/01441647.2020.1806942

<a id="ref-ansari2021"></a>
Ansari Esfeh, M., Kattan, L., Lam, W. H. K., Salari, M., & Ansari Esfe, R. (2021). Waiting time and headway modeling considering unreliability in transit service. *Transportation Research Part A: Policy and Practice*, 155, 166–182. https://doi.org/10.1016/j.tra.2021.11.005

<a id="ref-brands2022"></a>
Brands, T., Dixit, M., & van Oort, N. (2022). Perceived and actual travel times in a multi-modal urban public transport network: Comparing survey and AVL data. *Public Transport*, 14, 315–334. https://doi.org/10.1007/s12469-022-00298-0

<a id="ref-cheng2016"></a>
Cheng, Y.-H., & Tseng, W.-C. (2016). Exploring the effects of perceived values, free bus transfer, and penalties on intermodal metro–bus transfer users' intention. *Transport Policy*, 47, 61–71. https://doi.org/10.1016/j.tranpol.2015.12.001

<a id="ref-fan2016"></a>
Fan, Y., Guthrie, A., & Levinson, D. (2016). Waiting time perceptions at transit stops and stations: Effects of basic amenities, gender, and security. *Transportation Research Part A: Policy and Practice*, 88, 251–264. https://doi.org/10.1016/j.tra.2016.04.012

<a id="ref-garcia2018"></a>
García-Martínez, A., Cascajo, R., Jara-Díaz, S. R., Chowdhury, S., & Monzón, A. (2018). Transfer penalties in multimodal public transport networks. *Transportation Research Part A: Policy and Practice*, 114, 52–66. https://doi.org/10.1016/j.tra.2018.01.016

<a id="ref-guo2004"></a>
Guo, Z., & Wilson, N. H. M. (2004). Assessment of the transfer penalty for transit trips: A GIS-based disaggregate modeling approach. *Transportation Research Record: Journal of the Transportation Research Board*, 1872(1), 10–18. https://doi.org/10.3141/1872-02

<a id="ref-guo2011"></a>
Guo, Z., & Wilson, N. H. M. (2011). Assessing the cost of transfer inconvenience in public transport systems: A case study of the London Underground. *Transportation Research Part A: Policy and Practice*, 45(2), 91–104. https://doi.org/10.1016/j.tra.2010.11.002

<a id="ref-hadas2019"></a>
Hadas, Y., & Ceder, A. (2019). Public transport accessibility measure based on weighted door to door travel time. *Computers, Environment and Urban Systems*, 74, 87–100. https://doi.org/10.1016/j.compenvurbsys.2018.12.006

<a id="ref-hoogendoorn2005"></a>
Hoogendoorn-Lanser, S., van Nes, R., & Bovy, P. H. L. (2005). Path size modeling in multimodal route choice analysis. *Transportation Research Record: Journal of the Transportation Research Board*, 1921(1), 27–34. https://doi.org/10.1177/0361198105192100104

<a id="ref-hoogendoorn2006"></a>
Hoogendoorn-Lanser, S., van Nes, R., & Bovy, P. H. L. (2006). Modelling route choice behaviour in multi-modal transport networks. *Transportation*, 33(1), 3–28. https://doi.org/10.1007/s11116-004-7963-2

<a id="ref-hoogendoorn2006b"></a>
Hoogendoorn-Lanser, S., van Nes, R., & Hoogendoorn, S. P. (2006). Modeling transfers in multimodal trips: Explaining correlations. *Transportation Research Record: Journal of the Transportation Research Board*, 1985(1), 144–153. https://doi.org/10.1177/0361198106198500117

<a id="ref-jara2022"></a>
Jara-Díaz, S. R., Monzón, A., Cascajo, R., & García-Martínez, A. (2022). An international time equivalency of the pure transfer penalty in urban transit trips: Closing the gap. *Transport Policy*, 125, 48–55. https://doi.org/10.1016/j.tranpol.2022.05.012

<a id="ref-leurent2022"></a>
Leurent, F. (2022). How do individual walk lengths and speeds, together with alighting flow, determine the platform egress times of train users? *Journal of Advanced Transportation*, 2022, Article 3633293. https://doi.org/10.1155/2022/3633293

<a id="ref-litman2023"></a>
Litman, T. (2023). *Valuing transit service quality improvements*. Victoria Transport Policy Institute. https://www.vtpi.org/traveltime.pdf

<a id="ref-paris2022"></a>
Luo, D., Bonnetain, L., Cats, O., & van Lint, J. W. C. (2022). Estimation of transfer time from multimodal transit services in the Paris region. *Transportation Research Procedia*, 62, 593–600. https://doi.org/10.3390/futuretransp2040049

<a id="ref-moyano2019"></a>
Moyano, A., Moya-Gómez, B., & Gutiérrez, J. (2019). Access and egress times to high-speed rail stations: A spatiotemporal accessibility analysis. *Journal of Transport Geography*, 73, 84–93. https://doi.org/10.1016/j.jtrangeo.2018.10.010

<a id="ref-schakenbos2016"></a>
Schakenbos, R., La Paix, L., Nijenstein, S., & Geurs, K. T. (2016). Valuation of a transfer in a multimodal public transport trip. *Transport Policy*, 46, 72–81. https://doi.org/10.1016/j.tranpol.2015.11.008

<a id="ref-wardman2001"></a>
Wardman, M. (2001). A review of British evidence on time and service quality valuations. *Transportation Research Part E: Logistics and Transportation Review*, 37(2–3), 107–128. https://doi.org/10.1016/S1366-5545(00)00012-0

<a id="ref-wardman2004"></a>
Wardman, M. (2004). Public transport values of time. *Transport Policy*, 11(4), 363–377. https://doi.org/10.1016/j.tranpol.2004.05.001

<a id="ref-wardman2011"></a>
Wardman, M., & Whelan, G. (2011). Twenty years of rail crowding valuation studies: Evidence and lessons from British experience. *Transport Reviews*, 31(3), 379–398. https://doi.org/10.1080/01441647.2010.519127

<a id="ref-wardman2022"></a>
Wardman, M., Toner, J., & Fearnley, N. (2022). Meta-analysis of British time-related demand elasticity evidence: An update. *Transportation Research Part A: Policy and Practice*, 157, 1–18. https://doi.org/10.1016/j.tra.2022.01.021

<a id="ref-worldbank2024"></a>
World Bank. (2024). *Meta-analysis of the value of travel time savings in low- and middle-income countries*. Washington, DC: World Bank Group. https://documents1.worldbank.org/curated/en/099032124211022462/pdf/P1775471cf971e0ee1becd1a1faab55d1d7.pdf

<a id="ref-yap2022a"></a>
Yap, M., Cats, O., & van Arem, B. (2022). Perception of overlap in multi-modal urban transit route choice. *Transportmetrica A: Transport Science*, 18(3), 1374–1399. https://doi.org/10.1080/23249935.2021.2005180

<a id="ref-yap2022b"></a>
Yap, M., Luo, D., van Oort, N., & Cats, O. (2022). Evaluating the impact of waiting time reliability on route choice using smart card data. *Transportmetrica A: Transport Science*, 19(2). https://doi.org/10.1080/23249935.2022.2028929

<a id="ref-zhang2024"></a>
Zhang, J., Li, X., Shen, X., & Liu, Z. (2024). Understanding heterogeneous passenger route choice in municipal rail transit with express and local trains: An empirical study in Shanghai. *Urban Rail Transit*, 10, 96–112. https://doi.org/10.1007/s40864-024-00214-8

### Guides de planification et normes techniques

<a id="ref-atap2025"></a>
Australian Transport Assessment and Planning (ATAP). (2025). *Travel demand modelling guidelines, Appendix B: Mode-specific parameters*. Transport and Infrastructure Council. https://www.atap.gov.au/

<a id="ref-cgsp2013"></a>
Commissariat Général à la Stratégie et à la Prospective (CGSP). (2013). *Éléments pour une révision de la valeur du temps*. Paris : France Stratégie. https://www.strategie.gouv.fr/

<a id="ref-cmap2022"></a>
Chicago Metropolitan Agency for Planning (CMAP). (2022). *ActivitySim activity-based model technical description*. Chicago, IL: CMAP. https://cmap.illinois.gov/

<a id="ref-tcrp2013"></a>
Transportation Research Board. (2013). *TCRP Report 95: Transit Cooperative Research Program – Traveler response to transportation system changes*. Washington, DC: National Academies Press. https://www.trb.org/Publications/Blurbs/169437.aspx

<a id="ref-tfresource"></a>
Travel Forecasting Resource. (s.d.). *Transit path parameters*. TFResource.org. https://tfresource.org/topics/Transit_Path_Parameters

<a id="ref-usdot2016"></a>
U.S. Department of Transportation. (2016). *Revised departmental guidance on valuation of travel time in economic analysis*. Washington, DC: Office of the Secretary. https://www.transportation.gov/sites/dot.gov/files/docs/2016%20Revised%20Value%20of%20Travel%20Time%20Guidance.pdf

<a id="ref-webtag2017"></a>
UK Department for Transport. (2017). *TAG data book* (WebTAG). Transport Analysis Guidance. https://www.gov.uk/government/publications/tag-data-book

### Horaires intégrés et correspondances coordonnées

Abkowitz, M., Josef, R., Tozzi, J., & Driscoll, M. K. (1987). Operational feasibility of timed transfer in transit systems. *Journal of Transportation Engineering*, 113(2), 168–177. https://doi.org/10.1061/(ASCE)0733-947X(1987)113:2(168)

Ceder, A., Golany, B., & Tal, O. (2001). Creating bus timetables with maximal synchronization. *Transportation Research Part A: Policy and Practice*, 35(10), 913–928. https://doi.org/10.1016/S0965-8564(00)00032-X

Daganzo, C. F., & Anderson, P. (2016). Coordinated transit scheduling. *Transportation Science*, 50(3), 1084–1096.

Kyte, M., Stoner, J., & Cryer, J. (1982). *A time-transfer system for public transit*. U.S. Urban Mass Transportation Administration. https://trid.trb.org/view/183344

Müller, T. H. J., & Furth, P. G. (2009). Transfer scheduling and control to reduce passenger waiting time. *Transportation Research Record: Journal of the Transportation Research Board*, 2112(1), 111–118. https://doi.org/10.3141/2112-14

Schöbel, A. (2012). Line planning in public transportation: Models and methods. *OR Spectrum*, 34(3), 491–510. https://doi.org/10.1007/s00291-011-0251-6

Wong, R. C. W., Yuen, T. W. Y., Fung, K. W., & Leung, J. M. Y. (2008). Optimizing timetable synchronization for rail mass transit. *Transportation Science*, 42(1), 57–69. https://doi.org/10.1287/trsc.1070.0200

### Ressources en ligne sur les horaires intégrés

de Kemmeter, F. (2023). The integrated clockface timetable. *Mediarail.be*. https://mediarail.wordpress.com/integrated-clockface-timetable/

Levy, A. (2019). The Swiss-German model of public transport. *Pedestrian Observations*. https://pedestrianobservations.com/

Walker, J. (2012). Timed connections vs. high frequency. *Human Transit*. https://humantransit.org/

### Autres sources

<a id="ref-humantransit"></a>
Walker, J. (s.d.). Transfer penalties and connections. *Human Transit* [Blog]. https://humantransit.org/

<a id="ref-pedestrianobs"></a>
Levy, A. (s.d.). Frequency is relative. *Pedestrian Observations* [Blog]. https://pedestrianobservations.com/

<a id="ref-zukunft"></a>
Zukunft Mobilität. (s.d.). *Umsteigewiderstände zwischen ÖPNV und Zubringerdiensten* [Résistances aux correspondances entre transport public et services de rabattement]. https://www.zukunft-mobilitaet.net/

---

## Annexe : Carte de référence rapide des paramètres

### Pour une implémentation rapide

| Paramètre | Conservateur | Modéré | Agressif |
|-----------|-------------|--------|----------|
| Mult. attente (initiale) | 2,5× | 2,0× | 1,5× |
| Mult. attente (correspondance) | 2,8× | 2,2× | 1,7× |
| Mult. marche (accès/sortie) | 2,5× | 2,0× | 1,5× |
| Mult. marche (correspondance) | 3,0× | 2,2× | 1,7× |
| Pénalité correspondance (bonne) | 8 min | 10 min | 5 min |
| Pénalité correspondance (moyenne) | 15 min | 12 min | 8 min |
| Pénalité correspondance (mauvaise) | 20 min | 18 min | 12 min |
| VT (CAD/heure) | 12 $ | 16 $ | 20 $ |

**Conservateur :** Multiplicateurs plus élevés → pénalise davantage le temps hors véhicule → favorise les itinéraires directs

**Agressif :** Multiplicateurs plus bas → réseaux basés sur les correspondances plus compétitifs

---
