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

## Sources de données envisagées

- MediQA
- FrenchMedMCQA
- MedQuAD
- UltraMedical-Preference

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

## Feuille de route

- [x] Initialisation de l'environnement de travail local
- [ ] Étape 1 — Collecte et structuration des données
- [ ] Étape 2 — Fine-tuning supervisé et alignement par préférences
- [ ] Étape 3 — Déploiement et validation du POC
- [ ] Finalisation des livrables et préparation de la soutenance

## Limites d'utilisation

Ce projet est un prototype expérimental réalisé à des fins pédagogiques. Il ne constitue pas un dispositif médical validé et ne doit pas être utilisé pour prendre des décisions médicales réelles ou remplacer l'évaluation d'un professionnel de santé.