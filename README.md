# TRMT2A: Bayesian Hidden Markov State Modeling of the Human TRMT2A RNA Recognition Motif 


This repository accompanies the published Article:

> **A hydrophobic cluster modulates long-range allostery in the TRMT2A RNA recognition motif**
https://doi.org/10.1021/acs.jcim.5c02753

The repository contains the complete analysis workflow used to identify metastable conformational states of the human TRMT2A RNA Recognition Motif (RRM) from extensive molecular dynamics (MD) simulations using machine learning techniques, including feature engineering, dimensionality reduction, Bayesian Hidden Markov State Models (BHMSMs), and structural analysis.

---

# Overview

Understanding protein function often requires characterizing conformational changes occurring on timescales inaccessible to conventional molecular dynamics simulations.

In this work, we combined approximately **150 μs of atomistic MD simulations** with **Markov State Modeling (MSM)** and **Bayesian Hidden Markov State Models (BHMSM)** to reconstruct the long-timescale conformational landscape of the TRMT2A RNA Recognition Motif.

The workflow shows how ML and BMSM can be integrated with molecular simulations to

- transform high-dimensional trajectory data into informative representations,
- identify slow collective motions,
- discover metastable conformational states,
- quantify transition kinetics,
- interpret structural mechanisms of allostery.

The final model identifies six metastable states connected through microsecond-timescale transitions and reveals a hydrophobic switch centered on **F92–L133–W134** that modulates cryptic pocket formation and long-range communication.

---

# Repository Structure

```
TRMT2A/
│
├── README.md
│
├── Feature_selection_initial_MSM.ipynb
├── BHMSM.ipynb
├── Figures.ipynb
│
├── data/
│   ├── representative structures
```

---

# Notebook Description

## 1. Feature_selection_initial_MSM.ipynb

This notebook performs the complete feature engineering and model selection workflow used prior to constructing the final Bayesian Hidden Markov Model.

## 2. BHMSM.ipynb

This notebook constructs and validates the final Bayesian Hidden Markov State Model.

Major analyses include

- TICA projection
- K-means clustering
- MSM estimation
- Bayesian Hidden Markov Model construction
- Chapman-Kolmogorov validation
- Implied timescale analysis
- State populations
- State lifetimes
- Mean First Passage Times (MFPT)
- Transition Path Theory (TPT)
- Stationary distributions
- Representative structures

The notebook reproduces the kinetic model reported in the article and provides a complete probabilistic description of the protein's conformational landscape.

---

## 3. Figures.ipynb

Generates publication-quality figures used throughout the article.

Includes visualization of

- TICA landscapes
- Free energy surfaces
- Feature distributions
- State populations
- Implied timescales
- Transition networks
- MFPT heatmaps
- Structural metrics
- Representative conformations
- Statistical summaries

This notebook demonstrates reproducible scientific visualization using Python.

---

# Data Directory

The `data/` directory contains representative structures for the metastable states

---

# Computational Workflow

The overall workflow follows the pipeline below

```
MD Simulations
        │
        ▼
Feature Extraction
        │
        ▼
Feature Engineering
        │
        ▼
TICA
        │
        ▼
Feature Selection
        │
        ▼
K-means Clustering
        │
        ▼
Markov State Model
        │
        ▼
Bayesian Hidden MSM
        │
        ▼
Validation
        │
        ▼
Kinetic Analysis
        │
        ▼
Structural Interpretation
        │
        ▼
Figures
```
All notebooks are designed to reproduce the analyses presented in the article.

---

# Citation

If you use this repository in your research, please cite

Khaled, M., Johannknecht, L., & Palomino-Hernandez, O. (2026). A Hydrophobic Cluster Modulates Long-Range Allostery in the TRMT2A RNA Recognition Motif. Journal of Chemical Information and Modeling, 66(10), 5978-5989.

---

# Author

**Mohammed Khaled**

Johannes Gutenberg University Mainz

Computational Biophysics • Molecular Dynamics • Machine Learning • Markov State Models • Scientific Computing

---
