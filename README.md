# TRMT2A: Bayesian Hidden Markov State Modeling of the Human TRMT2A RNA Recognition Motif 
https://doi.org/10.1021/acs.jcim.5c02753


This repository accompanies the manuscript:

> **A hydrophobic cluster modulates long-range allostery in the TRMT2A RNA recognition motif**

The repository contains the complete analysis workflow used to identify metastable conformational states of the human TRMT2A RNA Recognition Motif (RRM) from extensive molecular dynamics (MD) simulations using modern statistical learning techniques, including feature engineering, dimensionality reduction, Bayesian Hidden Markov State Models (BHMSMs), and structural analysis.

---

# Overview

Understanding protein function often requires characterizing conformational changes occurring on timescales inaccessible to conventional molecular dynamics simulations.

In this work, we combined approximately **150 μs of atomistic MD simulations** with **Markov State Modeling (MSM)** and **Bayesian Hidden Markov State Models (BHMSM)** to reconstruct the long-timescale conformational landscape of the TRMT2A RNA Recognition Motif.

The workflow demonstrates how modern data science methods can be integrated with molecular simulations to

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
│   ├── trajectories
│   ├── features
│   ├── MSM models
│   ├── representative structures
│   └── processed analysis files
```

---

# Notebook Description

## 1. Feature_selection_initial_MSM.ipynb

This notebook performs the complete feature engineering and model selection workflow used prior to constructing the final Bayesian Hidden Markov Model.

### Main tasks

- Load processed MD trajectory features
- Generate multiple feature representations
    - Backbone torsions
    - Hydrophobic center-of-mass distances
    - Complete residue-pair distance matrices
- Apply Time-lagged Independent Component Analysis (TICA)
- Rank features according to correlation with slow dynamical modes
- Reduce thousands of candidate features into compact interpretable feature sets
- Compute VAMP-2 scores
- Evaluate clustering resolutions
- Construct preliminary Markov State Models
- Compare implied timescales
- Validate candidate feature representations

This notebook illustrates a typical **machine learning model selection pipeline** for dynamical systems.

**Data science techniques**

- Feature engineering
- Dimensionality reduction
- Feature importance ranking
- Unsupervised learning
- Cross-validation
- Variational scoring (VAMP-2)
- Hyperparameter optimization

---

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

The notebook reproduces the kinetic model reported in the manuscript and provides a complete probabilistic description of the protein's conformational landscape.

**Data science techniques**

- Bayesian inference
- Hidden Markov Models
- Graph-based state networks
- Probabilistic modeling
- Uncertainty quantification
- Kinetic network analysis
- Transition path analysis

---

## 3. Figures.ipynb

Generates publication-quality figures used throughout the manuscript.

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

The `data/` directory contains processed datasets required to reproduce the analyses.

Depending on the repository version, this may include

- processed trajectory features
- TICA projections
- clustering assignments
- MSM objects
- Bayesian HMM objects
- representative structures
- transition matrices
- state probabilities
- kinetic observables
- figure source data

Large raw MD trajectories are not included due to storage limitations.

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

---

# Data Science Highlights

Beyond molecular simulations, this repository showcases several advanced data science methodologies applied to high-dimensional time-series data:

- Feature engineering from molecular coordinates
- High-dimensional dimensionality reduction (TICA)
- Statistical feature selection
- Model selection using VAMP-2 scoring
- Unsupervised clustering (K-means)
- Probabilistic graphical models
- Bayesian Hidden Markov Models
- Cross-validation
- Uncertainty estimation
- Transition network analysis
- Scientific data visualization
- Reproducible computational workflows

These techniques are broadly applicable to dynamical systems, time-series analysis, computational biology, and machine learning.

---

# Software

The analysis primarily uses

- Python
- PyEMMA
- NumPy
- SciPy
- pandas
- scikit-learn
- MDTraj
- MDAnalysis
- matplotlib
- NetworkX

---

# Reproducing the Analysis

Recommended execution order:

1. `Feature_selection_initial_MSM.ipynb`
2. `BHMSM.ipynb`
3. `Figures.ipynb`

All notebooks are designed to reproduce the analyses presented in the manuscript.

---

# Citation

If you use this repository in your research, please cite

> Mohammed Khaled, Lisa Johannknecht, Oscar Palomino-Hernandez.
> *A hydrophobic cluster modulates long-range allostery in the TRMT2A RNA recognition motif.*

---

# Author

**Mohammed Khaled**

PhD, Johannes Gutenberg University Mainz

Computational Biophysics • Molecular Dynamics • Machine Learning • Markov State Models • Scientific Computing

---

# License

This repository is provided for academic research and educational purposes.
