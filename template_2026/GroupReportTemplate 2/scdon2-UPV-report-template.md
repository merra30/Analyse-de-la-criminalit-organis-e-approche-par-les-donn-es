---
title: "Rapport de groupe des UE \\newline Bases de données + Sciences des Données 2"
author:
- 'Abbassi Younes,'
- 'Allaali Narjis,'
- 'Bouguima Kawthar,'
- 'Taghnakt Myriam'
date: "29 avril 2026"
output:
  pdf_document:
    fig_caption: yes
    keep_md: yes
    keep_tex: yes
    md_extensions: +raw_attribute
    number_sections: yes
    pandoc_args:
    - --top-level-division="chapter"
    - --bibliography="references.bib"
    template: template.tex
    toc: yes
    toc_depth: 1
  word_document:
    fig_caption: yes
    number_sections: yes
    pandoc_args: 
    - --top-level-division="chapter"
    - --to="odt+native_numbering"
    toc: yes
    toc_depth: '2'
  html_document:
    df_print: paged
    toc: yes
    toc_depth: '2'
toc-title: "Table des matières"
bibliography: references.bib
coursecode: TV15MI-TV25MI
csl: iso690-author-date-fr-no-abstract.csl
Acknowledgements:
- Nous adressons nos plus sincères remerciements à nos encadrantes pédagogique Sandra Bringay ainsi que Marine Demangeot pour leurs conseils avisés, disponibilité et retours tout au long de ce projet. 

- Nous remercions également les enseignants de l'UFR 6 pour les outils méthodologiques et techniques transmis. 

- Par la même occasion, nous remercions les membres du groupe pour leur implication et leur collaboration tout au long de ce travail. 

- Enfin, nous remercions également nos familles et nos proches pour leur soutien, leurs encouragements et leurs retours, qui ont contribué, directement ou indirectement, à l’amélioration de ce projet.

biblio-style: elsarticle-harv
session: 2026
team: InvestigationData
groupeTD: TD2
Abstract:
- La criminalité organisée constitue un phénomène mondial complexe aux conséquences économiques, sociales et institutionnelles majeures. Comprendre les facteurs susceptibles d’influencer son intensité représente un enjeu important pour l’analyse des dynamiques d'un pays et de stabilité entre pays.

- Plusieurs travaux suggèrent que certains facteurs socio-économiques, tels que le niveau de richesse, le développement humain ou l’urbanisation, pourraient être liés à la criminalité organisée, mais leur influence claire reste encore discutée.

- Dans ce projet, nous étudions dans quelle mesure certains indicateurs socio-économiques influencent le niveau de criminalité organisée à l’échelle internationale. Pour cela, nous avons construit une base de données relationnelle à partir de plusieurs sources internationales couvrant 155 pays pour deux années, 2017 et 2023, et intégrant des variables telles que le PIB par habitant, le taux de chômage, l’Indice de Développement Humain (IDH), le taux d’urbanisation et un indice de criminalité organisée.

- Nos résultats montrent que l’Indice de Développement Humain présente une association négative significative avec la criminalité organisée, alors que le taux de chômage ne montre pas de relation significative dans notre échantillon. Les analyses mettent également en évidence des contrastes régionaux marqués et un pouvoir explicatif modéré du modèle de régression (R² environ 16%), suggérant que de nombreux autres facteurs interviennent.

- Ces résultats suggèrent que la criminalité organisée relève d’un phénomène multifactoriel plus complexe, dans lequel le développement humain constitue néanmoins une dimension centrale pour mieux comprendre les différences observées entre pays.
always_allow_html: true
---



# Introduction {.label:s-intro}

## Dossier d’ouverture

\bigskip

Au cours des dernières années, la criminalité organisée est devenue un enjeu majeur à l’échelle internationale. Les différences observées entre les pays en termes de taux de criminalité soulèvent des interrogations quant aux facteurs pouvant expliquer ces variations. Parmi ces facteurs, les conditions socio-économiques telles que le niveau de revenu, le chômage ou encore les inégalités sociales semblent jouer un rôle déterminant.

\bigskip

Dans le cadre de ce projet, Narjis, Kawthar, Myriam ainsi que Younes ont été missionnés par INTERPOL afin de mener une enquête sur les causes de la criminalité à l’échelle mondiale. Cette mise en situation permet d’aborder l’analyse de manière concrète, en mobilisant des données réelles pour répondre à une problématique actuelle.

\bigskip

\begin{center}

\textbf{Dans quelle mesure les facteurs socio-économiques influencent-ils le taux de criminalité organisée entre pays a l'échelle l'internationale entre 2017 et 2023?}

\end{center}
\medskip

\justifying

Cette question est particulièrement importante pour les décideurs publics et les organisations internationales, car une meilleure compréhension de ces relations pourrait permettre de mettre en place des politiques de prévention plus efficaces et adaptées aux réalités de chaque pays.

\bigskip

Ce projet s’inscrit dans le cadre des enseignements de bases de données (TE43MI) et de sciences des données (TE44MI). Il repose sur l’analyse de différentes bases de données afin d’identifier les facteurs explicatifs de la criminalité et d’évaluer leur impact.

\newpage

## Responsabilités et composition de l’équipe de recherche

\medskip

