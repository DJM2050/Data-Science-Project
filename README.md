# 🐍 Python Data Science Portfolio

A collection of 6 end-to-end applied data science projects built as Jupyter Notebooks.
Each project is self-contained, uses only standard Python libraries, and includes synthetic data
for full reproducibility — no external downloads required.

---

## 📁 Projects

| # | Project | Domain | Key Skills |
|---|---------|--------|------------|
| 1 | **Customer Churn Predictor** | Business / ML | Classification, SMOTE, XGBoost, Business impact |
| 2 | **COVID-19 Dashboard** | Public Health | Time series, rolling stats, wave detection |
| 3 | **Movie Recommender System** | RecSys | TF-IDF, SVD, collaborative filtering, hybrid |
| 4 | **Housing Price Prediction** | Real Estate | Regression, feature engineering, pipelines |
| 5 | **Sentiment Analysis** | NLP | TF-IDF, VADER, SVM, word clouds |
| 6 | **Stock Price Forecasting** | Finance | Technical indicators, GBM, walk-forward validation |

---

## 🚀 Getting Started

### 1. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
# Optional extras:
pip install imbalanced-learn    # for SMOTE in churn project
pip install vaderSentiment      # for lexicon-based sentiment
pip install wordcloud           # for word cloud visualization
```

### 2. Launch Jupyter
```bash
jupyter notebook
```

### 3. Open any notebook and Run All

---

## 📊 Project Highlights

### 1. Customer Churn Predictor (`churn/`)
- Synthetic Telco-style dataset with 5,000 customers
- Handles class imbalance with SMOTE
- Compares Logistic Regression, Random Forest, Gradient Boosting
- Includes business impact simulation: optimal intervention threshold calculation
- **Key metric:** AUC ~0.88, identifies contract type and tenure as top predictors

### 2. COVID-19 Dashboard (`covid/`)
- 5 countries × 1,000 days of realistic pandemic waves
- Rolling 7-day averages, cases per million (normalized comparison)
- Automated wave detection using scipy peak-finding
- Monthly heatmap showing spread intensity over time
- **Key insight:** Log scale and normalization reveal very different stories than raw counts

### 3. Movie Recommender System (`recommender/`)
- 500 movies, 2,000 users, 80,000 ratings
- Content-based: TF-IDF on genre + keywords + director → cosine similarity
- Collaborative: SVD matrix factorization (50 latent factors)
- Hybrid blending of both approaches
- **Key metric:** RMSE ~0.85 on held-out ratings

### 4. Housing Price Prediction (`housing/`)
- Ames-style dataset with 3,000 properties and 17 features
- Feature engineering: HouseAge, TotalSF, QualCondScore
- Log-transforms the target to handle right skew
- Ridge, Lasso, Random Forest, and Gradient Boosting comparison
- 5-fold cross-validation for robust evaluation
- **Key metric:** R² ~0.93 with Gradient Boosting

### 5. Sentiment Analysis (`sentiment/`)
- 5,000 product reviews across 6 categories
- Full preprocessing pipeline: lowercasing, stopword removal, punctuation stripping
- Three ML models: Naive Bayes, Logistic Regression, Linear SVM
- VADER lexicon baseline comparison
- Explainability: top TF-IDF features per sentiment class
- **Key metric:** ~91% accuracy with Linear SVM

### 6. Stock Price Forecasting (`stocks/`)
- 3 synthetic stocks over 5 years (GBM simulation)
- 15+ technical indicators: RSI, MACD, Bollinger Bands, SMA/EMA
- Lag features (1, 2, 3, 5, 10, 20 days) for ML
- **Strict walk-forward validation** — no look-ahead bias
- Naive lag-1 baseline for honest comparison
- **Key metric:** ~56% directional accuracy (marginal improvement over random)

---

## 🛠️ Tech Stack

| Library | Used For |
|---------|----------|
| `pandas` | Data manipulation, time series |
| `numpy` | Numerical computing, simulation |
| `matplotlib` | All visualizations |
| `seaborn` | Statistical plots, heatmaps |
| `scikit-learn` | ML models, pipelines, evaluation |
| `scipy` | Signal processing (peak detection) |
| `imbalanced-learn` | SMOTE for class imbalance |
| `vaderSentiment` | Lexicon-based NLP |
| `wordcloud` | Text visualization |

---

## 📝 Notes

- All datasets are **synthetically generated** — no external APIs or downloads needed
- Each notebook runs **top to bottom** with no modifications required
- Optional libraries (SMOTE, VADER, WordCloud) gracefully degrade if not installed
- Comments explain the *why*, not just the *what*

---

*Built as a portfolio showcase. For questions or collaboration, open an issue or PR.*
