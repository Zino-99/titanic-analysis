# Titanic — Exploratory Data Analysis

> My first Python data project: exploring the classic Titanic passenger dataset with pandas and NumPy.

🌱 **Learning project — in progress.** I add one analysis step at a time as I learn.

*[Version française plus bas](#version-française)*

## Goal

Practise the core steps of a data workflow in Python — loading, inspecting, cleaning and analysing a real dataset — and answer a simple question: *which factors are linked to passenger survival?*

## Dataset

`data/titanic.csv` — 891 passengers, 11 columns (a subset of the well-known Titanic dataset):
`survived`, `pclass`, `sex`, `age`, `sibsp`, `parch`, `fare`, `embarked`, `class`, `who`, `alone`.

## Progress

- [x] Project structure and dataset
- [x] First exploration: shape, column types, missing values, first rows
- [x] Overall survival rate and distribution
- [ ] Handle missing values (`age`, `embarked`)
- [ ] Survival rate by sex, class and age group (`groupby`)
- [ ] Visualisations (matplotlib)
- [ ] Summary of findings

## Tech stack

Python 3.12 · pandas · NumPy

## Getting started

```bash
git clone https://github.com/Zino-99/titanic-analysis.git
cd titanic-analysis
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python src/explore.py
```

## Project structure

```
data/      raw dataset (CSV)
src/       analysis scripts
```

---

## Version française

**Projet d'apprentissage en cours** : mon premier projet data en Python. J'explore le jeu de données Titanic (891 passagers) avec pandas et NumPy pour pratiquer les étapes d'un traitement de données — chargement, inspection, nettoyage, analyse — et chercher quels facteurs sont liés à la survie des passagers.

**Déjà fait :** structure du projet, première exploration (dimensions, types, valeurs manquantes) et taux de survie global.  
**Prochaines étapes :** traitement des valeurs manquantes, taux de survie par sexe, classe et âge, visualisations, synthèse.
