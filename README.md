# P9 – Analysez les ventes d'une librairie avec R ou Python

<img src="./Visuels/Logo_Lapage.png" width="220" alt="Logo de la librairie fictive Lapage">

**Analyse des performances commerciales et des comportements clients | Parcours Data Analyst – OpenClassrooms | Septembre 2026**

*Cas professionnel fictif réalisé dans le cadre de la formation, dans la version du projet consacrée à la librairie Lapage.*

## Sommaire

1. [Contexte et besoins métiers](#1-contexte-et-besoins-métiers)
2. [Données et périmètre](#2-données-et-périmètre)
3. [Démarche et méthodologie](#3-démarche-et-méthodologie)
4. [Outils et technologies](#4-outils-et-technologies)
5. [Résultats de l'analyse](#5-résultats-de-lanalyse)
6. [Impact métier et recommandations](#6-impact-métier-et-recommandations)
7. [Limites et prochaines pistes](#7-limites-et-prochaines-pistes)
8. [Compétences mobilisées](#8-compétences-mobilisées)
9. [Livrables et preuves associées](#9-livrables-et-preuves-associées)

---

## 1. Contexte et besoins métiers

Lapage, librairie disposant de plusieurs points de vente physiques, a développé une activité de vente en ligne. L'équipe Marketing souhaite dresser un bilan des deux premières années de cette activité et mieux comprendre les comportements d'achat afin d'orienter ses décisions commerciales.

La mission comprend deux volets complémentaires :

- **Performance commerciale :** analyser le chiffre d'affaires, l'évolution temporelle des ventes, les catégories de produits, les références les plus et les moins vendues, ainsi que la concentration du chiffre d'affaires.
- **Comportements clients :** tester cinq hypothèses portant sur les liens entre les caractéristiques démographiques des clients, leurs habitudes d'achat et les catégories de livres.

Les résultats et les recommandations sont destinés au comité de direction.

## 2. Données et périmètre

| Fichier source | Contenu | Volumétrie |
|---|---|---:|
| Products | Identifiants des produits, prix et catégories | 3 286 références |
| Customers | Identifiants des clients, genre et année de naissance | 8 621 comptes |
| Transactions | Produits vendus, dates, identifiants des sessions et des clients | 1 048 575 lignes initiales |

Le périmètre couvre les ventes en ligne du **1er mars 2021 au 28 février 2023**. Après suppression de 361 041 lignes entièrement vides, normalisation des dates et contrôle des correspondances entre les fichiers, la table consolidée contient 687 534 lignes de vente exploitables.

Les quatre comptes présentant une activité d'achat atypiquement élevée sont isolés comme segment B2B potentiel. Le second notebook analyse les comportements des 8 596 autres clients acheteurs (640 734 lignes de vente).

## 3. Démarche et méthodologie

**Volet 1 – Préparation et analyse descriptive**

1. Explorer et fiabiliser les trois fichiers CSV : formats, types, valeurs manquantes, doublons et règles d'intégrité.
2. Consolider les fichiers par jointures externes et contrôler les correspondances à l'aide de l'indicateur de jointure. Identifier les produits jamais vendus et les clients sans achat.
3. Enrichir les données avec des variables temporelles et calculer les indicateurs globaux de performance.
4. Analyser l'évolution mensuelle du chiffre d'affaires avec une moyenne mobile de trois mois, puis approfondir l'anomalie d'octobre 2021 au niveau journalier.
5. Comparer les volumes et le chiffre d'affaires par catégorie et par référence, identifier les comptes atypiques (écart interquartile) et mesurer la concentration du chiffre d'affaires avec la courbe de Lorenz et l'indice de Gini.

**Volet 2 – Analyse bivariée et tests statistiques**

1. Exclure les quatre comptes atypiques pour étudier le comportement de la clientèle restante.
2. Construire une table agrégée par client : âge, nombre de sessions, montant total, nombre d'articles et panier moyen.
3. Choisir les tests en fonction de la nature des variables et vérifier les conditions d'application lorsque cela est nécessaire. Utiliser le khi-deux et le V de Cramér, les corrélations de Pearson et de Spearman, puis Kruskal-Wallis et le rapport de corrélation (êta-carré).
4. Interpréter conjointement les résultats statistiques et leur importance métier, identifier des profils clients et formuler des recommandations.

## 4. Outils et technologies

| Outil / méthode | Utilisation |
|---|---|
| Python, Jupyter Notebook | Analyse documentée et restitution des résultats |
| Pandas, NumPy | Nettoyage, jointures, agrégations et calculs |
| Matplotlib, Seaborn | Graphiques, séries temporelles, boxplots et nuages de points |
| SciPy (scipy.stats) | Tests statistiques, mesures d'association et contrôle des conditions d'application |
| Moyenne mobile, courbe de Lorenz, indice de Gini | Analyse temporelle et concentration du chiffre d'affaires |
| Google Slides / PowerPoint | Synthèse des analyses et présentation des recommandations au CODIR |

## 5. Résultats de l'analyse

### Performance commerciale

| Indicateur | Résultat |
|---|---:|
| Chiffre d'affaires cumulé | 12 027 663,10 € |
| Articles vendus | 687 534 |
| Sessions d'achat | 345 505 |
| Clients acheteurs | 8 600 |
| Panier moyen par session | 34,81 € |
| Références jamais vendues | 21 |
| Clients inscrits sans achat | 21 |

![Évolution mensuelle du chiffre d'affaires et moyenne mobile à trois mois](Visuels/vignette.png)

*Évolution du chiffre d'affaires – mars 2021 à février 2023.*

- Le chiffre d'affaires se situe globalement autour de 500 k€ par mois. En octobre 2021, les ventes de la catégorie 1 diminuent fortement, puis se redressent à partir du 28 octobre. La cause exacte reste à déterminer.
- La catégorie 0 représente 60,43 % des articles vendus ; la catégorie 1 est la première contributrice au chiffre d'affaires (40,14 %) ; la catégorie 2 représente 23,12 % du chiffre d'affaires pour seulement 5,31 % des volumes.
- Quatre comptes atypiques représentent 884 296,09 €, soit environ 7,4 % du chiffre d'affaires. Ils constituent un segment B2B potentiel à étudier.
- L'indice de Gini passe de 0,4419 pour l'ensemble des acheteurs à 0,3983 lorsque ces quatre comptes sont exclus.

### Comportements clients : cinq hypothèses étudiées

| Relation étudiée | Méthode | Résultats | Lecture métier |
|---|---|---|---|
| Genre / catégorie de livre | Khi-deux, V de Cramér | p ≈ 0,000012 ; V = 0,0059 | Association d'intensité négligeable, malgré la significativité nominale |
| Âge / fréquence d'achat | Pearson, Spearman | r = 0,164 ; ρ = 0,212 | Association positive faible |
| Âge / montant total des achats | Pearson, Spearman | r = -0,188 ; ρ = -0,185 | Association négative faible |
| Âge / panier moyen | Pearson, Spearman | r = -0,617 ; ρ = -0,701 | Association négative marquée |
| Âge / catégorie de livre | Kruskal-Wallis, êta-carré | p < 0,001 ; η² = 0,110 | Différences de distribution d'âge entre les catégories achetées |

Les résultats mettent notamment en évidence un panier moyen plus élevé chez les acheteurs jeunes et une variation des catégories achetées selon l'âge. Les constats sont issus du jeu de données étudié, sans établir de causalité.

## 6. Impact métier et recommandations

L'étude fournit des éléments d'aide à la décision pour le pilotage des ventes et l'orientation de la stratégie marketing.

**Recommandations proposées au CODIR :**

- Sécuriser le chiffre d'affaires des quatre comptes clés en vérifiant leur statut professionnel et en étudiant un accompagnement commercial dédié.
- Adapter l'offre et les communications aux comportements d'achat observés et tester les actions marketing avant leur généralisation.
- Suivre quotidiennement les indicateurs par catégorie pour détecter les baisses anormales et investiguer rapidement leur origine.
- Examiner les 21 références jamais vendues afin d'évaluer leur maintien au catalogue et étudier des actions d'activation pour les clients sans achat.
- Éviter une segmentation marketing fondée sur le genre, compte tenu de la très faible intensité de l'association observée.

Aucun impact commercial après mise en œuvre n'est mesuré : il s'agit de préconisations issues de l'analyse.

## 7. Limites et prochaines pistes

- Les résultats portent sur deux années de ventes et ne couvrent que l'activité e-commerce ; les tendances saisonnières nécessiteraient un historique plus long pour être confirmées. La dernière période est un mois de février de 28 jours : il convient de comparer les ventes journalières avant d'interpréter le recul mensuel.
- Les données ne permettent pas de confirmer le statut B2B des quatre comptes atypiques, ni de déterminer la cause de la baisse des ventes d'octobre 2021. Les données de stock, de coûts et d'exploitation du site seraient utiles pour compléter l'analyse.
- L'âge est estimé à partir de l'année de naissance et de l'année de référence 2023. Les associations statistiques ne prouvent pas de causalité. Les tests portant sur les lignes de vente doivent tenir compte des achats répétés d'un même client, qui peuvent remettre en cause l'hypothèse d'indépendance des observations.
- Les proportions de références par catégorie présentées dans le support sont calculées sur les références vendues, et non sur l'intégralité du catalogue. Ce périmètre doit être distingué lors de la comparaison offre/demande.
- Pour le test du khi-deux, la sortie calculée du second notebook donne p ≈ 0,000012 et V de Cramér ≈ 0,006. La mention contraire dans son tableau récapitulatif est une incohérence rédactionnelle ; l'interprétation retenue ici est une association d'ampleur négligeable, et non une indépendance stricte démontrée.

Les prochaines pistes consistent à approfondir la saisonnalité, valider la segmentation client avec les équipes métiers et mesurer les effets des actions recommandées.

## 8. Compétences mobilisées

- Préparer, fiabiliser et consolider des données de ventes issues de plusieurs fichiers.
- Construire et interpréter des indicateurs de performance commerciale.
- Analyser des séries temporelles et utiliser une moyenne mobile pour identifier les tendances et les variations.
- Mesurer la concentration du chiffre d'affaires à l'aide de la courbe de Lorenz et de l'indice de Gini.
- Formuler des hypothèses statistiques, sélectionner les tests appropriés, vérifier leurs conditions d'application et interpréter la force des associations.
- Analyser et segmenter les comportements d'achat des clients.
- Restituer les résultats de façon structurée et formuler des recommandations opérationnelles.

## 9. Livrables et preuves associées

| Livrable | Description | Accès |
|---|---|---|
| Notebook 1 | Préparation des données, analyse descriptive et temporelle, performance du catalogue et concentration du chiffre d'affaires | [Consulter le notebook 1](Livrables/Hamidouche_Imane_01_notebook_092026.ipynb) |
| Notebook 2 | Analyse bivariée, tests statistiques, interprétation et recommandations | [Consulter le notebook 2](Livrables/Hamidouche_Imane_02_notebook_092026.ipynb) |
| Support de présentation | Restitution au CODIR des résultats de l'analyse et des recommandations | [Consulter la présentation PDF](Livrables/Hamidouche_Imane_2_support_092026.pdf) |

Les notebooks et la présentation sont conservés sans modification. Les fichiers sources CSV et le fichier consolidé `df_final.csv` ne sont pas publiés. Pour réexécuter le second notebook, il est nécessaire de disposer des fichiers sources autorisés et de générer le fichier intermédiaire avec le premier notebook.

---

[Retour au portfolio professionnel](https://github.com/imane-hmd)