| Nom | Statut et id | Missions principales |
|------------------------|------------------------|------------------------|
| ABBASSI Younes | Étudiant n°22401320 | Responsable de la table PAYS (création, harmonisation, contrôles SQL) et co-responsable des analyses descriptives R sur la répartition des pays. |
| ALLAALI Narjis | Étudiante n°22313109 | Responsable de la table INDICATEURS année 2 et des comparaisons temporelles (SQL + préparation des données) et co-responsable des analyses R comparatives. |
| BOUGUIMA Kawthar | Étudiante n°22303487 | Responsable de la rédaction et structuration du rapport, de la table CRIMINALITÉ et de la table finale d’analyse (jointures SQL) et co-responsable des analyses R (corrélations et régressions). |
| TAGHNAKT Myriam | Étudiante n°22403737 | Responsable de la table INDICATEURS année 1 (collecte, nettoyage, intégration SQL) et co-responsable des analyses statistiques R et corrélations. |

# Collecte des preuves — Les données

## Provenance des données

Nous avons utilisé plusieurs sources de données internationales afin d’analyser l’influence des facteurs socio-économiques sur la criminalité.

Les principales sources utilisées sont :

-   Données de criminalité organisée :\
    <https://ocindex.net/downloads>

-   Données socio-économiques (PIB, chômage, urbanisation) :\
    <https://perspective.usherbrooke.ca>

-   Données d’Indice de Développement Humain (IDH) :\
    <https://hdr.undp.org/data-center>

Ces données sont disponibles sous forme de fichiers `CSV/XLSX` ainsi que code `.R`

\bigskip

À partir des jeux de données initiaux, nous avons construit trois tables principales :

-   une table `PAYS`

-   une table `INDICATEURS`

-   une table `CRIMINALITE`

Les données étant réparties dans plusieurs fichiers, nous avons regroupé les indicateurs socio-économiques (PIB, chômage, IDH, urbanisation) dans une seule table.

\bigskip

Afin de réduire le périmètre du projet, nous avons effectué les filtrages suivants :

\
Au niveau des colonnes nous avons conservé uniquement les variables pertinentes :

-   PIB par habitant

-   taux de chômage

-   taux d’urbanisation

-   IDH

-   indice de criminalité

Les autres variables ont été supprimées car non pertinentes pour l’analyse.

\
Pour ce qui est des lignes nous avons conservé

-   les pays avec des données disponibles pour **2017 et 2023** (155 pays)

-   les observations avec aucune valeurs manquantes

\bigskip

La population étudiée correspond à un ensemble de pays pour lesquels les données sont disponibles sur les deux années étudiées.

L’unité statistique est le couple (`pays, année`)

Chaque ligne correspond donc à un pays pour une année donnée.

Ces données permettent d’analyser les liens entre **indicateurs socio-économiques et criminalité**, et ainsi d’apporter des éléments de réponse aux problématiques posées.

## Descriptif des tables

Table 2.1 : Pays (156 x 3)

| nom_colonne | Type | Signification | Caractéristiques |
|------------------|------------------|------------------|------------------|
| id_pays | CHAR(3) | Code ISO | Clé étrangère |
| annee | INT | Année d'enregistrement des données | Non unique |
| indice_criminalite | FLOAT | Indice de criminalité | Allant de 1 à 10 |

Table 2.2 : Criminalité (311 x 3)

| nom_colonne | Type    | Signification       | Caractéristiques |
|-------------|---------|---------------------|------------------|
| id_pays     | CHAR(3) | Code ISO            | Clé primaire     |
| nom_pays    | VARCHAR | Nom du pays         | Unique           |
| region      | VARCHAR | Région géographique | 19 régions       |

Table 2.3 : Indicateurs (311 x 6)

| nom_colonne  | type    | Signification                       | Caractèristique   |
|------------------|------------------|-------------------|------------------|
| id_pays      | CHAR(3) | Code ISO                            | Clé etrangère     |
| année        | INT     | Année d'observation                 | Non unique        |
| PIB          | FLOAT   | Produit interieur brut par habitant | Valeurs positives |
| chomage      | FLOAT   | Taux de chomage en %                | Entre 0 et 100    |
| IDH          | FLOAT   | Indice de développement humain      | Entre 0 et 1      |
| urbanisation | FLOAT   | \% population urbaine               | Entre 0 et 100    |

\bigskip

Les variables sélectionnées permettent d’analyser l’influence de plusieurs facteurs socio-économiques sur le niveau de criminalité.

Les indicateurs économiques (PIB, chômage), sociaux (IDH) et structurels (urbanisation) sont utilisés comme variables explicatives, tandis que l’indice de criminalité constitue la variable à expliquer.

Cette structuration des données permet d’effectuer des analyses statistiques, afin de répondre à la question de recherche.

# Reconstitution du système — La base de données

