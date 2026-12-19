# Data Science & Applied Machine Learning Portfolio

<p align="center"><img src="assets/data-science-banner.svg" alt="Data Science and Applied Machine Learning portfolio banner" width="100%"/></p>

<p align="center">
  <img src="https://img.shields.io/badge/Portfolio-Data%20Science-276749?style=for-the-badge" alt="Data Science portfolio" />
  <img src="https://img.shields.io/badge/Projects-6-176B87?style=for-the-badge" alt="Six projects" />
  <img src="https://img.shields.io/badge/Data-Synthetic%20%26%20Reproducible-52616B?style=for-the-badge" alt="Synthetic reproducible data" />
</p>

A focused collection of six notebook-based projects demonstrating the end-to-end analytical workflow: problem framing, data preparation, exploratory analysis, feature engineering, modelling, evaluation and communication of findings.

This repository is the **data science portfolio track**. It is intentionally separate from the telecom, digital-health, cybersecurity and enterprise agent-engineering portfolios.

> **Evidence and scope:** The projects use synthetic datasets and local notebook workflows. Reported metrics are results stated by the individual project notebooks and should be reproduced before being used as external performance claims. They do not represent customer, patient, financial-market or production outcomes.

## Portfolio architecture

```mermaid
flowchart LR
    A[Business or analytical question] --> B[Synthetic / local dataset]
    B --> C[Data validation and preparation]
    C --> D[EDA and feature engineering]
    D --> E[Baseline and candidate models]
    E --> F[Holdout / cross-validation]
    F --> G[Metrics and error analysis]
    G --> H[Notebook findings and limitations]
```

## Project catalogue

| # | Project | Problem domain | Methods demonstrated |
|---|---|---|---|
| 01 | [Customer churn prediction](churn/) | Business analytics | Classification, class imbalance, SMOTE, model comparison and intervention-threshold simulation |
| 02 | [COVID-19 trend analysis](covid/) | Public-health analytics | Time-series exploration, rolling statistics, wave detection and normalized comparisons |
| 03 | [Movie recommender](recommender/) | Recommendation systems | TF-IDF, collaborative filtering, SVD and hybrid recommendation |
| 04 | [Housing price estimation](housing/) | Real-estate analytics | Regression, feature engineering, regularization, tree ensembles and cross-validation |
| 05 | [Sentiment analysis](sentiment/) | NLP | Text preprocessing, TF-IDF, VADER, Naive Bayes, Logistic Regression and SVM |
| 06 | [Stock-price forecasting](stocks/) | Financial time series | Technical indicators, lag features, gradient boosting and walk-forward validation |

## Getting started

### Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- Core packages: pandas, NumPy, Matplotlib, seaborn, scikit-learn and SciPy

### Run locally

```bash
git clone https://github.com/DJM2050/Data-Science-Project.git
cd Data-Science-Project

python -m venv .venv
# Windows PowerShell:
.venv\\Scripts\\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook
```

Install optional project-specific packages where needed:

```bash
pip install imbalanced-learn vaderSentiment wordcloud
```

Open a project notebook and run its cells from top to bottom. Each project should be reviewed independently; optional dependencies may be required for particular visualizations or algorithms.

## Evaluation and interpretation

The repository demonstrates several evaluation patterns, including held-out test sets, cross-validation, ranking error, classification metrics and walk-forward validation. For responsible interpretation:

- Compare candidate models with a simple baseline.
- Keep test data separate from model selection and feature engineering.
- Use chronological splits for time-dependent prediction.
- Report class balance and threshold assumptions for classification.
- Review error slices and limitations, not only a headline metric.
- Treat synthetic-data performance as a learning demonstration, not evidence of real-world generalization.

## Repository structure

```text
.
├── churn/
├── covid/
├── recommender/
├── housing/
├── sentiment/
├── stocks/
└── README.md
```

## Portfolio boundaries

- **Data Science & ML:** this repository — exploratory analysis, classical ML and notebook-based experimentation.
- **Telecom AI/ML:** [Telecom-ML-AI-Engineering](https://github.com/DJM2050/Telecom-ML-AI-Engineering) — telecom-specific network intelligence and operations.
- **Digital Health AI:** [digital-health-ai-portfolio](https://github.com/DJM2050/digital-health-ai-portfolio) — health workflows, interoperability and responsible health AI.
- **Enterprise AI & Agentic Systems:** [BARI AI/ML portfolio](https://github.com/DJM2050/BARI_AI_ML_Agentic_Portfolio_v2.2.0) — LLM systems, agent engineering, RAG and MLOps.

## Current maturity

This is a notebook-oriented learning and demonstration portfolio. The README does not claim a unified deployable application, production pipeline, external data integration or CI-certified model performance. A future engineering increment should add a shared environment lock, notebook execution checks, data validation contracts and a reproducible project-level evaluation report.

---

Maintained by [DJM2050](https://github.com/DJM2050).
