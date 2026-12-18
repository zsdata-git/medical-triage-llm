# Medical Triage LLM

## Contexte

La mission de ce projet consiste à développer un Proof of Concept (POC) d'un agent d'intelligence artificielle destiné à assister le personnel soignant du Centre Hospitalier Saint-Aurélien (CHSA) dans le triage initial des patients aux urgences.

## Objectifs

- Constituer un corpus médical bilingue français/anglais.
- Préparer environ 5 000 paires instruction-réponse pour le fine-tuning supervisé.
- Constituer un dataset de préférences pour l'entraînement DPO.
- Adapter le modèle Qwen3-1.7B-Base avec les techniques SFT et LoRA.
- Aligner le modèle par préférences avec DPO.
- Évaluer les performances, la robustesse et la sécurité du modèle.
- Développer une API de démonstration avec FastAPI et vLLM.
- Assurer la traçabilité des interactions.
- Conteneuriser l'application et automatiser son intégration et son déploiement avec GitHub Actions.

## Sources de données

### Corpus de spécialisation médicale

- MediQAl
- FrenchMedMCQA
- MedQuAD
- UltraMedical-Preference

### Corpus d'évaluation indépendante

- Medical RewardBench
- Vignettes cliniques de Schmieding et al. (2021),
  adaptées en français et en anglais.

La provenance, les licences déclarées et les conditions
de réutilisation sont documentées dans
[docs/dataset_sources.md](docs/dataset_sources.md).

## Stack technique prévisionnelle

- Python 3.11
- uv
- Jupyter Notebook
- Hugging Face Datasets
- Presidio
- PyTorch
- Transformers
- PEFT / LoRA
- TRL
- MLflow
- FastAPI
- vLLM
- Docker
- GitHub Actions

## Installation de l'environnement initial

```bash
uv sync
```

## Organisation du projet

```text
medical-triage-llm/
├── configs/
├── data/
│   ├── raw/
│   ├── processed/
│   └── evaluation/
├── docs/
├── models/
├── notebooks/
├── reports/
├── scripts/
├── src/
├── tests/
├── .gitignore
├── .python-version
├── main.py
├── pyproject.toml
├── uv.lock
└── README.md
```

## Étape 1 — Collecte et structuration des données

### Méthodologie

- Exploration des corpus médicaux sources.
- Vérification de la provenance des annotations.
- Nettoyage et harmonisation des données.
- Déduplication et priorisation des contenus médicaux.
- Anonymisation automatique bilingue avec Presidio.
- Structuration des métadonnées.
- Séparation des jeux train, validation et test.
- Constitution de jeux d'évaluation indépendants.
- Export au format JSONL.
- Vérification de l'intégrité des fichiers.

### Résultats

| Dataset | Train | Validation | Test | Évaluation | Total |
|---|---:|---:|---:|---:|---:|
| SFT | 4790 | 584 | 603 | - | 5977 |
| DPO | 1931 | 259 | 238 | - | 2428 |
| Medical RewardBench | - | - | - | 766 | 766 |
| Triage bilingue | - | - | - | 90 | 90 |
| **Total** | **6721** | **843** | **841** | **856** | **9261** |

Le corpus SFT comprend des exemples francophones
et anglophones.

Le corpus DPO est constitué de préférences médicales
anglophones issues d'UltraMedical-Preference.

Le jeu d'évaluation du triage comprend 45 situations
cliniques distinctes, disponibles dans les deux langues.

### Organisation des datasets générés localement

    data/
    ├── processed/
    │   ├── sft/
    │   │   ├── train.jsonl
    │   │   ├── validation.jsonl
    │   │   └── test.jsonl
    │   └── dpo/
    │       ├── train.jsonl
    │       ├── validation.jsonl
    │       └── test.jsonl
    ├── evaluation/
    │   ├── medical_rewardbench.jsonl
    │   └── triage_bilingual.jsonl
    └── dataset_manifest.json

Les huit fichiers JSONL ont été rechargés avec succès
à l'aide de Hugging Face Datasets.

Le manifeste conserve les volumes, les tailles et
les empreintes SHA-256 des fichiers exportés.

Les corpus sont conservés localement dans l'attente
des vérifications nécessaires à leur redistribution.

### Documentation

- [Notebook de préparation](notebooks/01_data_preparation.ipynb)
- [Sources et licences](docs/dataset_sources.md)
- [Protection des données et RGPD](docs/data_privacy.md)
- [Manifeste des datasets](data/dataset_manifest.json)

### Limites actuelles

- Corpus DPO exclusivement anglophone.
- Couverture partielle des problématiques de triage.
- Métadonnées cliniques partiellement disponibles.
- Validation clinique indépendante des préférences
  DPO non démontrée.
- Traductions et adaptation des catégories de triage
  nécessitant une validation professionnelle.
- Limites inhérentes à l'anonymisation automatique.

## Feuille de route

- [x] Initialisation de l'environnement de travail local
- [ ] Étape 1 — Collecte et structuration des données
- [ ] Étape 2 — Fine-tuning supervisé et alignement par préférences
- [ ] Étape 3 — Déploiement et validation du POC
- [ ] Finalisation des livrables et préparation de la soutenance

## Limites d'utilisation

Ce projet est un prototype expérimental réalisé à des fins pédagogiques. Il ne constitue pas un dispositif médical validé et ne doit pas être utilisé pour prendre des décisions médicales réelles ou remplacer l'évaluation d'un professionnel de santé.