-   Le modèle conceptuel de données a été construit afin de représenter les relations entre les pays, les indicateurs socio-économiques et le niveau de criminalité.

    L’entité centrale du modèle est **le pays**, pour lequel plusieurs observations peuvent être enregistrées en fonction des années étudiées (2017 et 2023). 

    ![MCD réalisée à l'aide de l'outil [`MOCODO`](https://mocodo.net/)](res/images/mcd.png){#mcd width="400"}

-   Le modèle relationnel de données est obtenu à partir du MCD en traduisant les entités en tables relationnelles.

    Les relations sont implémentées à l’aide des clés étrangères `id_pays` ainsi qu'`annee` , permettant de relier les tables entre elles.

    ![MOD réalisée à l'aide du designer de PhpMyAdmin](res/images/mod.png){#mod width="400"}

\bigskip

## Import des données

Avant l’importation sous Python, un travail de nettoyage et d’harmonisation a été réalisé sous Excel afin de garantir la cohérence entre les différentes sources de données.

\bigskip

-   **Uniformisation des identifiants pays** :\
    Les pays ont été identifiés à l’aide du **code ISO (id_pays)**, utilisé comme clé commune entre les bases.

    *Fonction excel associée* : {`=RECHERCHEX(nom-pays-source!,nom-pays!code-ISO)`}

    Pour chaque pays dont le nom présentait des différences (accents, majuscules, abréviations ou variations d’écriture), une vérification a été mise en place afin de permettre une correction manuelle au cas par cas.

    *Fonction excel associée* : {\*`=SI(code_ISO="";"A corriger";"OK")`}

-   **Filtrage temporel** : Toutes les bases ont été filtrées pour ne conserver que l’année 2023 ainsi que 2017, afin d’assurer la comparabilité des indicateurs.

\medskip

-   **Source de données 1 (.csv) : Criminalité (2023)**

    Suppression des colonnes inutiles, telles que les colonnes non pertinentes pour l’analyse afin de ne conserver que :

    -   la région du pays : (Colonne B : `region`)

    -   le nom du pays : (Colonne C : `country`)

    -   l’indice de criminalité. (Colonne D : `criminality avg.`)

    -   37 variable non utilisées.

\medskip

-   **Source de données 2 (.R) : PIB (2023, 2017)**

    Suppression des colonnes inutiles, telles que les colonnes non pertinentes pour l’analyse afin de ne conserver que :

    -   le code ISO : (Colonne A : `code`)

    -   le pib par habitant : (Colonne C : `NY.GDP.PCAP.PP.CD`)

    -   1 variables non utilisée (nom pays).

\medskip

-   **Source de données 3 (.R) : Chômage (2023, 2017)**

    Suppression des colonnes inutiles, telles que les colonnes non pertinentes pour l’analyse afin de ne conserver que :

    -   le code ISO : (Colonne A : `code`)

    -   le taux de chômage : (Colonne C : `SL.UEM.TOTL.ZS`)

    -   1 variables non utilisée (nom pays).

\medskip

-   **Source de données 4 (.csv) : IDH (2023)**

    Suppression des colonnes inutiles, telles que les colonnes non pertinentes pour l’analyse afin de ne conserver que :

    -   le nom du pays : (Colonne B : `country`)

    -   l'indicede développement humain : (Colonne C : `Human Development Index`)

    -   7 variables non utilisées.

\medskip

-   **Source de données 5 (.R) : Urbanisation (2023, 2017)**

    Suppression des colonnes inutiles, telles que les colonnes non pertinentes pour l’analyse afin de ne conserver que :

    -   le code ISO : (Colonne A : `code`)

    -   le taux d'urbanisation : (Colonne C : `SP.URB.TOTL.IN.ZS`)

    -   1 variables non utilisée (nom pays).

\medskip

Les différentes bases ont ensuite été fusionnées sous Python 3.14.3 ([code présenté en annexe](#sec-annexe-3.1--code-python-de-traitement-des-données)) à l’aide du code ISO comme clé de jointure.

Une jointure interne (inner join) a été utilisée afin de conserver uniquement les pays présents dans l’ensemble des sources de données. Un contrôle des valeurs manquantes a été effectué, et seules les observations avec au maximum une valeur manquante ont été conservées puis ensuite remplacés par une valeur moyenne\footnote{Certaines valeurs manquantes pour les pays suivants ont été complétées manuellement à partir de sources externes (Wikipédia : \url{https://fr.wikipedia.org/wiki/Liste_des_pays_par_IDH}).} La base finale obtenue est ainsi harmonisée et exploitable pour l’analyse.

## Requêtes réalisées

\bigskip

**Combien de pays sont étudiés ?**


``` sql
SELECT COUNT(*)
FROM PAYS;
```




Table: 1 records

| COUNT(*)|
|--------:|
|      155|

Cette requête permet de connaître le nombre total de pays présents dans l’étude. Elle sert à présenter la taille du jeu de données.

\medskip
\medskip

**Quel est le niveau moyen de criminalité organisée dans la base ?**


``` sql
SELECT AVG(criminalite)
FROM CRIMINALITE;
```




Table: 1 records

| AVG(criminalite)|
|----------------:|
|            5.255|

Cette requête donne la moyenne générale de l’indice de criminalité organisée. Elle permet d’avoir une première vision globale du phénomène.

\newpage

**Quels sont les 10 pays ayant les niveaux de criminalité organisée les plus élevés ?**


``` sql
SELECT p.nom_pays, c.annee, c.criminalite
FROM CRIMINALITE c, PAYS p
WHERE c.id_pays = p.id_pays
ORDER BY c.criminalite DESC
LIMIT 10;
```




Table: Displaying records 1 - 10

|nom_pays | annee| criminalite|
|:--------|-----:|-----------:|
|Myanmar  |  2023|        8.15|
|RD Congo |  2017|        7.75|
|Colombie |  2023|        7.75|
|Colombie |  2017|        7.66|
|Myanmar  |  2017|        7.59|
|Mexique  |  2023|        7.57|
|Mexique  |  2017|        7.56|
|Paraguay |  2023|        7.52|
|RD Congo |  2023|        7.35|
|Nigeria  |  2023|        7.28|

Cette requête identifie le Top 10 des pays les plus criminels entre l’année 2017 et 2023. Elle permet d'avoir une vue d'ensemble rapide des pays où la criminalité est la plus élevée

\medskip

**Quel est la moyenne de criminalité organisée par région du monde ?**


``` sql
SELECT p.region, AVG(c.criminalite) AS moyenne_criminalite
FROM CRIMINALITE c, PAYS p
WHERE c.id_pays = p.id_pays
GROUP BY p.region
ORDER BY moyenne_criminalite DESC;
```




Table: Displaying records 1 - 10

|region                        | moyenne_criminalite|
|:-----------------------------|-------------------:|
|Asie du Sud-Est               |            6.127222|
|Asie de l'Ouest               |            5.971667|
|Afrique de l'Est              |            5.919286|
|Caraïbes et Amérique centrale |            5.734091|
|Amérique du Nord              |            5.640000|
|Amérique du Sud               |            5.637727|
|Asie du Sud                   |            5.553572|
|Afrique de l'Ouest            |            5.457333|
|Afrique centrale              |            5.420500|
|Europe du Sud                 |            5.140833|

Cette requête calcule la moyenne des indices de criminalité organisée pour chaque région.

Elle permet d’identifier les régions du monde où la criminalité organisée est globalement la plus importante.

**Quelles sont les régions ayant plus de 3 pays avec une criminalité élevée ?**

\medskip
\medskip


``` sql
SELECT p.region, AVG(c.criminalite) AS moyenne_criminalite
FROM CRIMINALITE c, PAYS p
WHERE c.id_pays = p.id_pays
GROUP BY p.region
ORDER BY moyenne_criminalite DESC;
```




Table: Displaying records 1 - 10

|region                        | moyenne_criminalite|
|:-----------------------------|-------------------:|
|Asie du Sud-Est               |            6.127222|
|Asie de l'Ouest               |            5.971667|
|Afrique de l'Est              |            5.919286|
|Caraïbes et Amérique centrale |            5.734091|
|Amérique du Nord              |            5.640000|
|Amérique du Sud               |            5.637727|
|Asie du Sud                   |            5.553572|
|Afrique de l'Ouest            |            5.457333|
|Afrique centrale              |            5.420500|
|Europe du Sud                 |            5.140833|

Cette requête utilise une sous-requête pour sélectionner les pays à forte criminalité avec un indice supérieur a 6, puis regroupe ces pays par région.

**Quelles régions comptent plus de 2 pays avec un IDH faible ?**

\medskip


``` sql
SELECT region
FROM PAYS
WHERE id_pays IN (
    SELECT i.id_pays
    FROM INDICATEURS i
    WHERE i.IDH < 0.5
)
GROUP BY region
HAVING COUNT(*) > 2;
```




Table: 4 records

|region             |
|:------------------|
|Afrique australe   |
|Afrique centrale   |
|Afrique de l'Est   |
|Afrique de l'Ouest |

Cette requête met en évidence les régions concentrant plusieurs pays peu développés avec un IDH \< 0.5.

**Quels sont les pays dont le PIB est faible et dont la criminalité est élevée ?**


``` sql
SELECT p.nom_pays,c.criminalite,i.PIB
FROM CRIMINALITE c,INDICATEURS i,PAYS p
WHERE c.id_pays = i.id_pays
AND c.annee = i.annee
AND c.id_pays = p.id_pays
AND i.PIB < 5000
AND c.criminalite>5
```




Table: Displaying records 1 - 10

|nom_pays                  | criminalite|      PIB|
|:-------------------------|-----------:|--------:|
|Afghanistan               |        7.08| 2335.800|
|Afghanistan               |        7.10| 2201.720|
|Bénin                     |        5.25| 2885.890|
|Bénin                     |        5.32| 4129.970|
|Burkina Faso              |        5.49| 2042.400|
|Burkina Faso              |        5.92| 2759.300|
|République centrafricaine |        7.04|  883.811|
|République centrafricaine |        6.75| 1257.090|
|Côte d'Ivoire             |        6.15| 4690.180|
|Cameroun                  |        6.31| 3767.430|

Cette requête permet d’identifier les pays qui cumulent faibles ressources économiques et criminalité élevée. On émet l’hypothèse que cette requête met en évidence des situations de vulnérabilité.

**Quels pays apparaissent plusieurs fois avec forte criminalité et chômage élevé ?**


``` sql
SELECT p.nom_pays, COUNT(*) AS nb_cas 
FROM CRIMINALITE c, INDICATEURS i, PAYS p 
WHERE c.id_pays = i.id_pays AND c.annee = i.annee 
AND c.id_pays = p.id_pays AND c.criminalite >= 6 
AND i.taux_chomage > 10 GROUP BY p.nom_pays HAVING COUNT(*) >= 2;
```




Table: 8 records

|nom_pays       | nb_cas|
|:--------------|------:|
|Afghanistan    |      2|
|Afrique du Sud |      2|
|Irak           |      2|
|Liban          |      2|
|Libye          |      2|
|Népal          |      2|
|Soudan         |      2|
|Syrie          |      2|

Cette requête identifie les pays qui cumulent plusieurs années de forte criminalité et de chômage élevé, ce qui pourrait révéler des situations critiques durables.

**Quels sont les pays dont la criminalité organisée est supérieure à la moyenne de leur région ?**


``` sql
SELECT p.nom_pays, p.region, c.criminalite 
FROM criminalite c, pays p 
WHERE c.id_pays = p.id_pays 
AND c.criminalite > ( SELECT AVG(c2.criminalite) 
FROM CRIMINALITE c2, PAYS p2 WHERE c2.id_pays = p2.id_pays 
AND p2.region = p.region );
```




Table: Displaying records 1 - 10

|nom_pays            |region                        | criminalite|
|:-------------------|:-----------------------------|-----------:|
|Afghanistan         |Asie du Sud                   |        7.08|
|Afghanistan         |Asie du Sud                   |        7.10|
|Angola              |Afrique centrale              |        5.58|
|Albanie             |Europe centrale et orientale  |        5.63|
|Albanie             |Europe centrale et orientale  |        5.17|
|Émirats arabes unis |Asie de l'Ouest               |        6.37|
|Australie           |Australie et Nouvelle-Zélande |        4.00|
|Australie           |Australie et Nouvelle-Zélande |        4.00|
|Azerbaïdjan         |Asie centrale et Caucase      |        5.08|
|Azerbaïdjan         |Asie centrale et Caucase      |        4.80|

Cette requête compare chaque pays à la moyenne de sa région. Elle permet d’identifier les pays dont la criminalité est anormalement élevée dans leur contexte régional.

## Quelques détails techniques

Dans ce projet, nous avons utilisé RMarkdown pour interagir directement avec la base de données.

Un chunk de connexion SQL fourni dans le fichier connexionBDD.Rmd a été utilisé afin d’établir la connexion à la base. Cela nous a permis d’exécuter les requêtes SQL directement depuis R et d’afficher les résultats dans le rapport.

Avant cela, les requêtes ont été testées dans phpMyAdmin afin de vérifier leur bon fonctionnement et la cohérence des résultats.

Une fois validées, les requêtes ont été intégrées dans le document RMarkdown.

Cette méthode nous a également permis de nous entraîner à manipuler les données directement dans R, en vue de réaliser ensuite les analyses et les visualisations.

# Matériel et Méthodes

## Logiciels

Dans le cadre de ce projet, plusieurs outils informatiques ont été utilisés aux fins de la gestion de données, d'analyse statistique reproductible ainsi qu’un travail collaboratif efficace

\medskip

**Outils de gestion des données**

La base de données a été construite et manipulée à l’aide de **`MySQL`**, via l’interface graphique **`phpMyAdmin (version 5.7.24)`**, qui permet la création des tables, la définition des clés primaires et étrangères, ainsi que l’exécution des requêtes SQL. L’environnement **`MAMP (version 5.0.6)`** a également été utilisé afin de mettre en place un serveur local, facilitant l’accès à phpMyAdmin et la gestion de la base de données.

Les données initiales ont été préalablement nettoyées et structurées au format CSV, ce qui a simplifié leur importation dans la base de données.

\medskip

**Outils d’analyse statistique**

L’analyse des données a été réalisée avec le logiciel **`R (version 4.5.2)`**, via l’environnement de développement **`RStudio (version 2026.01.0)`**.

Afin d’assurer la reproductibilité des analyses, nous avons utilisé **R Markdown**, qui permet d’intégrer dans un même document le code, les résultats et les commentaires.

\medskip

**Outils de collaboration**

Le travail en groupe a été organisé à l’aide de :

-   **`Git (version 2.53.0)`** et **`GitHub`**[^1], pour la gestion de versions du code et la collaboration (push, pull, suivi des modifications)

-   **`Google Drive (version 123.0)`**, pour le partage des documents et le stockage des fichiers intermédiaires (notamment les requêtes SQL en cours d’élaboration)

[^1]: Projet disponible sur le repository suivant : <https://github.com/aka7ne/projet_DataInvestigation>

\medskip

**Environnement technique**

Les analyses ont été réalisées sur des ordinateurs personnels disposant des caractéristiques suivantes :

-   Système d’exploitation : Windows 11

-   Processeur : Intel Core i5

-   Mémoire RAM : 16go

## Modélisation statistique

Nous avons utilisé différentes méthodes statistiques afin d’analyser les liens entre les variables socio-économiques et le niveau de criminalité organisée.

Dans un premier temps, afin d’étudier les relations entre variables quantitatives (PIB, chômage, IDH, urbanisation) et la criminalité, nous avons utilisé le coefficient de corrélation linéaire de Pearson.

Ensuite, pour analyser l’influence de variables qualitatives telles que la région ou l’année sur le niveau de criminalité, nous avons utilisé une analyse de la variance (ANOVA).

Enfin, afin d’expliquer la criminalité en fonction de plusieurs facteurs simultanément, nous avons utilisé un modèle de régression linéaire multiple.

# Premiers indices — Analyse exploratoire

Dans un premier temps, une analyse exploratoire des données a été réalisée, comprenant : des statistiques descriptives (moyenne, médiane, variance) des visualisations graphiques (histogrammes, boxplots, nuages de points)

Cette étape permet de mieux comprendre la distribution des variables et d’identifier d’éventuelles anomalies. Pour cela, plusieurs packages R\footnote{Les packages utilisés (ggplot2, ggpubr et dplyr) ont été installés via la commande install.packages(c("ggplot2", "ggpubr", "dplyr")), puis chargés dans l’environnement R à l’aide de library().} ont été mobilisés pour la réalisations des graphiques.

## Taille de l’échantillon et statistiques descriptives globales {.fragile}

\bigskip


```
## [1] 155
```



Table: Répartition des pays par région

|Region                        | Nombre_de_pays|
|:-----------------------------|--------------:|
|Afrique australe              |             12|
|Afrique centrale              |             10|
|Afrique de l'Est              |              7|
|Afrique de l'Ouest            |             15|
|Afrique du Nord               |              6|
|Amérique du Nord              |              3|
|Amérique du Sud               |             11|
|Asie centrale et Caucase      |              8|
|Asie de l'Est                 |              4|
|Asie de l'Ouest               |             12|
|Asie du Sud                   |              7|
|Asie du Sud-Est               |              9|
|Australie et Nouvelle-Zélande |              2|
|Caraïbes et Amérique centrale |             11|
|Europe centrale et orientale  |             13|
|Europe de l'Ouest             |              9|
|Europe du Nord                |              8|
|Europe du Sud                 |              6|
|Mélanésie                     |              2|

La base de données comprend 155 pays ce qui permet une analyse représentative à l’échelle internationale. Les pays sont répartis dans plusieurs régions du monde, avec une représentation plus importante de l’Afrique et de l’Asie, tandis que d’autres régions comme l’Amérique du Nord et l’Océanie sont moins représentée.


Table: Mesures descriptives

|Variable     |  Moyenne|  Mediane|     Variance| Minimum|   Maximum|
|:------------|--------:|--------:|------------:|-------:|---------:|
|Criminalité  |     5.26|     5.15|         1.26|    2.36|      8.15|
|PIB          | 25049.83| 14648.35| 695241475.47|  791.39| 150508.00|
|Chômage      |     7.20|     5.24|        33.46|    0.13|     35.09|
|IDH          |     0.72|     0.75|         0.03|    0.35|      0.97|
|Urbanisation |    60.87|    62.93|       466.20|   13.53|    100.00|

Les statistiques globales montrent une forte hétérogénéité, en particulier pour le PIB et l’urbanisation. Le niveau de criminalité présente lui aussi une dispersion notable, ce qui justifie l’étude de ses liens avec les facteurs socio-économiques.

\bigskip

## Distribution globale du niveau de criminalité


\includegraphics[width=0.49\linewidth]{scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-12-1} \includegraphics[width=0.49\linewidth]{scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-12-2} 

La majorité des observations se situe entre 4 et 6, ce qui suggère que les niveaux de criminalité les plus extrêmes restent minoritaires dans l’échantillon.

## Différences régionales de criminalité

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-13-1.pdf)<!-- --> ![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-13-2.pdf)<!-- --> 

Les niveaux de criminalité ne sont pas homogènes selon les régions. Certaines régions, comme l’Asie du Sud-Est ou certaines zones africaines, présentent des niveaux moyens plus élevés, tandis que d’autres, notamment en Europe du Nord ou en Océanie, apparaissent globalement moins exposées. Cela suggère que le contexte géographique doit être pris en compte.

## Comparaison synthétique entre 2017 et 2023


Table: Moyenne indicateurs par années

| annee|  moy_PIB| moy_chomage|   moy_IDH| moy_urbanisation|
|-----:|--------:|-----------:|---------:|----------------:|
|  2017| 20852.73|    7.537877| 0.7041871|         59.89923|
|  2023| 29246.93|    6.861323| 0.7394452|         61.84792|

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-15-1.pdf)<!-- --> 

Les moyennes des indicateurs socio-économiques évoluent légèrement entre 2017 et 2023, mais ces évolutions restent globalement modérées à l’échelle de l’échantillon. En revanche, la comparaison du niveau de criminalité entre les deux années permet de vérifier si une différence globale apparaît dans le temps.

# Mise à l’épreuve — Relations entre variables

## Corrélation entre le PIB et la criminalité

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-16-1.pdf)<!-- --> 

Une corrélation négative est observée entre le PIB et la criminalité, ce qui suggère que les pays les plus riches tendent à présenter des niveaux de criminalité plus faibles.

## Corrélation entre le chômage et la criminalité

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-17-1.pdf)<!-- --> 

En 2017 comme en 2023, la corrélation entre le taux de chômage et la criminalité est très faible et non significative. Les résultats ne permettent donc pas de mettre en évidence une relation linéaire claire entre ces deux variables dans notre échantillon.

## Corrélation entre l’IDH et la criminalité

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-18-1.pdf)<!-- --> 

En 2017 comme en 2023, on observe une corrélation négative modérée et statistiquement significative entre l’IDH et la criminalité. Cela suggère que les pays ayant un niveau de développement humain plus élevé tendent à présenter un niveau de criminalité organisée plus faible.

## Corrélation entre l’urbanisation et la criminalité

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-19-1.pdf)<!-- --> 

Le taux d’urbanisation présente une corrélation négative faible mais significative avec la criminalité. Cette relation reste cependant moins marquée que celle observée pour l’IDH.

# Lecture géographique — Cartes du monde

Afin de compléter l’analyse, plusieurs cartes\footnote{Les cartes ont été réalisées à l’aide des packages sf, rnaturalearth et rnaturalearthdata, installés via install.packages(c("sf", "rnaturalearth", "rnaturalearthdata")), puis chargés avec library().} ont été réalisées pour visualiser la criminalité en 2023, son évolution entre 2017 et 2023, ainsi que la répartition de l’IDH à l’échelle mondiale.

**Carte de la criminalité en 2023**

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-20-1.pdf)<!-- --> 

La carte de 2023 met en évidence de fortes disparités spatiales, certaines régions du monde apparaissant plus exposées à la criminalité organisée que d’autres.

\newpage

**Carte de l’évolution de la criminalité entre 2017 et 2023**

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-21-1.pdf)<!-- --> 

