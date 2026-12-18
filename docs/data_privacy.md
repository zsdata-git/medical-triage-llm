# Protection des données et démarche RGPD

## 1. Objectif

Le projet repose sur l'exploitation de corpus médicaux
publics à des fins de recherche et d'expérimentation.

La démarche de protection des données vise à réduire
les risques d'identification des personnes et à limiter
la conservation d'informations personnelles inutiles.

## 2. Principes appliqués

La préparation des données repose sur les principes suivants :

- limitation de la finalité ;
- minimisation des données ;
- protection de la confidentialité ;
- traçabilité des transformations ;
- limitation de la diffusion des données.

Le caractère public des corpus ne dispense pas de vérifier
les obligations relatives à la protection des données.

## 3. Outils utilisés

- Microsoft Presidio Analyzer ;
- Microsoft Presidio Anonymizer ;
- spaCy : fr_core_news_sm ;
- spaCy : en_core_web_sm ;
- expressions régulières complémentaires.

Ces outils permettent de détecter les informations
potentiellement identifiantes dans les textes médicaux
francophones et anglophones.

## 4. Informations ciblées

Le processus cible notamment :

- les noms et prénoms ;
- les numéros de téléphone ;
- les adresses électroniques ;
- les adresses postales ;
- les dates de naissance ;
- les numéros de dossiers médicaux ;
- les identifiants personnels.

Les informations nécessaires au raisonnement médical,
telles que les symptômes, les antécédents, l'âge et les
constantes vitales, sont préservées lorsque cela est possible.

## 5. Méthodologie

Le processus comprend :

1. La configuration des outils de détection bilingues.
2. La définition des entités sensibles recherchées.
3. La réalisation de tests sur des exemples synthétiques.
4. L'analyse automatique des corpus candidats.
5. Le contrôle qualitatif ciblé des entités détectées.
6. L'application de règles complémentaires de détection.
7. Le masquage ou l'exclusion des exemples concernés.
8. La consolidation des corpus retenus.

Les transformations et les résultats intermédiaires sont
documentés dans le notebook de préparation des données.

## 6. Contrôle de la qualité

La méthode a fait l'objet de 14 tests synthétiques
réussis portant sur la détection des informations
personnelles et la préservation de termes médicaux.

Des contrôles qualitatifs ciblés ont également permis
d'identifier des faux positifs et d'adapter les règles
de traitement.

Les exemples présentant certains risques d'identification
ou de dégradation du contenu médical ont été exclus.

Ces contrôles ne constituent pas une vérification
exhaustive de chaque exemple.

## 7. Stockage et confidentialité

Les données brutes, les fichiers intermédiaires,
les fichiers d'audit et les corpus exportés sont
conservés localement.

Le fichier .gitignore limite leur inclusion accidentelle
dans le dépôt Git.

Les fichiers contenant des informations potentiellement
identifiantes ne doivent pas être publiés.

Les jeux d'évaluation doivent également faire l'objet
d'un contrôle de confidentialité avant leur diffusion.

## 8. Traçabilité

Les informations de provenance sont conservées :

- source ;
- révision du corpus ;
- identifiant d'origine ;
- partition d'origine ;
- langue.

Un manifeste contenant les empreintes SHA-256 des fichiers
exportés permet de vérifier leur intégrité.

## 9. Limites et conditions de conformité

La détection automatique des informations personnelles
peut produire des faux positifs et des faux négatifs.

Le processus mis en œuvre réduit les risques
d'identification, mais ne garantit pas une anonymisation
irréversible de l'ensemble des données.

Une analyse complémentaire des risques de réidentification,
des conditions de traitement et des droits de redistribution
est nécessaire avant toute publication ou utilisation réelle.

Dans un contexte hospitalier, les conditions de conformité
devraient être examinées avec le délégué à la protection
des données et les responsables concernés.

Le projet ne traite pas de dossiers hospitaliers internes
et reste limité à un POC pédagogique.

Cette démarche ne constitue pas une certification
de conformité au RGPD.