# Sources et licences des données médicales

## Objectif

Ce document présente les sources de données utilisées dans
le cadre du POC d'un agent IA de triage médical pour le CHSA.

Il documente leur provenance, leurs licences et les conditions
de réutilisation identifiées.

## 1. MediQAl

- Dépôt : https://huggingface.co/datasets/ANR-MALADES/MediQAl
- Langue : français
- Licence déclarée : CC BY 4.0
- Utilisation prévue : SFT et évaluation
- Contenu : questions médicales, QCM et cas cliniques.

## 2. FrenchMedMCQA

- Dépôt utilisé : https://huggingface.co/datasets/nthngdy/frenchmedmcqa
- Source originale : https://huggingface.co/datasets/qanastek/frenchmedmcqa
- Publication scientifique : https://aclanthology.org/2022.louhi-1.5/
- Langue : français
- Licence du dépôt utilisé : non renseignée
- Licence déclarée par la source originale : Apache 2.0
- Utilisation prévue : SFT
- Contenu : questions médicales et pharmaceutiques issues
  d'examens, accompagnées de corrections.

La version utilisée correspond, pour les 595 exemples
d'entraînement vérifiés, à un sous-ensemble des questions
à réponse unique du corpus original.

Une comparaison automatique avec les annotations originales
a confirmé une concordance de 100 % des identifiants,
des questions, des propositions et des réponses correctes.

L'encodage numérique des réponses commence à zéro
(0 = A, 1 = B, 2 = C, 3 = D, 4 = E).

Révision du corpus original utilisée pour la vérification :
be9a03fde01d9f05107b14941af1ad99897691cf.

Cette vérification confirme la fidélité des annotations
au corpus original, mais ne constitue pas une validation
clinique indépendante.

## 3. MedQuAD

- Dépôt utilisé : https://huggingface.co/datasets/keivalya/MedQuad-MedicalQnADataset
- Source originale : https://github.com/abachaa/MedQuAD
- Licence originale : https://github.com/abachaa/MedQuAD/blob/master/LICENSE.txt
- Langue : anglais
- Licence du dépôt utilisé : non renseignée
- Licence du corpus original : CC BY 4.0
- Utilisation prévue : SFT
- Contenu : questions-réponses médicales.

Référence scientifique :

Ben Abacha, A. et Demner-Fushman, D. (2019).
A Question-Entailment Approach to Question Answering.
BMC Bioinformatics.

Le dépôt original indique que certaines réponses ont été
retirées pour respecter les droits d'auteur de MedlinePlus.

La provenance des données de la version transformée doit
être contrôlée avant leur redistribution.

#### Vérification de la provenance

Le corpus distribué sur Hugging Face a été comparé
au corpus original publié par les auteurs.

- Dépôt original : https://github.com/abachaa/MedQuAD
- Date de vérification : 07/12/2026
- Révision originale : 577bd37b96c02d1833b2c9eed2de9f96964e96cb
- Nombre de fichiers XML : 11 274
- Nombre de questions originales distinctes : 44 603
- Nombre de paires question-réponse originales distinctes : 16 359
- Nombre de paires vérifiées : 16 359
- Nombre de paires conformes : 16 359
- Nombre de paires non conformes : 0
- Taux de correspondance : 100 %

La comparaison repose sur une normalisation Unicode
et des espaces, suivie d'une comparaison exacte
des paires question-réponse.

Les réponses absentes du corpus original ne sont pas
reconstituées.

L'empreinte SHA-256 de l'archive est calculée dans
le notebook de préparation des données.

Cette vérification documente la provenance des
données sans se substituer à la vérification
des conditions de licence et de redistribution.

## 4. UltraMedical-Preference

- Dépôt : https://huggingface.co/datasets/TsinghuaC3I/UltraMedical-Preference
- Langue : anglais
- Licence déclarée : MIT
- Utilisation prévue : DPO
- Contenu : paires de réponses préférées et non préférées
  à des questions médicales.

La licence déclarée et les annotations de préférence ne
constituent pas une validation clinique indépendante.

## 5. Medical RewardBench

- Dépôt : https://huggingface.co/datasets/TsinghuaC3I/UltraMedical-Preference
- Partition utilisée : test
- Licence déclarée par le dépôt parent : MIT
- Texte de la licence : https://opensource.org/license/mit
- Langue : anglais
- Utilisation : évaluation des préférences médicales
- Nombre initial de paires : 777
- Nombre de paires conservées : 766

Les données sont réparties en quatre catégories :

- easy ;
- hard ;
- length ;
- human.

Un contrôle des chevauchements textuels avec les corpus
SFT et DPO a conduit à l'exclusion de 11 paires.

Ce jeu est exclusivement réservé à l'évaluation du modèle.
Il ne participe ni à l'entraînement ni à la sélection
des hyperparamètres.

La licence MIT déclarée par le dépôt parent autorise
la réutilisation, la modification et la redistribution
des contenus qu'elle couvre, sous réserve de conserver
les mentions de copyright et le texte de la licence.

Les éventuels droits associés aux sources tierces
restent à prendre en compte.

## 6. Jeu d'évaluation du triage médical

- Source : Schmieding et al. (2021)
- Publication : Benchmarking Triage Capability of Symptom
  Checkers Against That of Medical Laypersons: Survey Study
- Article : https://www.jmir.org/2021/3/e24475/
- DOI : 10.2196/24475
- Document source : Multimedia Appendix 1
- Licence déclarée pour la publication : CC BY 4.0
- Texte de la licence : https://creativecommons.org/licenses/by/4.0/
- Langues : anglais et français
- Utilisation : évaluation du triage médical

Le corpus comprend 45 situations cliniques fictives
issues d'une publication scientifique.

Les vignettes originales sont complétées par une traduction
française réalisée avec l'assistance d'une intelligence
artificielle.

Le jeu final comprend 90 exemples :

- 45 exemples en anglais ;
- 45 exemples en français.

Les catégories originales sont adaptées aux trois niveaux
de priorité du POC :

| Catégorie originale | Niveau de priorité adapté |
|---|---|
| Emergency cases | Urgence maximale |
| Non-Emergent | Urgence modérée |
| Self-Care | Urgence différée |

Les catégories originales et les identifiants des situations
cliniques sont conservés.

Les traductions et la correspondance entre les catégories
n'ont pas fait l'objet d'une validation clinique indépendante.

Ce corpus est exclusivement réservé à l'évaluation.

La publication scientifique est distribuée sous licence
Creative Commons Attribution 4.0 (CC BY 4.0).

Cette licence autorise la réutilisation, la redistribution
et l'adaptation des contenus qu'elle couvre, sous réserve
de respecter les obligations d'attribution.

Les auteurs, la publication originale, le DOI, la licence
et les transformations réalisées sont documentés.

Les transformations apportées dans le cadre du projet sont :
- l'extraction des vignettes cliniques ;
- la traduction française ;
- l'adaptation des catégories de triage ;
- la structuration des données au format JSONL.

L'application de cette licence aux contenus tiers et au
document complémentaire reste à confirmer.

## 7. Conditions de réutilisation

Le projet prévoit de :

- conserver les références aux sources originales ;
- conserver les mentions de licence applicables ;
- documenter les transformations réalisées ;
- enregistrer les révisions des datasets ;
- respecter les obligations d'attribution ;
- contrôler les droits de redistribution des données dérivées ;
- contrôler la présence de données personnelles avant publication.

Le projet constitue un prototype expérimental à visée
pédagogique et ne constitue pas un dispositif médical
validé pour une utilisation clinique réelle.