La carte de variation permet d’identifier les pays dans lesquels la criminalité a augmenté ou diminué entre 2017 et 2023, montrant que les évolutions ne sont pas uniformes à l’échelle mondiale.

\newpage

**Carte de l’IDH en 2023**

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-22-1.pdf)<!-- --> 

La carte de l’IDH montre une géographie du développement relativement contrastée, qui peut être rapprochée de celle de la criminalité.

# Vérification des hypothèses — Modélisation statistique

## ANOVA selon l’année


Table: Statistiques du test d'ANOVA

|  F_value|   p_value|
|--------:|---------:|
| 2.143793| 0.1441675|

**Hypothèse nulle** H0​ : le niveau moyen de criminalité organisée est identique entre 2017 et 2023.\

L’ANOVA réalisée sur la variable criminalite en fonction de l’année conduit à une statistique de Fisher\footnote{La statistique de Fisher est définie par : $$F = \frac{\text{variance inter}}{\text{variance intra}}$$Les hypothèses du test (normalité des résidus, homogénéité des variances et indépendance des observations) ont été vérifiées.} de 2,144, associée à une p-value de 0,144. Au seuil de 5 %, cette p-value étant supérieure à 0,05, on ne rejette pas l’hypothèse H0.

Ainsi les résultats montrent qu’il n’y a pas de différence significative du niveau moyen de criminalité organisée entre 2017 et 2023. Cela suggère une certaine stabilité, même si des variations peuvent exister selon les régions ou les facteurs socio-économiques.

## Régression linéaire simple : effet de l’IDH


Table: Erreur quadratique moyenne et autres statistiques

| Variance_Y|     EQM|p_value_IDH      |
|----------:|-------:|:----------------|
|   1.264029| 1.12497|0.00000000356922 |

On calcule ensuite avec la formule du cours d'Analyse exploratoire des données 2

$$
R^2 = 1 - \frac{{\text{EQM}}}{\sigma^2_Y}
$$


|        R2|
|---------:|
| 0.1100126|

La régression simple montre que l’IDH est négativement associé à la criminalité. Cela suggère que les pays ayant un niveau de développement humain plus élevé tendent à présenter une criminalité organisée plus faible. Le coefficient de détermination R² indique que l’IDH explique environ 11 % des variations observées de la criminalité. Le pouvoir explicatif du modèle reste donc limité, ce qui suggère que d’autres facteurs jouent un rôle important

Concernant le taux de chômage, la [corrélation observée](#regChomage) avec la criminalité est faible.

## Régression linéaire multiple

On utilise ici le modèle de régression linéaire multiple

$$ Y_i = \beta_0 + \beta_1 \text{PIB}_i + \beta_2 \text{Chômage}_i + \beta_3 \text{IDH}_i + \beta_4 \text{Urbanisation}_i + \epsilon_i,\quad i=1,\dots,n. $$ où l'on présuppose que les $\epsilon_i$ sont i.i.d. $N(0,1)$ pour tout $i=1,\ldots,n$ ($n$ étant la taille de l'échantillon).

\medskip

La régression multiple met en relation le niveau de criminalité avec le PIB, le taux de chômage, l’IDH et le taux d’urbanisation.


Table: Statistiques du modèle de régression linéaire multiple

| Variance_Y|      EQM|        R2|p_value_globale    |
|----------:|--------:|---------:|:------------------|
|   1.264029| 1.058425| 0.1626578|0.0000000000726757 |

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-26-1.pdf)<!-- --> 

Cela signifie que le modèle explique environ 16 % de la variance de la criminalité. Le pouvoir explicatif du modèle reste donc modéré mais limité, ce qui indique que la criminalité dépend également d’autres facteurs non inclus dans la régression.

On observe que le PIB a un coefficient très faible dans le modèle. Cela s’explique probablement par une forte corrélation entre le PIB et l’IDH. L’IDH capte en effet une grande partie de l’information liée au niveau de développement, ce qui réduit l’effet propre du PIB dans la régression.

Le test global est toutefois significatif (p-value très faible), ce qui confirme que le modèle est globalement pertinent.

Le [nuage de points des résidus](#nuageReg), tous groupes confondus, est centré autour de 0 et ne présente pas de structure particulière. Cela indique que l’ajustement linéaire est pertinent et que le modèle est globalement bien spécifié

# Interprétation — Résolution de l’enquête

Au terme de l’enquête menée sur les déterminants de la criminalité organisée à l’échelle internationale, plusieurs éléments clés ont pu être mis en évidence. 

Dans un premier temps, l’analyse exploratoire a mis en évidence une forte hétérogénéité des niveaux de criminalité entre les pays et les régions du monde, suggérant que le phénomène étudié dépend fortement du contexte géographique et structurel.

L’étude des corrélations a ensuite permis d’identifier des relations différenciées entre les variables explicatives et la criminalité :

-   L’IDH apparaît comme la variable la plus fortement liée à la criminalité, avec une corrélation négative modérée et statistiquement significative en 2017 comme en 2023. Cela indique que les pays les plus développés tendent à présenter des niveaux de criminalité organisée plus faibles.

-   Le PIB présente également une corrélation négative significative, suggérant que la richesse économique joue un rôle dans la réduction de la criminalité.

-   L’urbanisation montre une relation négative faible mais significative, indiquant un effet potentiel mais limité.

-   En revanche, le taux de chômage ne présente aucune corrélation significative, ce qui ne permet pas de conclure à une relation linéaire entre chômage et criminalité dans notre échantillon.

Ces résultats sont confirmés par les modèles de régression :

-   La régression linéaire simple met en évidence un effet significatif de l’IDH, bien que son pouvoir explicatif reste limité (R² approximativement 11 %).

-   La régression multiple améliore légèrement ce pouvoir explicatif (R² approximativement 16 %), tout en confirmant que la criminalité dépend d’un ensemble de facteurs et non d’une seule variable.

Par ailleurs, l’ANOVA réalisée selon l’année montre l’absence de différence significative entre 2017 et 2023, ce qui suggère une certaine stabilité globale du phénomène sur la période étudiée.

Enfin, l’analyse géographique à travers les cartes confirme que la criminalité organisée présente une distribution spatiale marquée, avec des disparités importantes entre régions et des évolutions non uniformes selon les pays.

Ainsi, l’ensemble des résultats converge vers l’idée que le niveau de développement humain constitue l’un des déterminants les plus pertinents de la criminalité organisée, tout en soulignant que d’autres facteurs non observés dans cette étude interviennent également.

# Conclusion — Verdict {.label:ccl}

Ce projet avait pour objectif d’analyser dans quelle mesure les facteurs socio-économiques influencent le niveau de criminalité organisée à l’échelle internationale.

Les résultats obtenus montrent que l’Indice de Développement Humain (IDH) constitue le facteur le plus convaincant parmi ceux étudiés, avec une relation négative significative : plus un pays est développé, plus son niveau de criminalité organisée tend à être faible.

Le PIB et l’urbanisation présentent également une influence, bien que plus modérée, tandis que le taux de chômage ne semble pas jouer un rôle significatif dans le cadre de cette étude.

Toutefois, les modèles statistiques utilisés présentent un pouvoir explicatif limité, ce qui indique que la criminalité organisée dépend de nombreux autres facteurs non pris en compte ici, tels que des variables politiques, institutionnelles ou culturelles.

\bigskip

Plusieurs limites doivent être soulignées :

-   Le nombre d’années étudiées est restreint (2017 et 2023), ce qui limite l’analyse temporelle

-   Les données sont agrégées à l’échelle des pays, ce qui peut masquer des disparités internes

-   Certaines variables explicatives importantes sont absentes (corruption, stabilité politique, etc.)

Des difficultés techniques ont été rencontrées, notamment lors de la fusion des bases de données (harmonisation des codes ISO) et lors de la réalisation des cartes (problème de correspondance des identifiants pays)

\bigskip

À court terme, le projet pourrait être amélioré en :

-   intégrant davantage d’années pour analyser les évolutions dans le temps

-   ajoutant de nouvelles variables explicatives

-   affinant les analyses par région

À plus long terme, il serait intéressant de :

-   développer des modèles plus complexes (machine learning, clustering)

-   intégrer des données institutionnelles et politiques

-   analyser la criminalité à une échelle plus fine (régionale ou locale)

En conclusion, ce travail met en évidence que la criminalité organisée est un phénomène complexe et multifactoriel, dont l’explication ne peut reposer sur une seule variable.

Cependant, le niveau de développement humain apparaît comme un indicateur clé, offrant une piste pertinente pour mieux comprendre et potentiellement prévenir ce phénomène à l’échelle internationale

# Bibliographie

## Références méthodologiques

::: {#refs}
**Baillargeon, S.** *springeR : Introduction aux analyses statistiques avec R*. Disponible sur : <https://biostatisticien.eu/springeR/livreR.pdf>

**Datacamp.** *Linear Regression in R Tutorial*. Disponible sur : <https://www.datacamp.com/fr/tutorial/linear-regression-R>

**Datacamp.** *How to Join Three Tables in SQL*. Disponible sur : <https://www.datacamp.com/tutorial/join-3-tables-sql>

**Juba, T.** *Analyse bivariée avec le tidyverse*. Disponible sur : <https://juba.github.io/tidyverse/04-bivarie.html>

**CRAN R Project.** *The Comprehensive R Archive Network*. Disponible sur : <https://cran.r-project.org/web/>
:::

\bibliographystyle{elsarticle-harv}
\bibliography{references}

# Annexes {.unnumbered}

## **Codes** {.unnumbered}

#### **Annexe 3.1** : Code Python de traitement des données {#sec-annexe-3.1--code-python-de-traitement-des-données}

Le code ci-dessous permet d’importer les différentes bases de données, de les fusionner à l’aide du code ISO, puis de filtrer les observations en fonction des valeurs manquantes.


``` python
"""
Auteur : Groupe DataInvestigation
Création : 01/04/2026
Contenu : Code de tri et fusion ayant pour résultat une table excel
"""
import pandas as pd
from functools import reduce


crime = pd.read_excel("criminalite.xlsx")
chomage = pd.read_csv("chomage.csv")
idh = pd.read_excel("idh.xlsx")
urbanisation = pd.read_csv("urbanisation.csv")
pib = pd.read_csv("pib.csv")

#Suppression des doublons code ISO

crime = crime.drop_duplicates(subset="code_ISO")
chomage = chomage.drop_duplicates(subset="code_ISO")
idh = idh.drop_duplicates(subset="code_ISO")
urbanisation = urbanisation.drop_duplicates(subset="code_ISO")

#Fusion permettant de garder les pays présents partout

liste_tables = [crime, chomage, idh, urbanisation]

table_finale = reduce(
    lambda gauche, droite: pd.merge(gauche, droite, on="code_ISO", how="inner"),
    liste_tables
)

#Comptage de valeurs manquantes 

colonnes_indicateurs = [
    "indice_criminalite",
    "taux_chomage",
    "IDH",
    "taux_urbanisation"
]

table_finale["nb_valeurs_manquantes"] = table_finale[colonnes_indicateurs].isna().sum(axis=1)

#Garder les pays avec 0 ou 1 valeurs manquantes max

table_finale = table_finale[table_finale["nb_valeurs_manquantes"] <= 1]

#Tri par pays

table_finale = table_finale.sort_values("nom_pays")

#Export

table_finale.to_excel("BD_INDICATEURS.xlsx", index=False)
```

## Analyses supplémentaires

#### IDH par région

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-28-1.pdf)<!-- --> ![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-28-2.pdf)<!-- --> 

\medskip

#### Régression linéaire simple : chômage {#regChomage}


|        R2|
|---------:|
| 0.0089006|

À l’instar des autres variables, le taux de chômage apparaît comme la variable la moins corrélée à la criminalité parmi celles étudiées. Son coefficient de détermination (`R² = 0.0089006`) est très faible, ce qui montre qu’il explique très peu les variations observées lorsqu’il est considéré seul.

\medskip

#### Annexe 8.2 : Ajustement linéaire pour la régression {#nuageReg}

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-30-1.pdf)<!-- --> 
